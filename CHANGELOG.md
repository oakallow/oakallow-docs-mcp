# Changelog

All notable changes to the oakallow docs MCP server are documented here. Versions match the `version` field in `server.json`.

## 1.1.4 (draft, not released)

- **New blueprint: server operations, decided per environment** (`server-operations`). An operations MCP server published on your verified authority, where the environment a call acts in decides it. Each environment is an oakallow tenant, so a service restart runs at once in staging and waits for a person's approval in production. Destructive tools (reboot, rotate credentials) need approval in every environment. An approval is for one server only and runs once.
- **Environments set up from your admin backend.** The sample creates a tenant per environment and a starting set of rules with the org's setup trusted workload, and never overwrites a rule an admin has changed since. The setup checklist checks each environment's rules.
- **The publisher's approval floor.** The blueprints show the Partner page's Published, Approval and Locked boxes: a tool that requires approval stays that way in every org unless the publisher unlocks it.
- **Cards that keep their state.** In all three blueprints, card buttons run their tool directly, and a card keeps its latest state when the conversation is reopened (a server-side card store with two app-only tools). A list card stays a list: each result updates its row.
- **Tool categories.** Every sample tool declares `_meta["io.oakallow/category"]`, so a long tool list is grouped in oakallow.
- **Fake servers, one adapter.** The server operations sample's servers are fake, so anyone can run it and nothing real can break; one adapter file is where your cloud's API goes.

## 1.1.3

- **New blueprint: campaigns MCP, governed through your authority** (`partner-campaigns`). It shows how to bring an MCP server under control through your verified authority. Publish it once, and any team you grant turns it on in its orgs: your own team's orgs, your customers' orgs, or both. Every governed call is decided by the rules and approvers of the org the person is working in, and that org pays for the checks.
- **No seeding.** Tools reach each org from the server's own tools/list. A read-only or non-destructive tool is allowed, and everything else needs approval.
- **What's included:** authority key sign-in, grants from your admin backend, and `choose_org` for people in more than one org. It also has an MCP Apps card that carries the live status, a `check_setup` checklist, and a working sample with tests for every safety rule.
- **Clearer tracks.** The `partner` track in `list_blueprints` and `get_blueprint` now says it covers any org that turns the server on, your own team's included, not only customers.

## 1.1.2

- **The blueprint's sample comes as a curated package.** `get_blueprint` with `section: "sample"` lists the files by group with their sizes, and the new `group` option fetches one group (`file` still fetches one file). The groups say what to do with each: `oakguard` (copy as is), `app` (replace with your tools), `card`, `server`, `admin`, `tests` and `project`.
- **The oakGuard part of the sample stands on its own** in `src/oakguard/`: the client, `governed()` (ask first, run once, report, fail closed), the Ready to test checklist and `seedTools`. Keep it as is and replace `src/app/` with your own tools.
- **An example admin backend** for registering the tools: a separate Worker behind Cloudflare Access, so the setup key never sits on the MCP server, with a record of every run.
- **Clearer setup:** the exact key commands, the org's credit, local testing behind a tunnel, the npm install-scripts step, and token refresh about 5 minutes before expiry, as the API reference says.
- **The agent's reply points to the card** instead of restating a status that goes stale.

## 1.1.1

- **The grant credits blueprint is now a complete server**, built the way a production app's MCP server is: OAuth 2.1 sign-in, oakGuard built in (a key pair trusted workload, no API key), tools annotated so they land correctly in oakallow, a make-good request that holds the REF, an MCP Apps card that carries the live status and checks a waiting approval on its own, and a `check_setup` checklist. It runs on Cloudflare Workers with demo data, and includes `seedTools` for registering its tools from your own admin backend, a skill for the agent, and tests that cover every safety rule.
- **Trusted workloads only, no API keys.** The server signs in with its own Key pair trusted workload (standard access); tools are registered with a separate setup workload (management access) that never sits on the MCP server. oakallow keeps the two apart.
- **Steps to the finish line**: what to set up in oakallow (account and passkey, notification channels, approvers, two trusted workloads, the tools), then the run from Cowork to an approved, single, confirmed grant.
- The curl Try it is gone; the dashboard's Quick Start covers a first call.

## 1.1.0

- **Blueprints.** Two new tools, `list_blueprints` and `get_blueprint`, return working samples for governing an agent with oakallow: a no-code Try it, the oakallow setup, sign-in, the flow (ask first, follow the REF, run once, report), the partner track, rules, card states, tests and the finish line. Pick the `own_team` or `partner` track, and ask for one section or one sample file at a time.
- **First blueprint: grant credits after a coupon investigation**, for both tracks, with a working MCP server over fake data and tests that cover every safety rule.
- **`build_blueprint` prompt.** Try it, run the sample, or build it into your codebase: plan first, keep the safety rules, run the tests.
- **`search_docs` searches the blueprints** too, with the new `blueprint` source.
- **Cleaner page text.** The site's new header, newsletter footer and FAQ page links no longer appear in answers.

## 1.0.1

- **Whole sentences in `get_endpoint` answers.** The Authentication lines, and the tag summaries in `list_topics`, stopped mid-sentence (for example "Standard runtime API key. Used for billable permission checks,"). They now end at the end of the first sentence.
- **Clearer setup guide.** The README now starts with which oakallow server you need, gives step by step setup for Claude, Claude Code, VS Code, Cursor and Windsurf, and a prompt to check it works.

## 1.0.0

- First release. A read-only MCP server at `https://docs.oakallow.io/mcp` for searching the oakallow API documentation, with no sign-in.
- Five tools: `search_docs`, `get_doc`, `get_endpoint`, `get_spec` and `list_topics`.
- Answers come from the published OpenAPI spec, the oakallow.com docs and FAQ, and `llms-full.txt`, refreshed every hour.
