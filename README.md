# oakallow docs MCP server

**Give your code assistant the oakallow docs.**

[![CI](https://github.com/oakallow/oakallow-docs-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/oakallow/oakallow-docs-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

oakallow adds permission checks, human approvals and signed audit trails to the tools your AI agents call. This MCP server puts the oakallow API reference, FAQ and OpenAPI spec inside your editor, so the assistant writing your integration looks up the real endpoint, the real request body and the real error codes instead of guessing.

```
https://docs.oakallow.io/mcp
```

- **Free.** No account, no API key, no sign-in.
- **Read-only.** It reads oakallow's public docs and nothing else.
- **Current.** It reads the published docs and refreshes every hour.
- **Blueprints.** Complete, working patterns for your own MCP server with oakGuard built in, which your assistant builds into your stack your own way.

## Which oakallow server do you need?

oakallow has two MCP servers. This one is for **writing code**. You can add both.

| | oakallow docs (this one) | oakallow connector |
|---|---|---|
| Use it to | Look up oakallow's API while you write an integration | Let an agent ask oakallow for permission and approval at run time |
| URL | `https://docs.oakallow.io/mcp` | `https://api.oakallow.io/mcp` |
| Sign-in | None | Your oakallow account (OAuth) |
| Can see | Public documentation only | Your orgs, tools, approvals and receipts |
| Listing | this repository | [oakallow/oakallow-mcp](https://github.com/oakallow/oakallow-mcp) |

## Set it up

Every client uses the same URL, `https://docs.oakallow.io/mcp`, over Streamable HTTP. There is nothing to sign in to.

### Claude (web and desktop)

1. Open **Settings**, then **Connectors**, and click **Add custom connector**.
2. Name it `oakallow docs` and enter the URL `https://docs.oakallow.io/mcp`.
3. Leave the advanced OAuth settings empty and click **Add**.
4. In a chat, open the tools menu and make sure **oakallow docs** is turned on.

On a Team or Enterprise plan, an owner adds the connector for the organization first. Each member then clicks **Connect**. No sign-in page appears, because the server has no accounts.

### Claude Code

For every project:

```bash
claude mcp add --scope user --transport http oakallow-docs https://docs.oakallow.io/mcp
```

Leave out `--scope user` to add it to the current project only.

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "oakallow-docs": { "type": "http", "url": "https://docs.oakallow.io/mcp" }
  }
}
```

Then use Copilot Chat in **Agent** mode, where MCP tools are available.

### Cursor

Add to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "oakallow-docs": { "url": "https://docs.oakallow.io/mcp" }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "oakallow-docs": { "serverUrl": "https://docs.oakallow.io/mcp" }
  }
}
```

### Other clients

Any MCP client that supports remote servers over Streamable HTTP works. Add `https://docs.oakallow.io/mcp` with no authentication. Ready-made config files are in [examples/](examples).

### Check that it works

Ask your assistant:

> Use oakallow docs to list the topics it covers.

It should call `list_topics` and answer with the oakallow reference sections, FAQ entries and API tags. If it answers from memory instead, check the server is turned on in your client and ask again.

## What to ask

Once it is connected, ask in plain words. Naming "oakallow docs" helps the assistant pick the right tool.

- "Add an oakallow permission check before this tool runs. Look up the endpoint in oakallow docs first."
- "What does oakallow return when an approval request is already pending?"
- "Write a client for the oakallow oakGuard endpoints from the OpenAPI spec."
- "How do I call oakallow from GitHub Actions without an API key?"
- "Which oakallow API key tier do I need to create tenants?"
- "Use the oakallow grant credits blueprint to add approvals to this server. Show me a plan first."

## Tools

| Tool | What it does |
|------|--------------|
| `search_docs` | Finds the sections that answer a question, across the API reference, FAQ, guides, every REST endpoint and `llms-full.txt`. Each result has a link, a short excerpt and an id. Narrow it with `source`: `reference`, `faq`, `guide`, `openapi`, `llms` or `blueprint`. |
| `get_doc` | Returns the full text of one section, by the id `search_docs` gave it (for example `docs#permission-check`). |
| `get_endpoint` | Describes one REST operation: what it does, how it authenticates, its parameters, request body, responses and the errors it can refuse with. Accepts `/v1/orgs/:org/tenants`, `/v1/orgs/{org_id}/tenants` or a full URL, and suggests the closest match for a mistyped path. |
| `get_spec` | Returns the OpenAPI 3.1 document as JSON. Filter by `tag` (for example `oakGuard`) or `path_prefix` (for example `/partner/v1`) to get a smaller, valid document with only the operations and schemas you need. |
| `list_blueprints` | Lists the oakallow blueprints: what each does and its working sample. |
| `get_blueprint` | Returns one blueprint: what to set up in oakallow, the steps, the server (OAuth 2.1, oakGuard built in), the tools and their annotations, the flow, the MCP Apps card, the setup checklist, the working sample, tests and the finish line. Pick a `track`: `own_team` (your own org) or `partner` (your customers' orgs). Ask for one `section` at a time. The sample comes as a manifest of groups (`oakguard` to copy as is, `app` to replace with your tools, and more); fetch one `group` or one `file` at a time. |
| `list_topics` | Lists everything the docs cover: reference sections, FAQ entries, guides, blueprints and API tags with their endpoint counts. |

Every tool is read-only and marked `readOnlyHint: true`.

## Blueprints

A blueprint is a complete, working pattern you can build in your own stack. Four are your own MCP server with oakGuard built in, the way a production app's server is built, and one is a deploy pipeline with no MCP server. The four have: OAuth 2.1 sign-in, tools annotated so they land correctly in oakallow, a server that asks oakallow before every governed tool, an MCP Apps card that carries the live status, and a setup checklist. There are five: `github-deploys` is a GitHub Actions pipeline where production waits for a person to approve the exact commit, with no secret stored in GitHub; `grant-credits` grants credits after a coupon investigation, only after a person approves; `partner-campaigns` is an MCP server published on your verified authority, where each org that turns it on decides; `server-operations` decides each call by the environment it acts in (each environment is a tenant), so a restart runs at once in staging and waits for approval in production, and destructive tools ask in every environment; and `approvals-in-your-product` builds oakallow into an existing platform: your MCP server is published on your authority and turned on in your own org, each customer account is a tenant, and its admins approve inside your product's own inbox, so your customers never see oakallow.

Two ways to use one:

1. **Run the sample** as it is against a test org: a remote MCP server on Cloudflare Workers with demo data.
2. **Build it in**: your assistant builds the same thing into your own stack and backend, your way, reusing what fits.

Each gets you to the finish line: your oakallow setup (account and passkey, notification channels, approvers, a trusted workload for the server, the tools), your server asking oakallow first and running an approved request once with exactly the approved arguments, and proof it works (the tests pass, and each REF shows as ran once and confirmed in oakGuard, Executions). Every endpoint a blueprint names is checked against the published API spec, and the assistant checks each one with `get_endpoint` before writing the call.

Blueprints are examples. Review them, test them in a test org, and adapt them to your environment before production use.

### Prompt: `build_blueprint`

In clients that support MCP prompts (in Claude Code, type `/` and pick it), `build_blueprint` takes a blueprint `slug` and an optional `track`. It asks whether you want to run the sample or build it in, shows you a plan before writing anything, keeps the safety rules (fail closed, no keys in code, no auto-approval), and finishes by running the tests.

### What an answer looks like

`get_endpoint` with `method: "POST"` and `path: "/v1/approvals/request"` returns, in part:

```
## POST /v1/approvals/request
Create a pending approval request.
operationId: requestApproval
tags: Approvals

### Authentication
One of:
- ApiKeyCustomer (X-API-Key header): Standard runtime API key.
- WorkloadToken (Authorization: Bearer): Keyless access.
- OAuth2 (oauth2): OAuth 2.1 access tokens issued by oakallow's self-hosted authorization server.

### Request body (required)
...

### Refusals and errors
- 409: A request for the same tool, resource, method and tenant from this
  API key is already pending (code: already_pending, with its approval_id), ...
- 429: Too many requests: 30 new approval requests per minute per key ...
```

## Where the answers come from

It reads what oakallow publishes. The one exception is the blueprints, which oakallow writes and ships with the server; every endpoint and field they name is checked against the published API spec on every change.

| Source | URL |
|--------|-----|
| OpenAPI spec | https://api.oakallow.io/openapi.json |
| API reference, MCP and OAuth docs, FAQ, guides | https://www.oakallow.com/search-index.json |
| Plain text reference | https://www.oakallow.com/llms-full.txt and https://www.oakallow.com/llms.txt |

The docs are refreshed every hour. If the live docs cannot be reached, the server answers from a recent copy and says so.

The server is hosted by oakallow. This repository holds its public listing: the MCP Registry entry, a copy of its tools, client examples and this README.

## Privacy

The server keeps nothing about who calls it: no accounts, no cookies, no query log. It never stores your questions, search terms, arguments or IP address. It sends nothing anywhere except requests for oakallow's public docs.

To see whether the server is used, it counts connections and tool calls. Each count holds only the tool name, the app name your client reports (for example `claude-code`) and the product name from its User-Agent. The hosted endpoint runs on Cloudflare Workers, which keeps standard request logs.

## Security

Report a vulnerability to **security@oakallow.io**. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
