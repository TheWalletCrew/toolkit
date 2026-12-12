# Changelog

## 1.0.8

- Placeholders in file paths and a few other passages are written in plain words, for the directory's automated review.

## 1.0.7

- The plugin works on production only: the skills no longer mention an optional second server, and fixes are previewed and applied after your confirmation.

## 1.0.6

- Setup instructions moved to the main README of the repository, and a few passages are reworded to meet the directory's automated review.

## 1.0.5

- The plugin no longer ships an image: the directory review cannot check binary files.

## 1.0.4

- The listing icon sits next to the manifest, where the plugin directory expects it, and the documentation no longer names the file.
- The description, display name and guide now say what the plugin is for (Apple Wallet and Google Wallet passes) and list more example prompts.

## 1.0.3

- The manifest adds a display name, a support contact, and the `passkit` and `pkpass` keywords. The marketplace entry gets a category and search tags.

## 1.0.2

- The plugin homepage is now the main website of The Wallet Crew.
- The audit guide and the pass-type ruleset say that declared script fields appear in the admin before a pass is issued.
- The qa MCP server is no longer bundled.

## 1.0.1

- The MCP servers are now reached on the platform API host.
- The skills are called `/twc:audit` and `/twc:troubleshoot`.

## 1.0.0

First public release.

- `audit`: audits a tenant against rulesets (go-live readiness, security and access, wallet providers, translations, scripts, pass templates, emails, extensions, scheduler, media, SFTP imports, runtime errors), helps fix the findings, and writes a self-contained HTML report (one tenant, or a side-by-side comparison of several).
- `troubleshoot`: finds why something went wrong on a tenant by walking errors, configuration history and telemetry down to a cause and a fix.
- Rulesets are plain Markdown tables: a rule is added as one row, and the format is checked before every release.
- Connects to the Wallet Crew MCP server (production) and the documentation server.
