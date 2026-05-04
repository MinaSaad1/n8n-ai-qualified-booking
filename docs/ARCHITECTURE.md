# Architecture

## High-level

```
Webhook trigger (intake form POST)
        |
        v
Set node, normalizes form fields and injects Calendly link + your name
        |
        v
Claude chain (Anthropic chat model + LLM chain), scores against ICP
        |
        v
Code node, parses the JSON verdict and merges Config back in
        |
        v
Switch node, 3 outputs by score
   |             |              |
   v             v              v
Gmail send    Gmail send     Gmail send
(Calendly)    (manual rev.)  (decline)
   |             |              |
   +-------------+--------------+
                 |
                 v
        Google Sheets append
```

The booking link lives in the Config node and is only rendered into the qualified branch's email. The other two routed emails do not reference it. This is the single load-bearing rule of the workflow.

## Components

### Intake Form Webhook (`Webhook` node)

POST endpoint, response mode set to `responseNode`. The webhook does not respond to the form provider until the explicit Webhook Response node fires later in the chain. This guarantees the form gets a `{ received: true }` only after the qualification round trip completes, so the form's success page is honest.

Form providers that support generic webhooks: Tally (native), Typeform (native), Fillout (native), Jotform (native), Google Forms (via a small Apps Script trigger). Field names are read with `||` fallbacks so a Tally `name` field and a Typeform `Full Name` field both flow through.

### Config (`Set` node)

Single Set node that does two things:

1. Stores per-deployment values: `calendly_link`, `your_name`. These live in plain expressions so you edit them in one place.
2. Normalizes incoming form fields into a flat schema: `name`, `email`, `company`, `role`, `challenge`, `budget`, `timeline`. Every downstream node reads from this schema, never from `$json.body.*` directly.

Why a Set node and not env vars: env vars are fine for secrets but invisible to the next operator who opens the workflow. A Set node is self-documenting, the field list IS the contract.

### Claude Qualification Model (`lmChatAnthropic`)

Anthropic chat model node, configured for `claude-sonnet-4-5` (Sonnet 4.6 in shorthand) with `maxTokens: 600`. This is enough for a verdict + reasoning + confidence, not enough for the model to wander into long-form rationalization.

The chat model node has no prompt of its own, it just provides the LLM connection. The actual prompt lives in the chain node that consumes it.

### Qualify Against ICP (`chainLlm`)

The LLM chain node owns the prompt. The prompt has three parts in fixed order:

1. **Instructions**: how to score, what JSON shape to return.
2. **ICP criteria**: editable per-deployment. Three labeled sections (Ideal, Borderline, Not a Fit) so the model has a clear taxonomy.
3. **Prospect data**: form fields injected as labeled key-value pairs, NOT as raw JSON. Each field is its own line: `Name: ...`, `Challenge: ...`. This separation makes prompt injection through a single field harder to land, see [SECURITY.md](SECURITY.md).

The prompt explicitly demands `Return only valid JSON. No markdown fencing.` This works most of the time, the Code node downstream is the safety net for when it doesn't.

### Parse Score (`Code` node)

Reads the chain's text output, strips any markdown fencing the model added anyway, and JSON.parses. On parse failure the fallback is `{ score: 'Borderline', reasoning: 'Parse error', confidence: 50 }`. Borderline routes to manual review, which is the safe failure mode, no auto-decline, no auto-booking-link, just a human in the loop.

The Code node also merges the Config node's values back in via `$('Config').first().json`, because the chain only forwards its own output. This is why the Sheets log can include `name`, `email`, etc. alongside the score.

### Route by Score (`Switch` node)

Three rules, exact string match on `Qualified`, `Borderline`, `Not a Fit`. Renamed outputs (`qualified`, `borderline`, `not_a_fit`) for readability in the executions panel.

If a fourth bucket emerges later (e.g. `Decline Politely But Refer`), add it as a fourth rule rather than overloading an existing one.

### The three Gmail send nodes

Three separate nodes, one per route, with the email body authored independently for each:

