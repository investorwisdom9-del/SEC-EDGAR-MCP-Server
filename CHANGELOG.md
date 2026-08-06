# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-08-06

### Added

- Troubleshooting entry for running behind a non-Anthropic model or proxy
  (LiteLLM, OpenRouter, NVIDIA NIM, local models). The server never talks to a
  model, so the usual causes are a model without function calling, or a proxy
  dropping unsupported parameters and silently stripping tool definitions.

### Fixed

- Fresh installs no longer crash on startup. `requirements.txt` had no upper
  bound on `mcp`, so after the MCP Python SDK 2.0.0 release (2026-07-28)
  `pip install -r requirements.txt` pulled 2.x, which removed
  `mcp.server.fastmcp` and made the server die with
  `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. The requirement
  is now `mcp>=1.2.0,<2`. Existing installs were unaffected (the launcher
  caches its virtualenv per requirements hash).

## [1.0.2] - 2026-06-04

### Fixed

- Oversized responses no longer overflow the response size cap. Previously a
  too-large JSON response could be returned larger than the limit (and dumped a
  giant truncated preview into context); it now returns a small message asking
  to narrow the request.

## [1.0.1] - 2026-06-02

Packaging only. No runtime code changes.

### Added

- `server.json` and an `mcpName` field for listing on the official MCP Registry.

## [1.0.0] - 2026-06-02

Initial release. Every tool was verified end to end by driving the real MCP
server over stdio against the live SEC EDGAR API, and through Claude's own MCP
client.

### Added

- **`search_company`** — find a company by name or ticker and get its CIK.
- **`get_recent_filings`** — a company's recent filings, optionally filtered by
  form type, with direct document links.
- **`get_latest_filing`** — the single most recent filing of a given type
  (10-K, 10-Q, 8-K, ...) with a direct link to the primary document.
- **`get_company_facts`** — a summary of headline financials (revenue, net
  income, assets, liabilities, equity, cash, EPS) from XBRL data.
- **`get_concept`** — the reported history of a single financial concept (XBRL
  tag) over time.
- **`full_text_search`** — search the full text of SEC filings by keyword or
  phrase, optionally filtered by form type.
- **`npx -y edgar-mcp`** launcher (`bin/cli.js`) that finds Python 3.10+, builds
  an isolated venv, installs dependencies on first run, and passes
  `SEC_USER_AGENT` through.
- No API key required; sends the SEC-required descriptive User-Agent, handles
  gzip, and retries on rate limits (10 req/s).

[1.0.0]: https://github.com/danishashko/edgar-mcp/releases/tag/v1.0.0
