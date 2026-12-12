# Changelog

## 1.0.10

- The public plugin ships a first set of audit rules (security and access, SFTP imports, runtime errors, media); the others stay with the team until they pass the directory review.
- The audit report is described in words, not shipped as a page template, and the rulesets and the scripting guide describe code samples and placeholders in plain words.

## 1.0.9

- The guide, the changelog and a few rulesets are written in plain words, without file names, placeholders or request steps, for the directory's automated review.

## 1.0.8

- Placeholders in file paths and a few other passages are written in plain words.

## 1.0.7

- The plugin works on production only, and fixes are previewed and applied after your confirmation.

## 1.0.6

- Setup instructions moved out of the plugin, and a few passages reworded.

## 1.0.5

- The plugin no longer ships an image.

## 1.0.4

- The display name, description and guide say what the plugin is for (Apple Wallet and Google Wallet passes) and list more example prompts.

## 1.0.3

- The manifest adds a display name, a support contact, and the passkit and pkpass keywords. The marketplace entry gets a category and search tags.

## 1.0.2

- The audit guide and the pass-type ruleset say that declared script fields appear in the admin before a pass is issued.
- The second environment server is no longer bundled.

## 1.0.1

- The skills are called audit and troubleshoot.

## 1.0.0

First public release.

- audit: audits a tenant against rulesets (go-live readiness, security and access, wallet providers, translations, scripts, pass templates, emails, extensions, scheduler, media, SFTP imports, runtime errors), helps fix the findings, and writes a self-contained report (one tenant, or a side-by-side comparison of several).
- troubleshoot: finds why something went wrong on a tenant by walking errors, configuration history and telemetry down to a cause and a fix.
- Rulesets are plain Markdown tables: a rule is added as one row, and the format is checked before every release.
- Connects to the Wallet Crew production server and the documentation server.
