# oakallow docs MCP server

**Give your code assistant the oakallow docs.**

[![CI](https://github.com/oakallow/oakallow-docs-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/oakallow/oakallow-docs-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

oakallow adds permission checks, human approvals and signed audit trails to the tools your AI agents call. This MCP server puts the oakallow API reference, FAQ and OpenAPI spec inside your editor, so the assistant writing your integration looks up the real endpoint, the real request body and the real error codes instead of guessing.

```
https://docs.oakallow.io/mcp
```

- **Free and open.** No account, no API key, no sign-in.
- **Read-only.** It reads oakallow's public docs and nothing else.
- **Always current.** It reads the published docs and refreshes every hour.

## Quick start

### Claude Code

```bash
claude mcp add --transport http oakallow-docs https://docs.oakallow.io/mcp
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "oakallow-docs": { "type": "http", "url": "https://docs.oakallow.io/mcp" }
  }
}
```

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

### Claude, ChatGPT and other chat apps

Add a custom connector with the URL `https://docs.oakallow.io/mcp` and no authentication.

More configs are in [examples/](examples).

## Try it

Once it is connected, ask your assistant things like:

- "Add an oakallow permission check before this tool runs. Look up the endpoint first."
- "What does oakallow return when an approval request is already pending?"
- "Write a client for the oakallow OakGuard endpoints from the OpenAPI spec."
- "How do I call oakallow from GitHub Actions without an API key?"
- "Which oakallow API key tier do I need to create tenants?"

## Tools

| Tool | What it does |
|------|--------------|
| `search_docs` | Finds the sections that answer a question, across the API reference, FAQ, guides, every REST endpoint and `llms-full.txt`. Each result has a link, a short excerpt and an id. Narrow it with `source`: `reference`, `faq`, `guide`, `openapi` or `llms`. |
| `get_doc` | Returns the full text of one section, by the id `search_docs` gave it (for example `docs#permission-check`). |
| `get_endpoint` | Describes one REST operation: what it does, how it authenticates, its parameters, request body, responses and the errors it can refuse with. Accepts `/v1/orgs/:org/tenants`, `/v1/orgs/{org_id}/tenants` or a full URL, and suggests the closest match for a mistyped path. |
| `get_spec` | Returns the OpenAPI 3.1 document as JSON. Filter by `tag` (for example `OakGuard`) or `path_prefix` (for example `/partner/v1`) to get a smaller, valid document with only the operations and schemas you need. |
| `list_topics` | Lists everything the docs cover: reference sections, FAQ entries, guides and API tags with their endpoint counts. |

Every tool is read-only and marked `readOnlyHint: true`.

### What an answer looks like

`get_endpoint` with `method: "POST"` and `path: "/v1/approvals/request"` returns, in part:

```
## POST /v1/approvals/request
Create a pending approval request.
operationId: requestApproval
tags: Approvals

### Authentication
One of:
- ApiKeyCustomer (X-API-Key header): Standard runtime API key. ...
- WorkloadToken (Authorization: Bearer): Keyless access. ...

### Request body (required)
...

### Refusals and errors
- 409: A request for the same tool, resource, method and tenant from this
  API key is already pending (code: already_pending, with its approval_id), ...
- 429: Too many requests: 30 new approval requests per minute per key ...
```

## Where the answers come from

Nothing in this server is written by hand. It reads what oakallow publishes:

| Source | URL |
|--------|-----|
| OpenAPI spec | https://api.oakallow.io/openapi.json |
| API reference, MCP and OAuth docs, FAQ, guides | https://www.oakallow.com/search-index.json |
| Plain text reference | https://www.oakallow.com/llms-full.txt and https://www.oakallow.com/llms.txt |

The docs are refreshed every hour. If the live docs cannot be reached, the server answers from a recent copy and says so.

The server is hosted by oakallow. This repository holds its public listing: the MCP Registry entry, a copy of its tools, client examples and this README.

## Docs server or oakallow connector?

oakallow has two MCP servers, and you can add both.

| | oakallow docs | oakallow connector |
|---|---|---|
| Endpoint | `https://docs.oakallow.io/mcp` | `https://api.oakallow.io/mcp` |
| For | Writing code that calls oakallow | Agents asking oakallow for permission and approval at run time |
| Sign-in | None | OAuth 2.1 |
| Reads | Public documentation | Your orgs, tools, approvals and receipts |
| Repository | this one | [oakallow/oakallow-mcp](https://github.com/oakallow/oakallow-mcp) |

## Privacy

The server keeps nothing about who calls it: no accounts, no cookies, no query log. It sends nothing anywhere except requests for oakallow's public docs. The hosted endpoint runs on Cloudflare Workers, which keeps standard request logs.

## Security

Report a vulnerability to **security@oakallow.io**. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
