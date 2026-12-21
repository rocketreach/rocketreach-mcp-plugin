---
name: refresh-contacts
description: Refresh stale records exported from an ATS or CRM, such as old candidates in Bullhorn or old contacts in a CSV. Finds where each person works now, flags who has moved, looks up current emails and phones, and returns the same records with the record ID kept and each new value beside the old one, plus a file of approved changes to load back. Use when the user asks to refresh, update, clean up or re-check old candidate or contact records, find out who has changed jobs since a record was saved, or replace out-of-date emails and phone numbers. Not for a list that has no contact details yet (use enrich-person), gaps another data provider left (use waterfall-enrich) or checking whether an address still works (use verify-email).
---

# Refresh Contacts

Take records that were right once and bring them up to date.
The user's file holds values already, so the job is to compare: show what changed, let the user decide, and keep every record tied to its ID.

## Input

- Records: a CSV, spreadsheet or pasted table exported from an ATS or CRM. Required.
- For each record, a way to identify the person: a LinkedIn URL (best), an email address, or a name plus the company on file.
- The record ID from the user's system. Ask for it if the export has none, since the changes can't be loaded back onto the same records without it.

## Examples

- `/rocketreach:refresh-contacts old-candidates.csv - personal emails and mobiles`
- `/rocketreach:refresh-contacts Who in this Bullhorn export has changed jobs?` (rows pasted below)
- `/rocketreach:refresh-contacts Update the phone numbers on these 2019 candidates, but leave the emails alone`

## Workflow

1. **Read the export and map the columns.** Find the record ID, name, LinkedIn URL, company, title, email and phone columns. Show the mapping and the row count, and let the user correct it.
   - Keep record IDs as text, exactly as exported, including leading zeros.
   - List rows with no usable identifier as skipped.
   - Set aside anyone marked do-not-contact, opted out or without consent before any search or lookup, unless the user says otherwise. List them as skipped and leave their flags unchanged.
   - If two rows share a record ID, ask which is right before changing either. If two IDs are the same person (the same URL or email here, or the same profile `id` after step 4), look the person up once, show the result under both IDs and ask which to update. Never merge records.
   - For more than about 500 records, suggest a first batch here and Upload List in the RocketReach web app or the RocketReach API for the rest, because MCP lookups are rate-limited.
2. **Ask what to refresh, once,** if the user hasn't said: work email, personal email, phone, or any mix. Current title and company are always compared.
3. **Check the account.** Call `account` once. Note `credit_model`, which credit types are issued and what remains, and the batch limit in `query_limits[].bulk_job`.
   - On a Universal Credits account (`credit_model: universal`), every search that returns results is charged. Say how many searches step 4 needs, including the one for mobiles, and ask before running it. If the user would rather skip it, look up only rows with a LinkedIn URL or an email, leave name-only rows as `check match`, and set each status from the lookup result.
   - On a legacy account, run step 4 without asking.
4. **Find each person and compare the job.** Use `person_search`:
   - LinkedIn URLs: pass them together as `link`, up to 100 per call, with `page_size: 100`. Tie each result to its row by `linkedin_url`, never by result order.
   - Email only: `email`.
   - Name plus company: `name` in double quotes plus `employer`, which matches a current or a previous employer, with `page_size: 3`. The company on an old record is often a past one, so `current_employer` would miss the people who moved.

   Mark each record:

   | Status | When |
   | --- | --- |
   | `same company` | The current employer matches the company on file, allowing for spelling, legal suffixes and a renamed or parent company |
   | `moved` | The current employer is a different company |
   | `no current role listed` | The profile has no current employer. This doesn't mean the record is wrong |
   | `check match` | Several profiles fit, or only the name fits. Show the top 3 and let the user pick |
   | `not found` | No profile matched. This doesn't mean the person left; leave the record as it is |

   From each match's `teaser`, note whether a personal email (`personal_emails`), a work email (`professional_emails`) or a phone (`phones`) is on file. If the user wants mobiles, search the matched `id`s with `contact_method: "mobile"` and `page_size: 100`, up to 100 `id`s per call.
