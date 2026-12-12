# Changelog

All notable changes to the oakallow docs MCP server are documented here. Versions match the `version` field in `server.json`.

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
