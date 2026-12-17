# API notes

Behavior found while building, from the vendors' docs and from live calls between November 13 and 18, 2026. Recheck before relying on any of it.

## Jobber

- GraphQL at `https://api.getjobber.com/api/graphql`, with the header `X-JOBBER-GRAPHQL-VERSION: 2026-09-25`.
- Access tokens last 60 minutes. With refresh token rotation on, each refresh replaces the old refresh token.
- The stored refresh token stopped working once, soon after a session in Jobber's GraphiQL tester. The tester authorizing the same app again is the likely cause, not a proven one.
- Webhooks carry IDs only, so the record has to be fetched. They must be answered within 1 second and can arrive more than once.
- The signature header `X-Jobber-Hmac-SHA256` is a base64 HMAC-SHA256 of the raw body, keyed with the app's client secret.
- A cancelled job and a completed job both send `JOB_CLOSED` with a `completedAt` date. The difference is whether any visit has `isComplete: true`.
- A deleted job sends `JOB_DESTROY` and can't be fetched afterwards.
- Requests can't hold custom fields, so the lead source goes on a pinned note (`requestCreateNote`).
- Quotes have `QUOTE_SENT` and `QUOTE_APPROVED`. Declined, archived and converted quotes only send `QUOTE_UPDATE`.

## HighLevel

- REST at `https://services.leadconnectorhq.com`, using a Private Integration token and the header `Version: 2021-07-28`. n8n's HighLevel node didn't support these tokens, so the workflows use HTTP Request steps.
- `POST /opportunities/search` can filter on opportunity custom fields as `custom_fields.<field id>`.
- Search results return custom field values as `fieldValueString`. Create and update responses return `fieldValue`.
- Writes by custom field key were silently ignored in testing. Writes by ID worked.
- Field names like "gclid" are reserved for built-in attribution, so the fields here are named "Ad gclid" and so on.
- Built-in attribution follows the browser session. An organic lead submitted from the same browser was tagged with the previous lead's click ID, while the build's own fields stayed correct.
- The standard workflow Webhook action sends no form submission ID, so the duplicate check uses the contact ID and a 10-minute window.

## Google Data Manager

- `POST https://datamanager.googleapis.com/v1/events:ingest` with the OAuth scope `https://www.googleapis.com/auth/datamanager`. No Google Ads developer token was needed.
- A new conversion action returned `NOT_FOUND` for roughly half an hour to an hour after it was created, then worked.
- Validate-only accepted an event sent to the wrong type of conversion action, so a pass doesn't prove the setup is right.
- If access comes through a manager account, leaving out `loginAccount` returned a 403.
- Google documents restating a conversion's value here, but no retraction. The retraction payload in this build targets the Google Ads API instead.
- Email is trimmed and lowercased, and phone is put in E.164 format, before SHA-256 hashing. Google's extra rule for Gmail addresses (dropping dots and anything after a plus sign) is not applied.

## Meta Conversions API (docs only, nothing sent)

- Phone is hashed as digits with the country code and no plus sign, which differs from Google. `fbc` is not hashed.
- `fbc` needs the click time. This build uses the time the opportunity was created as a stand-in.
- Meta's offline events guide uses `action_source: physical_store`.
- Events can't be older than 7 days, and a sent event can't be retracted.
