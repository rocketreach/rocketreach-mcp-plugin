---
name: enrich-person
description: Look up one person, or enrich a list, CSV or spreadsheet of people, by LinkedIn URL, name + employer, email, phone, NPI number or RocketReach ID. Returns each person's profile and verified contact info (emails, phones). For a list, returns the same rows in the same order with contact columns added, a mark on rows with no match and a flag for possible job changes. Use when the user asks to enrich, fill in or append emails or phone numbers for a person, a sourcing sheet, a lead list or a set of LinkedIn URLs. Not for filling gaps another provider left (use waterfall-enrich) or building a list from criteria (use build-list).
---

# Enrich Person

Take an identifier for a single person and return their RocketReach profile with contact info.
For several people at once (a pasted table, a CSV or spreadsheet, a set of LinkedIn URLs), follow [Enriching a list](#enriching-a-list) instead of the workflow below.

## Input

The user will provide at least one of these to identify the person:

- LinkedIn URL
- Name + current employer (both required together)
- Email address
- Phone number (resolved to a profile via person_search first — see step 2)
- NPI number (US healthcare professionals)
- RocketReach Profile ID

Examples:

- `/rocketreach:enrich-person www.linkedin.com/in/jamesgullbrand`
- `/rocketreach:enrich-person jamie@rocketreach.co`
- `/rocketreach:enrich-person +12076717456`
- `/rocketreach:enrich-person Jamie Gullbrand at RocketReach`
- `/rocketreach:enrich-person Jamie Gullbrand at www.rocketreach.co`
- `/rocketreach:enrich-person candidates.csv - personal emails and mobiles, and flag anyone who changed jobs`
- `/rocketreach:enrich-person Fill in the work email and direct dial for each lead in this list` (rows pasted below)

## Workflow

1. **Identify the person.** Pick the strongest identifier the user gave. A RocketReach profile ID, NPI, email, or LinkedIn URL resolves a single person directly; name + current employer usually does too. A **phone number is not a person_lookup identifier** — resolve it to a profile via person_search first (step 2). If they only gave a name, ask for the employer too, since name alone is ambiguous.
2. **Disambiguate / resolve to a profile (only if needed).** If the input is a phone number, a vague role, or a name without a deterministic identifier, call person_search with the parsed cues (phone, current_employer, name, current_title) and page_size: 5.

   Resolution rules:
   - Single result → mark auto-resolved, proceed to enrichment.
   - Top result high confidence (matches all input cues) → present the candidate to the user and proceed.
   - Multiple plausible candidates → present top 3 with name, title, current employer, location. Ask the user to pick. Mark ambiguous until picked.
   - Zero results → mark failed, ask the user for a more specific identifier.
3. **Pick the lookup type and confirm they have enough credits.** Depending on the user's plan, they will have one of the following types of credits. If the user has multiple active credit types, then we should confirm with the user which type should be used before continuing. The enrichment will consume 1 lookup credit (plus 1 person_export credit if issued on the user's plan; silently skipped if not issued).
   - Premium Credit - A or A- grade email or phone
   - Standard Credit - A or A- grade email only
   - Phone Credit - When a phone is returned
   - Enrich Credit - When the contact exists in our database
4. **Call person_lookup** with the resolved identifier and the lookup type. Preferred identifier order: RocketReach profile ID → NPI → email → LinkedIn URL → name + employer. A phone-based lookup uses the profile ID resolved in step 2.
5. **Handle pending lookups.** The lookup is asynchronous. If it returns `status: pending`, the contact is still resolving — tell the user results are still verifying and that final verified emails/phones will follow. Poll via check_person_status with the returned profile_id, respecting the response's retry_after_seconds hint (~3s between polls). check_person_status does not consume credits.
6. **Display Credit Cost.** Display if a credit was charged for the lookup. If the criteria below wasn't met, then we can say that no credit was used.
   - Premium Credit - A or A- grade email or phone
   - Standard Credit - A or A- grade email only
   - Phone Credit - When a phone is returned
   - Enrich Credit - When the contact exists in our database
7. **Format the contact card.** Use the output template below.

## Enriching a list

Use this path when the user gives several people at once. The user's rows come back in the same order with contact columns added; no row is dropped.

1. **Read the rows and map the columns.** Find the columns that identify a person: LinkedIn URL, name, company, email, NPI number or RocketReach ID. Show the mapping and the first three rows, and let the user correct it.
   - A row needs a LinkedIn URL, a name plus company, an email, an NPI number or a RocketReach ID. List the rows that have none of these as skipped, so the user can add details.
   - Rows that identify the same person share one lookup; fill each of them from its result.
2. **Ask what to fill, once,** if the user hasn't said: work emails, personal emails, phones, or any mix. Offer "mobile only" when the user mentions mobiles.
3. **Call account.** Note `credit_model`, which lookup credit types are issued (`allocated` > 0) and how many remain.
4. **Preview what is on file.** On a legacy account searches cost nothing, so do this by default. On a Universal Credits account (`credit_model: universal`) each search that returns results is charged: skip this step unless the user asks for it, and say that it is charged.
   - Match the rows with person_search. Pass the LinkedIn URLs together as `link` (up to 100 per call, `page_size: 100`). For a row without a URL, search the `name` in quotes plus `current_employer`, `page_size: 3`.
   - From each match's `teaser`, note whether a work email (`professional_emails`), a personal email (`personal_emails`) or a phone (`phones`) is on file. To tell mobiles from other phones, search the matched profile `id`s with `contact_method: "mobile"`.
   - If the user asked about job changes, search the matched `id`s with `job_change_signal: ["Company Change::three_months", "Promotion::three_months"]` and flag whoever comes back.
   - A row with no match, or with several plausible matches for a name, is not a failure. Mark it, and still send it to the lookup if it has a LinkedIn URL or an email.