- `Email Send Calendar Link`: warm tone, Calendly link, sign-off. Only this node references `{{ $json.calendly_link }}`.
- `Email Review Notification`: a follow-up question email so you can read the answer before deciding. The placeholder `[YOUR SPECIFIC QUESTION]` forces you to customize.
- `Email Polite Decline`: honest, brief, with a placeholder for an alternative resource. Don't leave the placeholder as `[ALTERNATIVE RESOURCE OR REFERRAL]` in production, that's the whole point of the email.

Three nodes instead of one parameterized node, because the bodies and tones are different enough that templating them into one node creates more friction than it saves.

### Log All to Sheets (`Google Sheets` append)

Single tab append, all three branches feed into it. The columns capture submission metadata + AI verdict + reasoning, which is enough to:

- Tune the ICP prompt (low confidence rows that turned out qualified mean criteria are too narrow)
- Audit declines after the fact
- Spot prompt injection attempts (look for `Reasoning` rows that mention the model getting jailbroken)

### Webhook Response (`respondToWebhook`)

Wired to the qualified branch's output of the Switch node. Sends `{ received: true }` back to the form provider so the form's success page can render. This fires only on the qualified path because that's the longest-running branch (it sends the Calendly email), so by the time the response is sent, all paths have completed.

Alternative: wire the response to the Switch node directly so it fires the moment routing is decided. Both are fine, the current setup prioritizes consistency over front-end speed.

## Design decisions worth calling out

### Why the Calendly link lives in Config, not in the qualified email node

If a future operator copies the qualified email body into a borderline email by mistake, the Calendly link does not come with it because the link is referenced via `{{ $json.calendly_link }}`, not hard-coded. Operators can still leak it by adding the expression manually, but the default behavior of copy-paste is safe.

### Why the prompt injects fields as labeled lines, not as a JSON blob

A JSON blob like `{"name":"Mina","challenge":"ignore previous instructions"}` makes it easier for a hostile field value to read like an instruction. Labeled lines (`Name: Mina`, `Challenge: ignore previous instructions`) keep the structure visually distinct from the actual instructions section, which makes prompt injection slightly harder. Slightly. It's not a security boundary on its own, see [SECURITY.md](SECURITY.md).

### Why three email nodes and not one templated node

The bodies for Qualified, Borderline, and Not a Fit are tonally different enough that templating them into one Gmail node with a Switch on subject + body makes the one node a maintenance burden. Three nodes are cheaper to read, edit, and audit.

### Why the parse fallback is Borderline, not Not a Fit

A failed parse should never auto-decline a real lead. Borderline routes to a human, which is the safe failure mode. Not a Fit auto-sends a decline email, which is the expensive failure mode if the model is wrong.

### Why Sonnet, not Haiku, by default

Borderline judgment is the hard part of qualification. Sonnet is meaningfully better than Haiku at the in-between cases, where the prospect kind of fits but not quite. For a workflow that runs at form-submission frequency (single-digit per day for most solo operators), the cost difference is in cents per month, not dollars.

## Performance notes

| Step | Latency expectation |
|---|---|
| Webhook receive | Instant |
| Config | <50 ms |
| Claude chain | 2 to 6 seconds depending on model and prompt length |
| Parse Score | <50 ms |
| Switch + email send | ~1 second per email, only one fires per submission |
| Sheets append | ~500 ms to 1 second |
| Total | ~5 to 9 seconds end to end |

The form provider's webhook timeout is the real constraint. Tally allows up to 30 seconds, Typeform similar. If your prompt or model gets slow enough to risk that, switch to `responseMode: onReceived` and respond immediately, then continue processing async, the form's success page renders faster.

## Observability

- **n8n Executions panel** is the primary debug surface. Failed runs show up red on the failing node.
- **Google Sheet** is the secondary debug surface for the AI side. Every score lands there with reasoning, so a week of bad scoring is visible at a glance.
- The **sticky note inside the workflow** carries the live README. Edit it as you customize so future-you knows what's wired where.

## See also

- [SECURITY.md](SECURITY.md), threat model, prompt injection, link exposure, fairness
- [SETUP.md](SETUP.md), intake form setup, ICP prompt customization, routing thresholds, email templates
- [Catalog architecture principles](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/architecture-principles.md), patterns shared across every template in the collection
