---
name: prospect
description: Describe your ideal customer in plain English and get a ranked table of decision-makers with verified contact data
---

# Prospect

Turn a plain-English description of an ideal customer into a ranked list of decision-makers with verified contact info, in one flow.

This runs the full pipeline: search for the right people, rank them and show who has contact data on file, then enrich the ones the user picks. Use build-list instead if the user only wants to browse matches without spending credits.

## Input

The user describes their ideal customer in plain English.

- Title / management level / department - required (must include at least one)
- Industry - optional
- Company Size - optional
- Location - optional
- Company traits such as tech stack, funding or revenue - optional
- How they want to reach people (work email, direct dial, mobile) - optional
- A timing signal such as hiring, funding news or a recent job change - optional

If the description is too vague to search well, ask 1-2 quick questions to clarify further.

## Examples

- `/rocketreach:prospect VPs of Sales at US SaaS companies with 200-1,000 employees, with work emails and direct dials`
- `/rocketreach:prospect Heads of Marketing at EU e-commerce companies with 100-500 employees`
- `/rocketreach:prospect CTOs at fintech startups in NYC`
- `/rocketreach:prospect Procurement directors at large manufacturers using SAP`
- `/rocketreach:prospect SDR leaders at companies using Salesforce and Outreach that are hiring for sales roles`

## Workflow

1. **Parse the ICP into search filters.** Use person_search to map to the fields outlined below
   - Job title → current_title (pass alternatives as a list, for example "VP of Sales", "Vice President of Sales", "VP Sales")
   - Management level → management_levels
   - Department → department
   - Location → location, or country for a whole country
   - Company Industry → company_industry
   - Company Size → company_size (ranges such as 200-1000)
   - Company Revenue → company_revenue
   - Reach by → contact_method ("work email", "direct dial", "mobile", "office phone", "personal email"; comma-separate to require all, pipe-separate for any)
   - Timing → job_change_signal, company_job_posting_signal, company_news_signal or company_intent. company_intent works only on plans with intent data, and only for topics selected in the account's intent settings, spelled exactly as they appear there.

   The management_levels, department, and company_industry fields match exact stored values only. For each one you use, call list_filter_values with the field and one or two key words from the ICP, then pass the returned `value` exactly. A guessed value silently narrows the search or empties it, so if nothing matches, tell the user and offer the closest returned values before searching. A word like "SaaS" or "startup" is not a stored industry: say which values you used in its place. Signal values need a `::window` suffix, for example `Sales Roles::three_months`. No credits consumed. Pass `location` as free text (a city, state, country, or zip code) without a lookup.

   Add contact_method only when the user says how they want to reach people. It keeps the list to people who can be reached that way before any lookup is run.

   Tech stack and funding are company filters that person_search does not have. When the ICP names one, call company_search first with techstack or total_funding plus the industry, size and location (page_size up to 100), then pass the returned company IDs to person_search as company_id along with the person filters.
2. **Check Credits available.** Call account once. Capture `credit_model`, the user's lookup credit balance, person_export issuance, and daily API call limit.
   - On a Universal Credits account (`credit_model: universal`), each search that returns results is charged. Tell the user how many searches the run needs (one, or two to three with a company search or a timing signal) and ask before step 3.
   - If the user is on a free plan or has fewer than 10 lookup credits, say so now, so the preview in step 5 is not a surprise.
3. **Discover Candidates.** Call person_search with the parsed filters. Defaults:
   - page_size: 25, or the number the user asked for, up to 100.
   - order_by: relevance.

   Note `pagination.total`. If fewer people match than the user asked for, say so and suggest which filter to relax.
4. **Rank by ICP fit before any lookup.** Use only what the search returned:
   - Strong - the title is the role the user asked for, and the teaser shows a work email (`professional_emails` not empty) or a phone (`phones` not empty).
   - Good - the title is a close variant (a senior, regional or segment version of the role, or "Head of") and contact data is on file.
   - Partial - the person matches the filters but has no work email or phone on file, or the title is a loose match.

   If the ICP has a timing signal, run the same search once more with the signal filter added, and put the people it returns first within each tier. Give every row a short reason.

   If that search fails with company_intent, keep the ranking without intent. Say intent could not be checked because the plan may not include intent data or the topic isn't selected on the account, that access is on the Ultimate and Custom plans, and offer another timing signal. Never say these people or companies are showing intent.
5. **Preview Candidates and ask who to enrich.** Present the ranked candidates using the preview template below, with the total number of matches and the filters used. Then ask which people to look up, by row number, "top N" or "all", with a default of the top 10. Restate the credit cost:
   - Each person looked up consumes 1 lookup credit when contact data is found (+ 1 person_export credit if issued). Your current balance: [N] lookup credits available.
   - Pause for confirmation. Do not consume credits before the user responds.
6. **Batch enrichment.** On confirmation, call bulk_person_lookup once with one query per chosen candidate, using each candidate's profile ID from the search (up to 100 per call):
   - Each query is charged like a single person_lookup. If any query is invalid, the whole call is rejected with no credits charged.
   - The batch returns `status: pending` with an `rr_request_id`. Poll check_person_status with that `rr_request_id` every 3–5 seconds (respect `retry_after_seconds`) until no record is still pending or 60 seconds pass. Surface any remaining unresolved at the end.
7. **Format the output.** Use the output template below.

## Output

### Preview (before any lookup)

Prospects matching: [ICP summary] - showing [N] of [total] matches

| Filter | Value |
| --- | --- |
| current_title | VP of Sales, Vice President of Sales |
| company_size | 200-1000 |

| # | Name | Title | Company | Location | Work email on file | Phone on file | ICP Fit | Why |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | Yes / No | Yes / No | Strong | Exact title; company hiring for sales roles |
| 2 | | | | | Yes / No | Yes / No | Good | Regional VP |

### Contact details (after lookup)

Leads matching: [ICP summary]

| # | Name | Title | Company | Best Work Email (grade) | Best Personal Email (Grade) | Best Phone | ICP Fit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | | Strong |
| 2 | | | | | | | Good |

Best Email = recommended_professional_email (or recommended_personal_email if no work email), Best Phone = the phones[] entry flagged recommended.

Summary: Found X matches, enriched Y. Z credits used ([type]).

## Next actions

- `/rocketreach:verify-email` - check an address before sending.
- `/rocketreach:enrich-person` - drill into one of the resulting leads.
- `/rocketreach:enrich-company` - look up one of the employer companies in detail.
- `/rocketreach:build-list` -  for a search-only pass before committing to enrichment credits.

## Notes

- **Host-level prompts during batch.** bulk_person_lookup is destructiveHint: true, so the user's AI client may ask for permission before the call. One bulk call means one prompt for the whole batch, where separate person_lookup calls would prompt once per person.
- **person_export asymmetry.** Plans without person_export credits issued will see the lookup succeed but the export credit silently skipped. The reported cost should reflect what was actually charged.
- **Pending lookups.** Some lookups take longer than a few seconds to resolve. The batched polling pattern handles this; if any remain unresolved after 60 seconds, surface them as pending in the summary so the user knows to check back.
- **Search-result quality varies by ICP specificity.** Very broad ICPs ("any executive") will produce many low-fit candidates; very narrow ICPs may return < 10 candidates. Iteration Options should propose concrete refinements based on the actual result distribution.
- **On file is not verified.** The teaser shows that a work email or phone exists for the person. The address, number and grade come back only from the lookup, so don't call a preview row verified.
- **Industry filters are approximate.** A company filed under a software industry is not always a SaaS company. Tell the user to scan the preview before picking people.