5. **Confirm one plan.** Show the counts, the credit type and the balance, and wait for "go". For example:

   > 20 rows: 19 matched, 1 skipped (no LinkedIn URL or company). 12 have a personal email on file and 9 a mobile; 3 changed jobs in the last three months. Looking up all 19 uses Premium credits (1,240 left), and a lookup is charged only when it finds an A/A- email or phone. Go, or only the 14 with something on file?

   - Use the cheapest issued credit type that returns what the user asked for: `standard_lookup` for emails only, `phone_lookup` for phones only, `premium_lookup` for both. With only `standard_lookup` credits, say that phones can't be filled.
   - Say when the balance is lower than the lookups planned, and that each charged lookup also uses 1 person_export credit if the user's plan issues them.
   - Do not look anyone up before the user answers.
6. **Run the lookup.** Call bulk_person_lookup once per 100 people, with one query per person and `lookup_type` set on each query. Identify each person by the strongest identifier available: the profile ID matched in step 4, then LinkedIn URL, email, NPI number, name + employer. If the user names a list to save the contacts to, pass it as `profile_list_name`.
   - The batch returns `status: pending` with an `rr_request_id`. Poll check_person_status with that `rr_request_id` every 3-5 seconds (respect `retry_after_seconds`) for up to 90 seconds. Then report what has finished, and include the `rr_request_id` so the user can ask for the pending rows later.
   - If a call fails partway (`insufficient_credits`, a rate limit), stop, report what finished and keep the results so far.
   - For more than about 500 people, suggest Upload List in the RocketReach web app or the RocketReach API instead, because MCP lookups are rate-limited.
7. **Return the same rows.** Use the list output template below.

## Output

Lead with a header line, then present the returned fields below. Not every field is populated for every profile - show what is present. Only include contact data that is available based on the credit type used - Standard (contact data is limited to email only), Premium (emails + phones), Phone (emails + phones), Enrich (no contact data),

`[Name] -  [current_title] at [current_employer] · [location]`

| Field | Value |
| --- | --- |
| Name | [name] |
| Title | [current_title] |
| Employer | [current_employer] ([current_employer_domain]) |
| Location | [city], [region], [country] |
| LinkedIn | [linkedin_url] |
| Best Work Email | [recommended_professional_email] (grade) |
| Best Personal Email | [recommended_personal_email] (grade) |
| Best Phone | [the phone in phones[] marked recommended] (type) |
| Other Work Emails | [remaining professional emails from emails[], with grades] |
| Other Personal Emails | [remaining personal emails from emails[], with grades] |
| Other Phones | [remaining phones from phones[], with types] |
| Experience | [job_history[]: company, title, dates] |
| Education | [education[]: school, degree] |
| RocketReach ID | [id] |

Pick the "best" of each directly from the dedicated fields: Best Work Email = recommended_professional_email, Best Personal Email = recommended_personal_email, Best Phone = the entry in phones[] flagged recommended. List every other entry from emails[] (split by type: professional vs personal) and phones[] in the matching "Other" row. Each email in emails[] carries a type (professional / personal) and a grade - always show the email grade (A / A- / B).

## Output - List

Lead with one line: `[N] rows: [x] enriched, [y] no contact data found, [z] no match, [s] skipped. Credits used: [n].`

Then the user's own columns, in their order, followed by only the columns they asked to fill:

| [the user's columns] | Match | Work email (grade) | Personal email (grade) | Phone (type) | Current company | Note |
| --- | --- | --- | --- | --- | --- | --- |
| | matched / no match / skipped | | | | | |

- Work email = recommended_professional_email. Personal email = recommended_personal_email. Phone = the entry in phones[] flagged recommended, or the best mobile when the user asked for mobiles only.
- Leave a cell empty when nothing was found; never guess a value or fill one from general knowledge.
- Note: `possible job change` when RocketReach's current employer differs from the company on the user's row, or when the job-change search in step 4 flagged the person; `pending` for a lookup that hadn't finished.
- In Claude Code, also save the table as a CSV next to the input file, under a new name. Never overwrite the user's file.
- Say that the lookups are saved to the user's RocketReach My Contacts.

## Next Steps

- `/rocketreach:enrich-company`: look up the contact's employer for firmographic detail.
- `/rocketreach:build-list`: find more people at the same company or in the same role.
- `/rocketreach:prospect`: build a ranked list of similar prospects.
- `/rocketreach:verify-email`: check an address before sending to it.

## Notes

- **Asynchronous lookups.** Some lookups resolve immediately; others return pending and require polling via check_person_status. Typical resolution is a few seconds. The workflow handles both.
- **Several people at once.** Use [Enriching a list](#enriching-a-list): one plan, one confirmation and one bulk_person_lookup per 100 people instead of repeated person_lookup calls. Report the credits actually charged, which can be lower than the plan (step 6 of the single-person workflow lists when a lookup is charged).
- **Credit asymmetry.** person_export is silently skipped if not issued on the user's plan — the lookup still succeeds, but the reported cost should reflect what was actually charged (1 lookup credit only in that case).
- **Healthcare data presence varies.** NPI, specialization, and credentials are populated only when the resolved person is in RocketReach's US healthcare data set. Their absence is not an error.
- **Host-level prompts.** The person_lookup tool is marked destructiveHint: true, so the AI client will prompt the user for permission before the lookup call. This is the per-call safety net; the skill should narrate it cleanly rather than try to suppress it.
