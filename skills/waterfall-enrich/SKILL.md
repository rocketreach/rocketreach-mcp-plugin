---
name: waterfall-enrich
description: Fills missing work emails, personal emails, mobile and direct-dial numbers with RocketReach after another contact data provider has been run, such as ZoomInfo, Apollo.io, Clay, Lusha, Cognism, Seamless.AI, ContactOut, People Data Labs, Pipl, Wiza, LeadIQ, UpLead, SalesIntel, Clearbit (HubSpot Breeze Intelligence), 6sense, Amplemarket or any other contact data tool. Works on results already in the conversation, an uploaded CSV or spreadsheet, or a new list. Use when the user asks to fill gaps, find the contacts another provider couldn't, enrich the rest, or set up RocketReach as a fallback, backup or waterfall provider. Not for a first lookup with no other provider involved; use enrich-person or build-list for that.
---

# Waterfall Enrich

The user's current provider goes first. RocketReach looks up only the people it left without a work email, personal email or phone.

## Examples

- `/rocketreach:waterfall-enrich ZoomInfo couldn't find emails for these 12. Try RocketReach.`
- `/rocketreach:waterfall-enrich Enrich leads.csv with Apollo, then RocketReach for anyone it misses.`
- `/rocketreach:waterfall-enrich Fill the missing mobile numbers in this export.`

## 1. Set up

Run these checks before asking the user anything:

- **Check RocketReach.** It must be connected; if it isn't, tell the user and stop.
- **Call `account`** and note which lookup credit types are issued (`allocated` > 0) and how many remain.
- **Pick the mode:**
  - **Results already in the conversation or a shared file:** use them as-is. Don't call the other provider again.
  - **New list:** the other provider hasn't run yet. It runs only after the user confirms the plan (step 4). If several providers are connected, ask which one goes first.
- **Check each person.**
  - Each needs a LinkedIn URL, a name plus company, or an email the user supplied (not one the other provider found; see step 4). Skip anyone who doesn't, and list them in the plan so the user can add the missing details.
  - Drop duplicate people.
- **Check the size.** For more than about 500 people, suggest the RocketReach API or a bulk upload instead, because MCP lookups are rate-limited.

## 2. Find the gaps

For a new list, do this after the other provider runs in step 4. A field is a gap when:
- the other provider returned nothing for it, or didn't match the person;
- the value it returned is low confidence. For example, an Apollo email whose `email_status` isn't `verified`. For other providers' confidence labels, ask the user which count;
- the user wants mobiles only and the person has only a direct dial or office number.

Some providers never return personal emails (ZoomInfo is one). Keep any low-confidence value in its own column.

## 3. Confirm one plan

Show one plan and wait for "go". For example:

> 31 of 48 people are missing a work email or mobile. RocketReach will look them up using Premium credits (1,240 left). A lookup is charged only when it finds an A/A- email or phone. Go?

For a new list, the plan covers both steps, because the gaps aren't known yet:

> ZoomInfo will enrich 48 people using your ZoomInfo credits. Then RocketReach will look up anyone still missing a work email or mobile: up to 48 lookups, using Premium credits (1,240 left), charged only when it finds an A/A- email or phone. Go?

**What RocketReach fills:** work emails, personal emails, phones, or any mix.
- Default to what the user asked for.
- Fill personal emails only on request.
- Offer "mobile only" when the user mentions mobiles.

**Credit type:** use the cheapest type the user has, and offer only options their credits support.

| Fills | Credit type (fallback) | Charged when it finds |
|---|---|---|
| Emails | `standard_lookup` (`premium_lookup`) | An A/A- email (premium: email or phone) |
| Phones | `phone_lookup` (`premium_lookup`) | An A/A- phone (premium: email or phone) |
| Both | `premium_lookup` (`phone_lookup`) | An A/A- email or phone (phone: phone only) |

Pick the type per person, as step 4 does. When a run uses more than one type, the plan lists each with its lookup count and balance, for example "Standard: 14 lookups (800 left). Phone: 9 (150 left). Premium: 8 (1,240 left)." For a new list, where the counts aren't known yet, name each type the run might use, with its balance.

**Also say in the plan, when they apply:**
- With only `standard_lookup` credits, RocketReach can't fill phones.
- A charged lookup also uses 1 `person_export` credit, if the user's plan issues them.
- A type's balance is lower than the lookups planned for it (for a new list, the number of people on it).
- The names came from the other provider's search rather than the user's own list. Add: "your agreement with [Provider] may limit using its data elsewhere."
- Apollo's or Lusha's own partner waterfall is on. Check with Apollo's `apollo_users_api_profile` (`include_waterfall_capability`) or Lusha's `waterfall_status_get`. If those tools aren't available, skip this check. If it's on, the user chooses: keep it, or skip it for this run and let RocketReach fill the gaps.
  - **Apollo:** run its standard lookup, without saving the choice.
  - **Lusha:** set `waterfallEnabled: false`.

## 4. Run the lookups

- **For a new list, run the other provider first.**
  - Use its own enrich tool, reading its tool description for batch size and cost.
  - Then find the gaps as in step 2.
- Send RocketReach **only identifiers from the user's list:** a LinkedIn URL, name + company, or an email the user supplied. Never send the other provider's emails, phones or IDs.
- Use `bulk_person_lookup`, up to 100 per call, or `person_lookup` for one person, with:
  - `lookup_type`: set on each query from the table, based on what that person is missing. For example, use `standard_lookup` for someone missing only an email, even when others need phones;
  - `profile_list_name`: `"Waterfall fill [YYYY-MM-DD]"`;
  - `metadata`: `{"source": "waterfall-enrich", "primary": "<provider>"}`.
- Poll `check_person_status`, which is free. After about 90 seconds, report what's finished. Include the `rr_request_id` in the report, so the user can ask to "check the pending RocketReach results" later.
- **If anything fails partway,** stop. Examples: RocketReach returns `insufficient_credits`, a rate limit is hit, or the other provider errors. Report what finished, and keep the merged results so far.

## 5. Merge and report

**Fill only the requested gaps.** Keep the other provider's good values.
- Work email: `recommended_professional_email`.
- Personal email: `recommended_personal_email`.
- Phone: the recommended entry in `phones[]`, or the best mobile for "mobile only".

**Label each value:**
- Show where each value came from, plus RocketReach's email grade and phone type.
- Keep the other provider's do-not-call flags, such as ZoomInfo's `directPhoneDoNotCall` and `mobilePhoneDoNotCall`.
- Mark `possible job change` when RocketReach's current employer differs from the company on the user's list.

**Report:**
- One line: "[Provider] found X. RocketReach filled Y of Z gaps. N still missing. Credits used: [n]."
- The merged table. In Claude Code, also save it as a CSV.
- Who's still missing.
- That the lookups are saved to the user's RocketReach My Contacts.

**After the first successful run**, offer once a line the user can add to their project instructions, or to CLAUDE.md in Claude Code:

> *When [Provider] leaves contacts without a work email, personal email or phone, use /rocketreach:waterfall-enrich to fill the gaps.*

Add it to a file only if they say yes, and only where they say.

## Rules

- **Data flows one way.** Never write RocketReach results into the other provider's records.
- **Respect every confirmation.** Never skip a confirmation from Claude or from the other provider's tools.
