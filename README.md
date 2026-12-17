# HighLevel and Jobber two-way sync

**Test build, not production. Built and tested in November 2026, wound down on December 9, 2026 when the HighLevel trial was ending.** It can no longer be run live, so this repo shows it through the workflow exports and screenshots.

Many home-service companies take leads in a marketing CRM and run the work in a separate field-service tool. Someone retypes each lead, and the CRM never finds out which leads became paid jobs. This build connects the two (HighLevel and Jobber) through n8n, for a made-up water treatment company: leads go out to the job system, and quotes, jobs and dollar values come back to the lead they started from, along with the ad click that produced it.

![HighLevel pipeline board with stages Sent to Jobber, Quote Sent, Quote Approved, Booked and Completed. A test lead sits in Booked at $3,200 and another in Completed, marked Won, at $6,000.](docs/images/pipeline-board.jpg)

*The test pipeline in HighLevel, captured December 9, 2026. All leads are fake. The column totals also include cancelled test jobs.*

## What it shows

- **Two-way integration:** REST, GraphQL, OAuth, signed webhooks, and a clear owner for each piece of data so the systems don't overwrite each other.
- **Handling the messy cases:** repeat deliveries, returning customers, cancelled jobs, deleted jobs, and calls that should be refused.
- **Ad attribution to revenue:** click IDs and campaign tags follow the lead to the finished job, then into Google and Meta conversion payloads with hashed email and phone.
- **Knowing when it breaks:** failed runs send an email, and a separate check compares both systems twice a day to catch events that never arrived.
- **Honest testing:** what was run, what went wrong, and what was never exercised are all written down in the [test log](docs/test-log.md).

## How it works

```mermaid
flowchart LR
  F["HighLevel form<br/>contact, water questions,<br/>hidden ad click fields"] --> L["1. Lead to Jobber"]
  L --> R["Jobber client<br/>and request"]
  L --> O["HighLevel opportunity<br/>one per job"]
  R --> J["Jobber quote or job<br/>sent, approved, created,<br/>closed, deleted"]
  J -->|signed webhook| S["2. Jobber status<br/>to HighLevel"]
  S --> O
  S -->|job won or reversed| C["3. Conversion reporting"]
  C --> G["Google Data Manager<br/>validate-only"]
  C -.-> M["Meta payload<br/>built, not sent"]
  C -.-> X["Google retraction<br/>built, not sent"]
  D["4. Sync check<br/>7am and 3pm"] --> E["Email alert"]
  L -.->|on failure| A["5. Error alert"]
  S -.->|on failure| A
  C -.->|on failure| A
  D -.->|on failure| A
  A --> E
```

1. **A lead fills in the HighLevel form.** Hidden fields pick up the click IDs and campaign tags from the link. HighLevel sends the lead to n8n with a secret header; calls without it are refused.
2. **n8n finds or creates the customer in Jobber.** It looks for a stored Jobber ID, then the email, then the phone number, and only then creates a new client.
3. **Jobber gets a request the technician can use.** The title reads like "Free water test: Well, Iron or rust stains", and a pinned note holds the lead source and the form answers.
4. **Jobber reports back.** A quote sent or approved, or a job created, closed or deleted, moves that job's own HighLevel opportunity to the right stage with the right dollar value. A finished job is marked Won. A cancelled or deleted job is marked Lost.
5. **A Won job goes to conversion reporting.** n8n normalizes and hashes the email and phone, then builds the Google and Meta events. If a Won job is later reversed, it builds a Google retraction.

| The lead form | Ad data on the contact |
|---|---|
| ![HighLevel form with name, phone, email, water source, main water problem and household size](docs/images/lead-form.jpg) | ![Contact fields showing a simulated gclid and the tags google, cpc and water-test-spring](docs/images/contact-ad-fields.jpg) |

![HighLevel workflow with a form trigger and a webhook step, next to the list of click ID, UTM and water question fields it sends](docs/images/highlevel-webhook-mapping.jpg)

*The HighLevel workflow and the fields it sends to n8n.*

![Opportunity for the fake customer Rosa Revenuetest in the Completed stage, status Won, value $2,450](docs/images/opportunity-won.jpg)

*A test job after it was completed in Jobber: the sync moved it to Completed, marked it Won and set the $2,450 value.*

## Real vs. simulated

| Part | What actually happened |
|---|---|
| HighLevel and Jobber | Real APIs and webhooks, on a trial account and a developer test account |
| Company, leads and jobs | Made up |
| Ad clicks | Simulated: made-up click IDs in test links. No ads, no spend |
| Google conversion event | Sent to Google's live Data Manager API in **validate-only** mode, against a demo Google Ads account. Google checks the request and records nothing |
| Meta conversion event | Payload built and shown in the run. **Never sent** |
| Google retraction for a reversed sale | Payload built only. **Never sent** |

## How it was tested

Tested by hand, end to end, from November 13 to 18, 2026. The main results:

