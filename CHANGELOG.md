# Changelog

All notable changes to the oakallow docs MCP server are documented here. Versions match the `version` field in `server.json`.

## 1.0.0

- First release. A read-only MCP server at `https://docs.oakallow.io/mcp` for searching the oakallow API documentation, with no sign-in.
- Five tools: `search_docs`, `get_doc`, `get_endpoint`, `get_spec` and `list_topics`.
- Answers come from the published OpenAPI spec, the oakallow.com docs and FAQ, and `llms-full.txt`, refreshed every hour.
