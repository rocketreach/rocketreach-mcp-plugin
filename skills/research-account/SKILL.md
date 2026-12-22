---
name: research-account
description: Research one company before a sales call, meeting or outreach and return an account brief - company profile, recent hiring, news and job-change signals, the buying group with who has a work email or phone on file, and verified contact details for the people the user picks. Use when the user asks to research, prep for, size up or brief an account, company or prospect, asks who to talk to at a company, or asks what's new at a company before reaching out. Takes a domain, company name, LinkedIn URL or ticker. Not for building a list of many companies (use build-list or prospect) or looking up one named person (use enrich-person).
---

# Research Account

Turn one company into a brief a rep can use before a call: who the company is, why now, who to talk to and how to reach them.
Searches come first, and contact lookups wait until the user picks people, so the user controls what credits are spent.

## Input

- Company - required: a domain (preferred), company name, LinkedIn URL or ticker.
- What the user sells or the reason for the call - optional. It decides which departments make up the buying group and which hiring signals matter.
- Roles to focus on - optional, such as "sales leadership" or "IT and security".

If no product or roles are given, ask once: "What do you sell, or which team do you want to reach?" If the user doesn't say, use Sales and the C-Suite.

## Examples

- `/rocketreach:research-account gong.io`
- `/rocketreach:research-account Datadog - we sell security awareness training`
- `/rocketreach:research-account Prep me for a call with Ramp's finance team tomorrow`
- `/rocketreach:research-account linkedin.com/company/notion-hq, focus on marketing and RevOps`

## Workflow

1. **Check the account.** Call `account` once. Note `credit_model`, whether `company_export` is issued (legacy accounts) and the lookup balance.
   - On a Universal Credits account (`credit_model: universal`), each search that returns results is charged. Before step 2, tell the user the brief runs about 6 searches, plus 2 if they name an intent topic, and ask to continue.
   - On a legacy account, searches cost nothing; go straight on.
2. **Resolve the company.** Call `company_search` with the domain (or `name`, or `link` for a LinkedIn URL), `page_size: 5`.
   - One match: use its `id` from here on.
   - Several plausible matches: show the top 3 (name, domain, industry, employees, HQ) and ask which one.
   - No match: ask for the domain.
3. **Build the snapshot.**
   - If `company_export` is issued, or the account is universal, call `company_lookup` with the company `id` (1 company credit, or charged from the universal balance). It returns the description, industry, employees, revenue, founded year, tech stack and social links.
   - Otherwise use the search result (name, domain, industry, employees, revenue, HQ, LinkedIn) and say that the full profile needs company export credits.
4. **Check timing signals.** Call `company_search` with `id` set to the company and one signal filter at a time, `page_size: 1`. A returned company means the signal fired in that window. Check:
   - Hiring in the buying department: `job_posting_signal` with the matching category, for example `Sales Roles::three_months` or `Information Technology Roles::three_months`.
   - Company news: first one call with `news_signal` set to `["Funding::one_year", "Executive Hire::three_months", "Executive Departure::three_months", "Mergers & Acquisitions::six_months", "Increases Headcount::three_months", "Launches Product::three_months"]`. These are OR'd, so if it returns the company, check each value on its own to say which fired. If it returns nothing, skip them all.
   - Purchase intent: `intent` only if the user names a topic. It works only on plans with intent data, and only for topics selected in the account's intent settings, spelled exactly as they appear there.
     - First call `company_search` with `intent` as the only filter, `page_size: 1`. Never skip this: next to other filters, a topic the account can't use is dropped without a warning, so every company looks like a match.
     - If that call fails, don't check intent. Say intent could not be checked because the plan may not include intent data or the topic isn't selected on the account, and that access is on the Ultimate and Custom plans. Leave intent out of the brief and the openers.
     - If that call works, call it again with the company `id` added. The company coming back means it is showing intent on that topic; no result means none found.
   Signal categories need the `::window` suffix. A signal that doesn't fire means RocketReach has no record of it in that window, not that it didn't happen; say "none found".
5. **Find the buying group.** Map the user's focus to `department` and `management_levels` values with `list_filter_values`, then call `person_search` with `company_id`, those filters and `page_size: 25`.
   - Run a second `person_search` with `department: ["C-Suite"]` when the buyer is an executive or the first search returns fewer than 5 people.
   - Run one more with the same filters plus `job_change_signal: ["Company Change::three_months", "Promotion::three_months"]` and mark those people **New in role**.
   - From each result's `teaser`, note whether a work email (`professional_emails` not empty) and a phone (`phones` not empty) are on file. This costs nothing and tells the user who is reachable before any lookup.
6. **Show the brief and ask.** Present the brief using the template below, then ask which people to look up, with a default of the top 3 by seniority and fit. State the cost: one lookup credit per person with contact data found, plus a person_export credit each if the plan has them. Do not look anyone up before the user answers.
7. **Look up the chosen people.** Use `person_lookup` for one person. For several, call `bulk_person_lookup` once with each chosen profile `id` (up to 100 per call), then poll `check_person_status` with the `rr_request_id` every 3-5 seconds (respect `retry_after_seconds`) for up to 60 seconds. Add the results to the brief and list any still pending.

## Output

`[Company] ([domain]) - [industry] · [employees] employees · [HQ]`

### Snapshot

| Field | Value |
| --- | --- |
| What they do | [description, one sentence] |
| Size | [employees] employees · [revenue] revenue |
| Founded | [year] |
| Tech stack | [up to 8 relevant tools] |
| LinkedIn | [url] |

Omit empty rows. When only search data was available, say which fields need `company_lookup`.

### Why now

- [Signal] in the last [window], for example "Hiring for sales roles in the last 3 months".
- New in role: [name], [title] ([company change or promotion], last 3 months).
- If nothing fired: "No hiring, news or job-change signals found in the windows checked."

### Who to talk to

| # | Name | Title | Level | New in role | Work email on file | Phone on file |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | Yes / No | Yes / No |

Order by seniority, then by fit with the user's focus. Show up to 10, and say how many more matched.

### Contact details (after lookup)

| Name | Best work email (grade) | Best phone (type) | LinkedIn |
| --- | --- | --- | --- |
| | | | |

Best work email = `recommended_professional_email`; best phone = the `phones[]` entry flagged recommended.

### Openers

Two or three short angles that each cite one fact from this brief, for example "You're hiring 3 months into a sales expansion - how are new reps ramping?". Use only facts the tools returned; never invent news, metrics or quotes.

Summary: [N] searches run, [N] lookup credits and [N] company credits used.

## Next actions

- `/rocketreach:enrich-person` - full profile and work history for one person in the brief.
- `/rocketreach:verify-email` - check an address before sending.
- `/rocketreach:prospect` - find more companies like this one and their decision-makers.

## Notes

- **Searches before lookups.** Steps 1-6 only search. Lookups in steps 3 and 7 are marked destructiveHint, so the AI client asks before running them.
- **Name matching.** `person_search` with `company_id` is exact; `current_employer` by name can pick up similarly named companies.
- **Large companies.** For companies over 10,000 employees, ask for a region, business unit or product line before step 5 so the buying group stays useful.
- **Missing data.** Show what came back and say what is missing. Don't fill gaps from general knowledge, and don't present an empty signal check as evidence that nothing is happening.
