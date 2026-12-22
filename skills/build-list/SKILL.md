---
name: build-list
description: Build a list of people or companies by filtering on title, seniority, department, industry, company size, location, and more. Returns a structured table you can export
---

# Build List

Build a targeted list of people (or companies) from RocketReach and return it as a structured table.

## Input

The user describes who (or what) they want in natural language.

- Natural-language description of who or what to find.
- Type - auto-detected (people vs companies); ask once if ambiguous.
- Result count - optional (default 25, max 100).

Examples:

- `/rocketreach:build-list Product managers at Tech companies in Boston, 51-200 employees`
- `/rocketreach:build-list VPs of Sales at healthcare companies in the US`
- `/rocketreach:build-list Directors of Engineering at companies using Salesforce`
- `/rocketreach:build-list cardiologists in Boston`
- `/rocketreach:build-list companies in Maine, 200-1000 employees (company list)`

## Workflow

1. **Decide people or companies.** Determine whether the user wants people or companies from cues:
   - "VPs", "managers", "leaders", "decision-makers", "people who…" → people.
   - "Companies using…", "firms with…", "startups that…", "businesses in…" → companies.
   - Ambiguous ("show me everyone in X") → ask once.
2. **Parse the request into search filters.** Each filter is an array in the query object:

   For people (person_search):
   - Titles → current_title
   - Seniority → management_levels
   - Department → department
   - Skills → skills
   - Education → school / degree
   - Location → location
   - Current employer industry → company_industry
   - Current employer size → company_size
   - Reachable by → contact_method ("work email", "direct dial", "mobile", "office phone", "personal email"; comma-separate to require all, pipe-separate for any). Add it only when the user says how they want to reach people.
   - Timing → job_change_signal, company_job_posting_signal, company_news_signal or company_intent. The signal fields take a `::window` suffix, for example "Sales Roles::three_months". company_intent works only on plans with intent data, and only for topics selected in the account's intent settings, spelled exactly as they appear there.
   - Healthcare → health_npi, health_specialization, health_license, health_credentials. These work only on plans with healthcare data.
   - Free-text → keyword

   For companies (company_search):
   - Identity → name, domain
   - Classification → industry, sic_code, naics_code
   - Size → employees, revenue
   - Location → location
   - Tech stack → techstack
   - Competitors (domains) → competitors
   - Other signals → keyword, company_tag
   - Purchase intent → intent. First call company_search with intent as the only filter, page_size 1. Next to other filters, a topic the account can't use is dropped without a warning, and the list comes back unfiltered. If the test fails, leave intent out and follow the paid-filter steps in step 3.

   Use exclude for any "but not X" patterns.

   Faceted fields (industry, company_industry, management_levels, department) match exact stored values only. For each one you use, call list_filter_values with the field and one or two key words from the request, then pass the returned `value` exactly. A guessed value silently returns fewer results or none. No credits consumed. Pass `location` as free text (a city, state, country, or zip code) without a lookup.
3. **Run the search.** Call person_search OR company_search with parsed filters. Defaults:
   - page_size: 25 (configurable up to 100).
   - order_by: relevance.

   No credits consumed.

   **If a search with a paid filter fails,** the account most likely can't use that filter. Don't drop it and carry on. Tell the user which filter it was, then ask before searching without it:
   - Purchase intent: the plan may not include intent data, or the topic isn't selected on the account. Access is on the Ultimate and Custom plans. Offer a hiring, news or job-change signal instead.
   - Healthcare: healthcare search is a paid feature. Offer current_title and skills instead.

   Then say above the list which request was not checked.
4. **Show the list first, then offer to enrich it if it is a person list.** Present the results as a table using the templates below. Do NOT auto-run lookups on everyone - that spends credits. Ask the user which people (or how many) they want verified contact info for, tell them the cost (1 lookup credit per person, plus 1 person_export credit each if their plan has them), and confirm the credit type if multiple are active. Then look up just those. Use person_lookup for one person. For several, call bulk_person_lookup once with each selected profile ID (up to 100 per call). It returns `status: pending` with an `rr_request_id`. Poll check_person_status with that `rr_request_id` every 3–5 seconds (respect `retry_after_seconds`) for up to 60 seconds, then show the resolved contacts and list any still pending so the user can check back.

## Output - Person List

### Filters applied

Show exactly what was searched on so the user can verify:

| Filter | Value |
| --- | --- |
| current_title | Product Manager |
| company_size | 51-200 |
| location | Boston |

### Results (people)

Showing [N] of [total] matches (`pagination.total`).

| # | Name | Title | Company | Location | Work email on file | Phone on file |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | Yes / No | Yes / No |
| 2 | | | | | Yes / No | Yes / No |

Person Search returns preview fields only (name, current_title, current_employer, location, and the RocketReach profile ID), plus a teaser that shows whether a work email (`professional_emails`) or phone (`phones`) is on file. On file is not verified: the address, number and grade come back only from person_lookup. LinkedIn URL is not part of the search preview — it comes back from person_lookup at enrichment.

## Output - Company List

### Filters applied

Show exactly what was searched on so the user can verify:

| Filter | Value |
| --- | --- |
| employees | 51-200 |
| location | California |

### Results (Company)

| # | Name | Domain | Industry | Size |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |

Company Search returns preview fields only (name, domain, industry_str, employee_count, and the RocketReach company ID).

## Next step

- Person list: Enrich the top N → enrich-person on selected people (confirm count + credit type).
- Company list: Find people there → prospect or build-list (people) on selected domains.

## Notes

- Keep the search step and the lookup step clearly separate so the user controls credit spend.
- **No credits consumed.** This is the safe entry point for exploration. The list is a preview; enrichment happens elsewhere.
- **Result truncation.** When Total matching is high (>1000), the top 25 are not a random sample — they're sorted by relevance. Refinement suggestions help users narrow toward the subset they actually want.
- **Filter values must resolve.** Industry names, tech-stack names, etc. follow RocketReach's taxonomy. Use list_filter_values for the faceted fields listed in step 2 (it doesn't cover techstack). If a user requests a faceted filter that doesn't resolve (e.g., a niche industry name), surface that and suggest the closest matching values it returns.
