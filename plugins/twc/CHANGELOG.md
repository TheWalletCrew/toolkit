# Changelog

## 1.0.1

- The MCP servers are now reached on the API host (`api.thewalletcrew.io`, `api-qa.thewalletcrew.io`).
- README: the skills are called `/twc:audit` and `/twc:troubleshoot`.

## 1.0.0

First public release.

- `audit`: audits a tenant against rulesets (go-live readiness, security and access, wallet providers, translations, scripts, pass templates, emails, extensions, scheduler, media, SFTP imports, runtime errors), helps fix the findings, and writes a self-contained HTML report (one tenant, or a side-by-side comparison of several).
- `troubleshoot`: finds why something went wrong on a tenant by walking errors, configuration history and telemetry down to a cause and a fix.
- Rulesets are plain Markdown tables: a rule is added as one row, and the format is checked before every release.
- Connects to the Wallet Crew MCP servers (production and pre-production) and the documentation server.