5. **Confirm one plan and wait for "go".** Show the counts by status, what is on file and the cost. For example:

   > 60 records: 55 found, 3 to check, 2 not found. 31 people have moved since these were saved. 38 have a personal email on file and 41 a mobile. Looking up all 55 uses up to 55 lookup credits (1,240 left). Go, or only the 46 with something you asked for on file?

   - Legacy account: up to 1 lookup credit per person, plus 1 `person_export` credit if the plan has them; both balances must cover the batch. Leave out `lookup_type` and `reveal` so the user's own credit order applies. Phones come back only with `premium_lookup` or `phone_lookup` credits; say so if the user wants phones and has neither.
   - Universal account: list what will be revealed (`personal_email`, `professional_email`, `phone`) and set the top-level `reveal` to exactly what the user approves. Each is charged per person, only when found, and revealing it again later may be charged again.
   - If the balance doesn't cover the batch, say how many records it covers.
   - Leave out `check match` and `not found` records unless the user resolves them.
   - Do not look anyone up before the user answers.
6. **Look the people up.** Call `bulk_person_lookup`, up to the batch limit from step 3, using the profile `id` from step 4. Keep your own list of which record ID is at each position in the batch.
   - Set `profile_list_name` to `"Refresh [YYYY-MM-DD]"`, unless the user names a list. Don't send the user's record IDs or their old emails and phones, except an email used to identify someone.
   - Poll `check_person_status` with the `rr_request_id` every 3-5 seconds (respect `retry_after_seconds`) for up to 90 seconds. Match each result to its record by `query_index`, then check that its profile ID is the one you sent for that record. If they differ, stop and fix the mapping.
   - If records are still `pending`, report what has finished and give the `rr_request_id` so the user can ask for the rest later.
   - If a call fails partway (`insufficient_credits`, a rate limit), stop and keep the results so far.
7. **Compare the contact values.** For the current company, the title and each field the user asked for, set one change. Compare emails without regard to case, and phones by their digits.

   | Change | When | Default |
   | --- | --- | --- |
   | `fill` | The record is blank and RocketReach has a value | Suggest |
   | `same` | RocketReach returned the value on file, as the recommended one or any other | Leave |
   | `replace?` | RocketReach's value differs from the one on file | Ask |
   | `keep` | RocketReach has nothing for this field. Write `keep (old employer)` for a work email at a company the person has left | Leave |

   - Don't call an old value wrong because RocketReach has a different one. A personal email on file may still work.
   - A work email at a company the person has left is the strongest case for replacing. Put those first.
   - Don't put a work email in a personal email field, or an office number in a mobile field.
8. **Show the comparison and ask what to accept.** Use the output template. The user can accept all fills, all replacements, or name rows. Nothing counts as accepted until they say so.
9. **Write the load file.** Include only the records with an accepted change: the record ID, then the changed columns, under the user's own column names. Where a record has no accepted change in one of those columns, repeat its value on file. Never leave that cell blank, because an import can erase the stored value. For a replaced email or phone, offer to put the old value in a second column so it isn't lost.
   - In Claude Code, save two new CSV files next to the input: the full comparison and the load file. Never overwrite the user's export.
   - Elsewhere, return both as tables, or as files if the app can make them.

## Output

Lead with one line: `[N] records: [a] same company, [m] moved, [r] no current role listed, [c] to check, [n] not found, [s] skipped. Credits used: [x].`

Then the comparison, movers first:

| Record ID | Name | Status | Company on file | Company now | Title now | Field | On file | RocketReach (grade) | Change |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | fill / replace? / same / keep |

- One line per field that has something to decide. Count the `same` and `keep` fields instead of listing them, but list every `keep (old employer)`.
- Work email is `recommended_professional_email`, personal email is `recommended_personal_email`, and phone is the entry in `phones[]` flagged recommended, or the best mobile when the user asked for mobiles.
- Show RocketReach's grade for each email and phone, and the phone's type.
- Leave a cell empty when nothing was found. Never guess a value.

Close with who moved, which records still need a decision, and that the lookups are saved to the user's RocketReach My Contacts.

## Loading the changes back

This skill doesn't write to the ATS or CRM. The user loads the file with their own system's import or update tool, matching on the record ID.

- Suggest saving a copy of the current values and trying a few records first.
- For Bullhorn, that tool is Bullhorn's Data Loader, which can match on the Bullhorn `id`.
- If the user asks you to write the changes through another connected tool, show exactly which records and fields will change and wait for a yes. Update existing records by ID only; never create new ones.

## Next Steps

- `/rocketreach:verify-email`: check the old addresses you kept before sending to them.
- `/rocketreach:enrich-person`: look up one of the records marked `check match` once you have a LinkedIn URL.
