---
name: find-signals
description: Find which accounts are showing buying signals now and who to contact at each one. Takes a description of the ideal customer and the signals that matter (funding or other company news, hiring by department, a new or promoted leader, purchase intent) and returns a ranked list of accounts with the signals that fired on each, the buyer, and whether a work email or phone is on file. Use when the user asks which accounts to work this week, who is showing buying signals, which companies just raised funding or are hiring, or wants to prioritize a territory by timing. Not for researching one company (use research-account if installed, or enrich-company) or building a list from fit alone (use prospect or build-list).
---

# Find Signals

Turn "who we sell to" and "what makes them likely to buy now" into a short, ranked list of accounts, each with the signals that fired and the person to contact.
Everything up to the ranked list comes from searches; contact lookups wait until the user picks people.

## Input

- Ideal customer - required: industry, employee range and location, plus revenue, funding or tech stack if they matter. A list of company domains works too.
- Buyer - required: the title, or the department and level, of the person to contact.
- Signals - optional: up to three. If none are given, suggest a set from what the user sells and ask once.
- Time window - optional: one week, one month, three months (default), six months or one year. Job changes go back three months at most.

Signals that often fit:

| The user sells to | Lead signal | Then check |
| --- | --- | --- |
| Marketing | Funding news | Hiring for marketing roles, new marketing leader |
| Sales | Hiring for sales roles | New sales leader, product launch |
| IT and security | New IT or security leader | Hiring for IT roles, merger or acquisition |
| HR | Hiring for HR or recruiting roles | Funding news, new HR leader |

## Examples

- `/rocketreach:find-signals US software companies, 200-1,000 employees, funding news and hiring marketers in the last 3 months, contact the marketing leader`
- `/rocketreach:find-signals Which hospitals in Texas have a new IT leader? We sell backup software`
- `/rocketreach:find-signals Rank these 40 domains by who is hiring for sales roles or launched a product this month`

## Workflow

1. **Check the account.** Call `account` once and note `credit_model` and the lookup balance.
   - On a Universal Credits account (`credit_model: universal`), every search that returns results is charged. Before any search, work out the number of searches from step 2 to step 6 (usually 2 to start, 1 per extra signal, 1 to test an intent topic, 1 to 2 for a new leader and 1 to 2 for buyers), tell the user that number and their balance, offer to drop a signal to lower it, and wait for a yes.
   - On a legacy account, searches are normally included in the plan; go straight on.
2. **Turn the description into filters.** Use `company_search` fields: `industry`, `employees`, `location`, and `revenue`, `total_funding` or `techstack` when asked. Call `list_filter_values` for `industry` and for each signal field, and pass the returned `value` exactly. Signal values need a window, for example `Funding::three_months` or `Marketing Roles::three_months`.
   For a list of domains, resolve them to company IDs with `company_search` on `domain`, drop any returned company whose domain does not match, and use `id` in place of the filters.
   If purchase intent is one of the signals, test the topic now: call `company_search` with `intent` as the only filter, `page_size: 1`. Intent works only on plans with intent data, and only for topics selected in the account's intent settings, spelled exactly as they appear there. Never skip this: next to other filters, a topic the account can't use is dropped without a warning, so every account looks like a match.
   If the test fails, leave intent out. Say the plan may not include intent data or the topic isn't selected on the account, that access is on the Ultimate and Custom plans, and offer another signal.
3. **Count the accounts that fit.** Run `company_search` with the fit filters only, `page_size: 1`, and note the total. This is the number every signal is compared with.
4. **Run the lead signal.** Add the lead signal, `page_size: 100`, and keep the company IDs. Pick the signal the user cares about most as the lead, or the one likely to be rarest.
   - More than 100 accounts: shorten the window or tighten the fit filters rather than paging through hundreds.
   - None: widen the window once, tell the user, then try the next signal as the lead.
   - Same total as step 3: the filter may have had no effect. Do not report the signal as fired; say it could not be checked and leave it out.
5. **Check every other signal against that list, one signal at a time.** Call `company_search` with `id` set to the IDs from step 4 plus one signal, `page_size: 100`. The companies returned are the ones where it fired.
   - Never put two signals you want to tell apart in one filter. Values inside one filter are OR'd, so the result does not say which one fired. Values in two different filters are AND'd.
   - A new leader is a people signal: call `person_search` with `company_id` set to the list, the buyer's `department` and `management_levels`, and `job_change_signal: ["Company Change::three_months"]`, then again with `["Promotion::three_months"]` if promotions count. Use the returned employer IDs. Keep a person only if their title fits the buyer.
   - To break ties, rerun the lead signal against the list with a shorter window, such as `Funding::one_month`.
6. **Find the buyer at each account.** Take the top 10 to 25 accounts and call `person_search` with those `company_id` values, the buyer's titles or department and levels, and `page_size: 100`. From each `teaser`, note whether a work email (`professional_emails` not empty) and a phone (`phones` not empty) are on file.
   - Prefer the new leader when that signal fired; otherwise the most senior title that fits.
   - No match at an account: go one level down once, then write "no buyer found". Never drop the account silently.
7. **Rank and show the list.** Most signals first, then the newest window on the lead signal, then a buyer with a work email on file. If the user gives another rule, use it. State the rule above the table. Then ask which rows to look up, with the cost: one lookup credit per person with contact data found, plus a person_export credit each if the plan has them, or the universal balance and the data types to reveal on a Universal Credits account. Do not look anyone up before the user answers.
8. **Look up the people the user picked.** Use `person_lookup` for one person. For several, call `bulk_person_lookup` once with each profile `id` (up to 100 per call), then poll `check_person_status` with the `rr_request_id` every 3-5 seconds (respect `retry_after_seconds`) for up to 60 seconds. Show what resolved and list any still pending.

## Output

`[N] accounts fit · [N] showed [lead signal] · [N] showed two or more signals`

Ranked by: [the rule used]

| # | Account | Size · location | Signals that fired (window) | Contact | Work email on file | Phone on file |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | Funding news (1 month) · Hiring: marketing (3 months) · New VP of Marketing (3 months) | | Yes / No | Yes / No |

Below the table:

- **Not found:** the signals that fired on no account, and accounts with no buyer found.
- **Why now, top three:** one line each that turns the signal into a reason to reach out, worded as a question to check rather than a fact, for example "You're hiring marketers after funding news - is pipeline the first target?"

After a lookup, add the best work email with its grade and the best phone with its type for each person picked.

Summary: [N] searches run, [N] lookups, [N] credits used.

## Next actions

- `/rocketreach:enrich-company` - a full profile of one account before a call.
- `/rocketreach:verify-email` - check an address before sending.
- `/rocketreach:prospect` - more people at companies like these, when timing matters less.
- Run the same request next week with a one-week window to see only what is new.

## Notes

- **A signal says that, not what.** A search shows that a signal fired inside the window. It does not return the event, its date, the amount, the job title or a source. Say "funding news in the last 3 months", never "raised a Series B in October". If the user needs the detail, offer to look it up on the company's own site.
- **Funding is a news category.** It can include debt or public-market financing, so check before calling it a round.
- **No signal is not a no.** It means RocketReach has no record in that window. Write "none found".
- **Lead signal trade-off.** Accounts that show only the other signals are not in the list. If the user wants those too, run the next signal as the lead and merge by company ID.
- **Fit still matters.** Industry filters are approximate; tell the user to scan the list before picking people.
