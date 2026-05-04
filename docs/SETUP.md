# Setup notes

Specifics that don't fit cleanly in the README's Quickstart. Read this before activating in production.

## Intake form setup

You need a form that posts JSON to a webhook URL. The Config node uses `||` fallbacks so minor field-name variation doesn't break the chain.

**Keep it under 6 fields.** Longer forms kill completion rates, and the marginal field rarely improves Claude's scoring. The fields the workflow expects:

| Field | What for | Required |
|---|---|---|
| `name` | Email greeting and Sheets log | Yes |
| `email` | Where the routed email goes | Yes |
| `company` | ICP signal: company size, industry inferred from name | Yes |
| `role` | ICP signal: founder vs. ops vs. junior | Yes |
| `challenge` | The free-text "what are you trying to solve" field, the highest-signal input | Yes |
| `timeline` | ICP signal: ready-to-buy vs. exploring | Optional, nice to have |
| `budget` | ICP signal: serious budget vs. tire-kicking | Optional, often inflated, treat with skepticism |

### Tally

1. Create a new form, add the fields above.
2. **Settings** > **Integrations** > **Webhook** > paste your n8n webhook URL.
3. Enable **Sign webhooks with secret** (Tally Pro), copy the secret, and verify the signature in n8n with a Code node before processing if security matters.
4. Tally posts the field values keyed by field label. Edit field labels to match the names in the Config node (`name`, `email`, etc.) for clean field mapping.

### Typeform

1. Create the form, add the fields.
2. **Connect** > **Webhooks** > add the n8n webhook URL.
3. Typeform's payload nests fields under `form_response.answers[]` keyed by question ID, not label. The simplest fix: add a small Code node after the webhook that maps Typeform's payload to the flat schema the Config node expects. The included Config node won't read Typeform's nested format directly.

### Google Forms

Google Forms doesn't natively post webhooks. Two options:

1. **Apps Script trigger**: open the form, **Extensions** > **Apps Script**, paste a small `onFormSubmit` script that POSTs the response JSON to your n8n webhook URL.
2. **Zapier / Make as middleman**: free tier on either is enough for low-volume intake.

The Apps Script route is free and direct. The Zapier route is easier to set up if you already have Zapier.

## ICP prompt customization

The prompt lives inside the **Qualify Against ICP** node. The CRITERIA block has three sections you edit per deployment.

**Be concrete.** Concrete criteria score better and are harder to game with prompt injection.

Bad (vague):
```
Ideal: good-fit prospects with budget
Borderline: maybe a fit
Not a Fit: bad leads
```

Good (concrete):
```
Ideal: founder, head of operations, or head of marketing at a B2B SaaS company between 10 and 200 employees, with a stated revenue or customer-retention problem, timeline within 90 days, mentions a real budget number or a strong budget signal (e.g., "we have funding").

Borderline: right role but vague problem, or right problem but no timeline, or right everything but solo founder under 10 employees (might be a fit, might not yet).

Not a Fit: agencies looking for white-label services, students, freelancers offering similar services to ours, no budget indicated and stated "exploring options", purely technical developers building their own tools, requests for free advice with no commercial intent.
```

The "Not a Fit" section is where most of the qualification value comes from. It's also where bias is most likely to creep in, see [`SECURITY.md`](SECURITY.md). Re-read it weekly.

### How to write criteria without prompt injection vulnerability

The single biggest defense is keeping instructions and data structurally separate in the prompt. The template already does this:

- Instructions and CRITERIA appear before the prospect data block
- Prospect data is injected as labeled lines (`Name: ...`, `Challenge: ...`) not as a freeform paragraph or a JSON blob
- The closing instruction (`Return only valid JSON. No markdown fencing.`) is repeated after the data block

When you customize, **don't break the structure**. In particular:

- Don't move the data block above the criteria
- Don't add a free-text "anything else?" field that gets injected as raw paragraph
- Don't ask Claude to `consider any additional context the prospect provides`, that phrase invites the model to follow new instructions buried in the form

If you genuinely need a free-text catch-all, route it through a Code node that strips obvious injection patterns (`ignore previous`, `system:`, `</prompt>`) before the prompt build. Not a perfect filter, but raises the cost of low-effort attacks.

## Calendly setup, gating the booking link

The whole point of the template is that the Calendly URL is **never** published anywhere a non-qualified person can find it. Concretely:

1. **Create a fresh Calendly event type** specifically for inbound qualified leads, e.g., `Qualified Discovery Call`.
2. **Do not put this URL in your email signature, on your website, on LinkedIn, in your bio, or in any public document.**
3. The URL goes into the Config node's `calendly_link` field and nowhere else.
4. If you currently publish a Calendly URL publicly, replace that public URL with a link to your intake form. Anyone who wants to book has to go through qualification first.

If you maintain other public Calendly URLs (for podcast guests, partners, existing customers), use a different event type for each so a leaked URL can be disabled without affecting the qualified-lead flow.

## Routing thresholds, tuning what counts as Qualified vs Borderline vs Not a Fit

Because the model returns one of three exact strings (`Qualified`, `Borderline`, `Not a Fit`) and the Switch node routes on exact match, "tuning" happens in the prompt, not in n8n.

To make the workflow stricter (fewer Qualified, more Borderline):

