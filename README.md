# RocketReach MCP Plugin

[RocketReach](https://rocketreach.co) is a contact database for recruiting and sales. With this plugin, Claude and other AI assistants that support the Model Context Protocol (MCP) can find candidates, leads and decision-makers across 700M+ professionals and 60M+ companies, and get verified emails and phone numbers where available. It includes pre-built Agent Skills for building lists, enriching contacts and verifying emails.

Person lookups can return work and personal email addresses, mobile numbers, direct dials and other phone numbers. Emails come with a confidence grade and, when known, a verification status; phone numbers come with a grade. See [where the data comes from and how to opt out](#data-sources-legal-basis-and-opt-out) and the [privacy policy](https://rocketreach.co/privacy).

## What it enables

- **Source candidates** by title, skills, employer, years of experience, education, and location, then look up their available work and personal emails and mobile numbers
- **Build prospect lists** of leads and decision-makers by title, seniority, industry, company size, and buying signals such as funding, hiring, and job changes
- **Enrich leads and contacts**: turn a name and employer, LinkedIn URL, email address, or NPI number into work and personal emails, phone numbers, job history, and social profiles, for one person or up to 100 in one batch
- **Verify email addresses** before you send: each one comes back valid, invalid, catch-all, or unknown
- **Research companies** and find target accounts by industry, size, revenue, funding, location, and tech stack
- **Find US healthcare professionals** by NPI number, medical license, specialization, or credentials
- Check your account and remaining credits
- Look up the exact filter values a search accepts, so a guessed value doesn't quietly narrow or empty a search
- Report results that look wrong, or send feedback, to the RocketReach team

## Example prompts

- "Find senior data engineers in Austin who know Snowflake, then get emails and mobile numbers for the ones I choose"
- "Build a list of VPs of Marketing at US software companies with 500+ employees"
- "Add emails and phone numbers to this spreadsheet of leads"
- "Which US software companies had funding news in the last month?"
- "Check whether this email address is deliverable before I send to it"

## Installation

### Cowork

[Install in Cowork](https://claude.ai/desktop/customize/plugins/new?marketplace=rocketreach/rocketreach-mcp-plugin&plugin=rocketreach), then restart Cowork.

### Claude Code

```
/plugin marketplace add rocketreach/rocketreach-mcp-plugin
/plugin install rocketreach@rocketreach-plugin-marketplace
```

Restart Claude Code so the MCP server starts.

### Cursor

RocketReach is in review for the [Cursor Marketplace](https://cursor.com/marketplace). Once it's listed, open **Cursor Settings → Plugins**, search for **RocketReach**, and click **Install**, then complete the RocketReach sign-in prompt. You can also run `/add-plugin rocketreach` in chat.

Until then, or to try a local copy, clone this repo into Cursor's local plugin folder and reload the window (Command Palette → **Developer: Reload Window**):

```
git clone https://github.com/rocketreach/rocketreach-mcp-plugin ~/.cursor/plugins/local/rocketreach
```

### Gemini CLI

```
gemini extensions install https://github.com/rocketreach/rocketreach-mcp-plugin
```

Then start `gemini`, run `/mcp auth rocketreach`, and finish signing in to RocketReach in your browser. Sign-in redirects to localhost, so run it on a machine with a browser, not over SSH. The extension installs the skills below too.

### Cline

In VS Code, open Cline, click the **MCP Servers** icon, and open the **Remote Servers** tab. Add a server named `rocketreach` with the URL `https://mcp.rocketreach.co/mcp` and the **Streamable HTTP** transport. To edit the JSON instead, open **Configure MCP Servers** on the Configure tab and add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "rocketreach": {
      "type": "streamableHttp",
      "url": "https://mcp.rocketreach.co/mcp"
    }
  }
}
```

Write `streamableHttp` with a capital H. Without `type`, Cline falls back to the older SSE transport and can't connect. When Cline shows **Authentication required**, click **Authenticate** and sign in to RocketReach in your browser. If you'd rather have Cline set it up, point it at [llms-install.md](llms-install.md).

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=rocketreach&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.rocketreach.co%2Fmcp%22%7D)

Click **Add to Kiro** to add the RocketReach server to the Kiro IDE. To add it by hand, put this in `~/.kiro/settings/mcp.json` for every workspace, or in `.kiro/settings/mcp.json` for one workspace:

```json
{
  "mcpServers": {
    "rocketreach": {
      "url": "https://mcp.rocketreach.co/mcp"
    }
  }
}
```

If the RocketReach sign-in page doesn't open by itself, open the Command Palette, run **Focus on MCP Servers view**, and click **Authenticate** next to RocketReach.

### Other MCP clients

Any MCP client can connect to `https://mcp.rocketreach.co/mcp` if it supports Streamable HTTP and OAuth sign-in with dynamic client registration.

## Authentication

The RocketReach MCP server (`https://mcp.rocketreach.co/mcp`) uses OAuth, so no API keys are stored in this repo. In Claude Code, run `/mcp` after installing, select **RocketReach**, and complete sign-in in your browser.

Lookups that enrich a person or company consume RocketReach credits, as does verifying an email address. Claude and ChatGPT ask you to confirm before running them. Gemini CLI asks too, unless you started it with `--yolo` or chose an always-allow option for the tool or server. Cline asks before each MCP tool call unless you auto-approve that tool or turn on the **Use MCP servers** auto-approve setting, which approves every MCP tool. Cursor can run them without asking, depending on your auto-run settings.

## Data sources, legal basis and opt-out

RocketReach obtains professional contact data from publicly available web pages, predictive internal technology, and vetted third-party providers. We process this data on the basis of RocketReach's commercial interests in providing the database and our customers' legitimate business interest in using such data for lawful purposes, such as sales, marketing and recruitment. We send privacy notices to individuals where required.

Anyone listed in RocketReach can remove their profile at [rocketreach.co/remove-profile](https://rocketreach.co/remove-profile) or by emailing [privacy@rocketreach.co](mailto:privacy@rocketreach.co). Removals apply across all RocketReach products, including this plugin.

## Tools

| Tool | What it does | Credits |
| --- | --- | --- |
| `person_search` | Search people by title, employer, seniority, department, skills, education, location, healthcare fields, and buyer signals. Returns profile previews with contact details masked: email domains, and phone numbers without their last four digits. | None |
| `company_search` | Search companies by name, domain, industry, size, revenue, funding, location, tech stack, and buyer signals. | None |
| `list_filter_values` | List the exact values a faceted search field accepts (industry, department, management level, country, state, location, and the signal fields). A guessed value can quietly return fewer results or none. | None |
| `person_lookup` | Get a person's emails (work and personal) and phone numbers (including mobile), each with a confidence grade, and their profile by profile ID, email, LinkedIn URL, NPI number, or name plus employer. Adds them to My Contacts. | 1 lookup credit, plus 1 `person_export` credit if your plan has them |
| `bulk_person_lookup` | Look up as many as 100 people in one call, using the same identifiers as `person_lookup`. Adds them to My Contacts. | Each person is charged like a `person_lookup` |
| `check_person_status` | Check on person lookups that came back pending, including every profile in a bulk batch. | None |
| `company_lookup` | Get full company details, including description, industry, size, revenue, tech stack, and social links. Adds the company to My Companies. | 1 `company_export` credit |
| `profile_company_lookup` | Look up a person and their current company in one call. | 1 lookup credit and 1 `company_export` credit, plus 1 `person_export` credit if your plan has them |
| `email_verify` | Check whether an email address is deliverable: valid, invalid, catchall, or unknown. | 1 `email_verification` credit, refunded when the result is unknown or the address is malformed |
| `account` | Show your plan, credit balances, and API limits. | None |
| `report_issue` | Report a tool result that looks wrong (empty, incorrect, or stale) to the RocketReach team so it can be fixed. | None |
| `send_feedback` | Send your feedback to the RocketReach team. Only used when you ask. | None |
| `ping` | Check that the server is reachable. | None |

## Skills

Skills are pre-built workflows that teach AI assistants how to complete specific tasks using a product's data and tools. Each skill is a `SKILL.md` file with a `name`, a `description`, and a step-by-step workflow the assistant follows. For more, see Claude's [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

These skills build on the RocketReach MCP tools above and are invoked as `/rocketreach:<skill-name>`. In Gemini CLI, Gemini picks a skill when your request matches the skill's description.

| Skill | Description |
| --- | --- |
| [`enrich-person`](skills/enrich-person/SKILL.md) | Look up a person's profile by name, email, phone, LinkedIn URL, NPI number, or name + employer. Returns their profile and verified contact info (emails, phones). |
| [`enrich-company`](skills/enrich-company/SKILL.md) | Look up a company profile by name, domain, LinkedIn URL, or ticker symbol. Returns a complete company profile including domain, employee size, location, revenue, industry, and other firmographic details. |
| [`build-list`](skills/build-list/SKILL.md) | Build a list of people or companies by filtering on title, seniority, department, industry, company size, location, and more. Returns a structured table you can export. |
| [`prospect`](skills/prospect/SKILL.md) | Describe your ideal customer in plain English and get a ranked table of decision-makers with verified contact data. |
| [`verify-email`](skills/verify-email/SKILL.md) | Check whether an email address you already have is deliverable. Confirms format, checks the domain accepts mail, and probes the mailbox on the receiving mail server. Returns valid, invalid, catchall, or unknown. |
| [`waterfall-enrich`](skills/waterfall-enrich/SKILL.md) | Fill the work emails, personal emails and phone numbers another contact data provider (ZoomInfo, Apollo.io, Lusha, Clay and others) left missing. Works on results in the conversation, an uploaded CSV or spreadsheet, or a new list, and shows a plan and credit estimate before any lookup. |

## Project Structure

```txt
├── .claude-plugin/     # Claude plugin + marketplace manifests
├── .codex-plugin/      # Codex and ChatGPT plugin manifest
├── .cursor-plugin/     # Cursor plugin + marketplace manifests
├── .githooks/          # Local secret-scanning pre-commit hook
├── .github/            # CODEOWNERS
├── assets/             # Brand assets (logomark, 400×400 PNG logo for directory listings)
├── scripts/            # install-hooks.sh (git hook setup), build-openai-zip.sh (ChatGPT package)
├── skills/             # Agent Skills, invoked as /rocketreach:<skill-name>
│   ├── enrich-person/SKILL.md
│   ├── enrich-company/SKILL.md
│   ├── build-list/SKILL.md
│   ├── prospect/SKILL.md
│   ├── verify-email/SKILL.md
│   └── waterfall-enrich/SKILL.md
├── .mcp.json           # Direct HTTP server registration (Claude / Codex)
├── mcp.json            # Direct HTTP server registration (Cursor)
├── gemini-extension.json  # Gemini CLI extension manifest and server registration
├── llms-install.md     # Setup steps for AI agents (Cline Marketplace installs)
└── LICENSE
```

## Publishing to Gemini CLI

The [Gemini CLI extensions gallery](https://geminicli.com/extensions/) finds this repo through its `gemini-cli-extension` GitHub topic and crawls it daily. Gemini CLI checks the repo's latest GitHub release for updates. To ship a change:

1. Bump `version` in `gemini-extension.json`.
2. Merge to `main`, then publish a GitHub release tagged `v<version>`. Google's docs ask that the tag match the manifest version.

## Publishing to ChatGPT

ChatGPT picks up tool changes from the MCP server on its own. Skills and listing text (the `interface` block in `.codex-plugin/plugin.json`) reach ChatGPT only through a package upload:

1. Bump `version` in `.codex-plugin/plugin.json`, or set `VERSION` when you build. OpenAI rejects a version that matches the published one.
2. Run `./scripts/build-openai-zip.sh`. It checks the manifest against OpenAI's listing limits and writes `dist/rocketreach-openai-<version>.zip`. The ZIP's manifest takes the name OpenAI gave the existing plugin (`app-6a468a78894081919919e148c11638cf`), since OpenAI rejects any other name. The repo keeps `rocketreach`, which Codex uses as the skill prefix.
3. In platform.openai.com, open Plugins → RocketReach, select **Upload plugin to make changes**, and upload the ZIP.

## License

[MIT](LICENSE)
