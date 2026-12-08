# Changelog

All notable changes to the oakallow docs MCP server are documented here. Versions match the `version` field in `server.json`.

## 1.0.1

- **Whole sentences in `get_endpoint` answers.** The Authentication lines, and the tag summaries in `list_topics`, stopped mid-sentence (for example "Standard runtime API key. Used for billable permission checks,"). They now end at the end of the first sentence.
- **Clearer setup guide.** The README now starts with which oakallow server you need, gives step by step setup for Claude, Claude Code, VS Code, Cursor and Windsurf, and a prompt to check it works.

## 1.0.0

- First release. A read-only MCP server at `https://docs.oakallow.io/mcp` for searching the oakallow API documentation, with no sign-in.
- Five tools: `search_docs`, `get_doc`, `get_endpoint`, `get_spec` and `list_topics`.
- Answers come from the published OpenAPI spec, the oakallow.com docs and FAQ, and `llms-full.txt`, refreshed every hour.