- **Full path:** a simulated Google click became a lead, a Jobber request, a booked job and a Won $2,450 opportunity with its click ID intact. A second run used an iPhone and a different click ID type (`wbraid`).
- **Quotes:** one $3,200 quote moved the same opportunity through Quote Sent, Quote Approved and Booked, with no duplicate.
- **Reversals:** cancelled and deleted jobs went to Lost without touching the customer's other jobs.
- **Security:** forged Jobber signatures and calls without the right secret were rejected.
- **Duplicates:** a replayed Jobber event and the same lead sent twice, 2 seconds apart, were each processed once.
- **Hashes:** rechecked with a separate script, and they matched.
- **Sync check:** against 7 days of test data it flagged nine form fills without an opportunity: three whose sync runs had errored and six whose records had been deleted in cleanup. It raised no false alarms on 8 jobs. With the status sync switched off on purpose, it caught a missed $100 job and sent the email.

Testing also found real bugs, including a duplicate opportunity caused by HighLevel returning a field under a different name in search results. Those, and the cases never tested, are in the [test log](docs/test-log.md).

There is no automated test suite. For this public copy, the exports were cleaned and their code was checked for syntax offline. They have not been imported or run again.

## Known limits

- **Contact edits made in Jobber are not copied back to HighLevel.**
- Price changes after a job is created, invoices, payments and declined quotes are not synced.
- A repeat job created directly in Jobber gets its own opportunity but no ad attribution. The click stays with the job that came from the lead.
- The Google payload has ad consent hard-coded as granted. A live version must pass the customer's real choice.
- It is unconfirmed whether a Google Ads retraction matches a conversion uploaded through Data Manager. Retractions don't work for `wbraid` conversions, and Meta has no retraction.
- Meta rejects events older than 7 days, so jobs finished later than that would need another approach.
- Jobber does not resend a status update that fails after n8n has answered. It alerts, but replaying a failed run was not tested.
- Steps that create records for a new lead never retry, to avoid duplicates. The step that creates an opportunity for a job made directly in Jobber still does, so a timeout there could create a duplicate.
- The sync check can't see deleted jobs, and it was not recorded working on its own schedule. If n8n is down, neither the check nor the alert runs.

## What's in this repo

| Path | What it is |
|---|---|
| [workflows/highlevel-lead-to-jobber.json](workflows/highlevel-lead-to-jobber.json) | Lead out (28 steps) |
| [workflows/jobber-status-to-highlevel.json](workflows/jobber-status-to-highlevel.json) | Quote and job status back (44 steps) |
| [workflows/conversion-reporting-google-validate-only.json](workflows/conversion-reporting-google-validate-only.json) | Hashing and the Google and Meta payloads (9 steps) |
| [workflows/daily-sync-check.json](workflows/daily-sync-check.json) | Twice-daily comparison (9 steps) |
| [workflows/sync-error-alert.json](workflows/sync-error-alert.json) | Failure email (2 steps) |
| [docs/test-log.md](docs/test-log.md) | What was tested, what broke, what wasn't tested |
| [docs/api-notes.md](docs/api-notes.md) | API behavior found while building |
| [samples/highlevel-webhook-payload.json](samples/highlevel-webhook-payload.json) | What HighLevel sends for a fake lead |

Account IDs, credentials and contact details are replaced with placeholders.

## Run it yourself

You need n8n, a HighLevel sub-account and a Jobber developer app. The original accounts are not available.

1. **HighLevel:** create a pipeline with the stages New Lead, Sent to Jobber, Quote Sent, Quote Approved, Booked and Completed, and allow more than one opportunity per contact. Add the contact and opportunity fields named in the workflows' "Sync Config" step, three contact dropdowns for the water questions, and a form that includes those dropdowns plus hidden fields for the click IDs and UTMs.
2. **n8n:** import `sync-error-alert.json` and `conversion-reporting-google-validate-only.json` first, then the other three. Connect your credentials and replace every value starting with `YOUR-`, including the two workflow IDs, and `you@example.com`.
3. **HighLevel workflow:** on form submission, send a webhook to `https://YOUR-N8N-HOST/webhook/ghl-lead-to-jobber` with an `X-Sync-Secret` header and the custom data shown in the screenshot above.
4. **Jobber app:** send `JOB_CREATE`, `JOB_CLOSED`, `JOB_DESTROY`, `QUOTE_SENT` and `QUOTE_APPROVED` to `https://YOUR-N8N-HOST/webhook/jobber-events`.
5. Test with fake leads. Keep `validateOnly` on until you have real clicks and real consent. The Jobber note also contains the words "Simulated test click", which a live version should drop.

## Design choices

- **One opportunity per job, not per customer.** With one per customer, a cancelled job and a later completed one overwrote each other.
- **Each opportunity keeps its own click.** A customer's next ad click can't rewrite where an earlier job came from.
- **One owner per field.** HighLevel owns the lead source. Jobber owns quotes, jobs and prices. The sync only writes from the owner to the other side, which also prevents loops.
- **Reporting runs separately.** A problem at Google can't undo or delay the HighLevel update.
- **Suspicious calls fail loudly.** A bad Jobber signature raises an alert, because a changed app secret would otherwise drop every update silently.