- Tighten the Ideal section with hard cutoffs (`must mention a specific dollar figure`, `company must have raised funding or be profitable`)
- Move some criteria from Ideal into Borderline (`solo founders go to Borderline by default`)
- Add adversarial examples to Not a Fit (`students using free trials count as Not a Fit even if they fit other criteria`)

To make it more lenient:

- Widen Ideal with synonyms and adjacent roles
- Reduce the number of conditions in Ideal that all have to be met
- Move some Borderline criteria into Ideal

The audit log in Google Sheets is your tuning data. After 50 to 100 submissions, look at:

- Qualified rows that turned out to be bad fits in the call: tighten Ideal
- Borderline rows that you ended up booking and they were great: loosen Ideal
- Not a Fit rows where you wish you'd at least had the conversation: loosen Ideal or add a "Borderline-by-curiosity" bucket

Confidence score: the prompt asks for a 0-100 confidence. You can use this in the Switch node by adding a fourth rule like `score=Qualified AND confidence<60` to route low-confidence "Qualified" cases through manual review. Worth adding once you have enough data to see whether the confidence numbers correlate with reality.

## Email templates for each routing path

The three Gmail nodes ship with sensible defaults, but the bodies are where personality lives. Customize each one.

### Qualified, the booking-link email

```
Hi {{ $json.name }},

Thanks for reaching out. Based on what you shared about [reference something specific from $json.challenge], I think there's a strong fit and I'd love to learn more.

Book a time that works for you: {{ $json.calendly_link }}

A heads-up: the call is 30 minutes, focused on [what the call covers], and I'll come prepared with [what you'll bring]. Look forward to it.

{{ $json.your_name }}
```

Reference one specific thing they said in the form. The whole point of qualification is that you read the submission, a generic warm email tells them you didn't.

### Borderline, the follow-up question email

```
Hi {{ $json.name }},

Thanks for getting in touch. Before we schedule time, I want to make sure a call would actually be useful for both of us.

Could you share a bit more about [YOUR SPECIFIC QUESTION]? A few sentences is enough.

I'll follow up once I've had a chance to read your reply.

{{ $json.your_name }}
```

Common follow-up questions:
- `What does success look like for you 90 days after solving this problem?`
- `What have you tried so far, and what didn't work?`
- `Who else on your team would be involved in evaluating this?`
- `What's your timeline, are you ready to start in the next 30 days or exploring?`

The goal is to get one signal that resolves the borderline classification. Pick a question that you genuinely can't tell from the form data.

### Not a Fit, the polite-decline email

This one matters most. A bad decline email burns a small amount of goodwill at scale. A good one builds reputation, especially because LinkedIn-style audiences talk about how they're treated.

```
Hi {{ $json.name }},

Thanks for reaching out and for taking the time to share what you're working on.

After reading your intake, I don't think I'm the right fit for what you need right now, [one honest sentence on why, referencing $json.challenge if you can].

A few alternatives that might actually help:
- [Specific resource: a free guide, a community, a tool]
- [A referral if you know someone in your network who is a better fit]
- [If neither, a "feel free to follow my LinkedIn for content on this"]

Wishing you the best with it.

{{ $json.your_name }}
```

The honest reason is the part most people skip and the part that earns the most goodwill. "Your team is too small for what I work on" or "this is a problem better solved by [adjacent provider]" lands better than a vague "we're not the right fit."

If you can't find a real alternative resource, you're probably overusing the Not a Fit bucket, widen Borderline.

## Google Sheets schema

Single tab named `Intake`. Column headers in row 1, exactly:

```
Submitted At | Name | Email | Company | Role | Score | Confidence | Reasoning
```

The `Log All to Sheets` node writes to these columns by header name (mappingMode: defineBelow). If you rename a header, update the node's column mapping or the append silently writes to the wrong column.

Optional additional columns you might add:

- `Challenge` (the free-text challenge field, useful for tuning)
- `Timeline` (useful for follow-up cadence)
- `Email Sent` (which of the three emails fired, useful for audit)
- `Reviewed` (a manual yes/no checkbox you fill in for borderline rows)

For an Airtable equivalent: same schema, set the Airtable node's table to `Intake`, field types: Date, Single line text, Email, Single line text, Single line text, Single select (Qualified/Borderline/Not a Fit), Number, Long text.

For a CRM equivalent (HubSpot, Pipedrive, Attio): map `Name`/`Email`/`Company`/`Role` to the standard contact fields, and `Score`/`Confidence`/`Reasoning` to custom fields on the contact. Most CRMs let you create custom fields in 30 seconds.

## Optional, AI commentary on weekly trends

If you want to add a weekly summary of what the AI is seeing in your intake (`30% of this week's submissions were Borderline, mostly because timeline was unclear`), add a separate scheduled workflow that:

1. Reads the past 7 days of rows from the `Intake` sheet
2. Sends them to Claude with a prompt like `summarize the past week's qualification data in 3 bullets`
3. Posts the summary to Slack or email

This is a separate workflow, not a modification of the booking flow. Easier to build, easier to disable if it gets noisy.

## Troubleshooting credentials

- **Anthropic API key fails**: confirm the key in the Anthropic console isn't expired and has organization access to the Claude Sonnet model.
- **Gmail OAuth fails after a few weeks**: Google rotates OAuth tokens. Reauthorize the credential in n8n.
- **Sheets append fails with "permission denied"**: confirm the Google account behind the Sheets credential has edit access to the specific spreadsheet (not just `anyone with link can view`).
