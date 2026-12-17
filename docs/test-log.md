# Test log

Tests ran by hand from November 13 to 18, 2026, on a HighLevel trial sub-account and a Jobber developer test account. People, jobs and ad clicks were made up. "Dry run" means the payload was built and shown, and nothing was sent.

## Lead out (HighLevel to Jobber)

| Test | Result |
|---|---|
| New lead from a Google test link | Jobber client, request and pinned lead source note created. Opportunity holds the click ID, UTMs and Jobber Request ID, in Sent to Jobber |
| New lead from a Meta test link | Same, with `fbclid` and the Facebook tags |
| Organic lead with no tags | No attribution stored. Note reads "direct / none" |
| Same person submits again | Failed the first time (see bugs). After the fix, the stored Jobber client was reused with no duplicate |
| Same lead sent twice, 2 seconds apart | First call processed, second dropped |
| Call with no secret header, and one with a wrong value | Both refused with a 403. No run started |
| Call without the source tag | Stopped, and the alert email arrived |
| Lead with the water test questions answered | Answers appear in the Jobber request title and note |

## Status back (Jobber to HighLevel)

| Test | Result |
|---|---|
| Job created from the lead's request ($2,450) | Found the lead's opportunity by Request ID and moved it to Booked with the value |
| Visit completed, job closed | Completed, Won, $2,450. Google and Meta payloads built |
| Second job made directly in Jobber ($350) | Got its own opportunity. The first was untouched |
| Second job closed with its visit removed | Only that job's opportunity went to Lost |
| Won job deleted | Moved to Lost, value kept. Google retraction payload built as a dry run |
| Quote sent, approved, then converted to a job ($3,200) | Same opportunity moved to Quote Sent, Quote Approved and Booked. No duplicate |
| Event with a forged signature | Rejected, and the alert email arrived |
| Exact replay of a real Jobber event | Signature passed, then dropped as a duplicate |

The quote was marked as sent inside Jobber, not emailed to anyone.

## Conversion reporting

| Test | Result |
|---|---|
| Completed job with a simulated `gclid` | Google's live Data Manager API accepted the event in validate-only mode. Nothing recorded |
| Completed job with a simulated `wbraid`, lead submitted from an iPhone ($3,000) | Same |
| Hashes and event times | Recalculated with a separate script. All matched |

A Meta test link sent by text and opened in iPhone Safari arrived without its `fbclid`. Safari had removed it before the form loaded. The UTMs survived. The same kind of link opened in desktop Chrome kept it.

## Twice-daily sync check

| Test | Result |
|---|---|
| 7 days of existing test data (17 form fills, 8 jobs) | Flagged 9 form fills: 3 whose sync runs had errored and 6 whose opportunities were deleted in cleanup. No job flagged |
| Status sync switched off, then a $100 job created | Flagged as missing in HighLevel, and the email arrived |
| HighLevel token missing a permission | The run failed instead of reporting "no problems" |
| Quote checks | Run on a local copy of live data only. A simulated miss was flagged |

## Bugs found and fixed

- **Repeat leads failed.** HighLevel skipped the duplicate opportunity, so the payload had no opportunity ID and the stage move returned a 404. n8n now creates the opportunity itself.
- **Custom fields stayed empty.** HighLevel silently ignored writes by field key. The build writes by field ID.
- **A duplicate opportunity appeared.** HighLevel's search returns custom field values as `fieldValueString`, while create and update return `fieldValue`, so the lookup missed the existing record.
- **The wrong credential was attached.** New n8n steps that referenced a credential by name only picked up a different one of the same type. They now reference it by ID.
- **The sync check hid real misses.** A person's later opportunity was counted for an earlier failed form fill. It now has to be created within 2 minutes of that form fill.

## Not tested

- A create step failing for real, and replaying a failed run
- Matching an existing Jobber client by email or phone (only the stored ID and the create path were used), and the email fallback in the other direction
- Leads with blank or "Not sure" water answers
- The `gbraid` click ID
- A quote approved after its job was already booked, a re-sent quote with a new total, and a quote with no matching lead
- The sync check on its own schedule: no scheduled run was recorded in the build notes
- Sending a quote by email from Jobber
