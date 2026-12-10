---
name: scripts
applies: always
group: scripts
files: server/scripts/, server/extensions.yml
calls: twc_config_test, twc_insights_query
---

# Ruleset: Tenant Scripts

> Verifies that production tenant JavaScript scripts compile, use supported runtime contracts, protect sensitive data, terminate predictably, and communicate with external services consistently and securely.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| SCRIPT-1 | Scripts compile | Every `server/scripts/*.js` file must parse as a JavaScript ES module under the platform-supported runtime. | Parse every script without executing it; when no parser is available, a careful static read is acceptable and the remarks say so. Mark `FAILED` on syntax errors or syntax unsupported by the platform runtime. In remarks, report the script path and exact parser error without including script data or secrets. | automated |
| SCRIPT-2 | Runtime references are valid | Scripts must not reference missing functions, undeclared variables, or invalid runtime contracts. | Inspect active code for undeclared assignments, undefined function calls, incorrect variable names, and unsafe access to optional values. Verify every active `context.register` implementation references existing functions with exact case-sensitive method names. Mark `FAILED` for any invalid reference or contract, and `WARNING` when the documented type of a value (for example in a JSDoc comment) differs from how the code uses it. | automated |
| SCRIPT-3 | Dynamic code execution is forbidden | Scripts must not run code that is built at run time or supplied from outside the tenant configuration. | Mark `FAILED` when a script turns text into running code at run time, by any mechanism. Mark `WARNING` for suspicious imports or behavior unrelated to the script's registered purpose. | automated |
| SCRIPT-4 | Sensitive data is protected | Scripts must not expose credentials, tokens, raw customer records, or unnecessary personal data. | Mark `FAILED` on sensitive logging (an email address, phone number or message content written to a log counts), credential-bearing URLs, raw payload persistence, SQL or command injection, secret disclosure in errors, and unsafe externally controlled object keys. Never reproduce sensitive values in remarks. | automated |
| SCRIPT-5 | Secrets are not hard-coded | Passwords, API keys, tokens, signing keys, and OAuth client secrets must not appear in source code, comments, disabled registrations, or examples. | Detect credential-shaped constants and authentication values. Mark `FAILED` for genuine exposed credentials and require them to be removed and rotated. Placeholder credentials in active production files also produce `FAILED`. | automated |
| SCRIPT-6 | Runtime secret storage is used | Credentials and sensitive endpoint configuration must come from the supported secret facility. | Require sensitive values to be retrieved with `getSecret` imported from `neo/secrets`. Verify each retrieved value is used only for its intended authentication or endpoint purpose. Mark `FAILED` for unsupported secret storage or use. Do not report secret values. | automated |
| SCRIPT-7 | Execution is bounded | Loops, recursion, retries, polling, pagination, and concurrency must terminate predictably. | Mark `FAILED` for unbounded loops, recursion, or parallel fan-out. Polling and retries must have a maximum attempt count, delay or backoff, success exit, and explicit terminal failure. Mark `WARNING` for repeated network calls that could be cached or reused within one operation. | automated |
| SCRIPT-8 | Fetch destinations are safe | Every fetch destination must be attributable, encrypted, and appropriate for production. | Resolve fixed domains, secret-backed domains, and platform-managed relative endpoints. Mark `FAILED` for plain HTTP, credentials or tokens in URLs, invalid placeholders, and unexplained dynamic destinations. Mark `WARNING` for IP-based, test, staging, QA, UAT, or preproduction destinations. For every fetch, include the normalized destination domain in remarks. | automated |
| SCRIPT-9 | Fetch behavior is consistent | Fetch method, headers, body, authentication, status handling, parsing, and error behavior must be internally consistent. | Verify the platform fetch contract, including PascalCase request and response members where applicable. Require encoded path/query identifiers, suitable content types, status validation before parsing, sanitized errors, and timeout behavior where supported. Mark `FAILED` for undocumented GET request bodies, ignored unsuccessful responses, or other contract violations. Mark `WARNING` when a fetch sets no timeout. | automated |
| SCRIPT-10 | External responses are validated | Scripts must handle unsuccessful, empty, malformed, and partial responses safely. | Require status checks before parsing, guarded JSON parsing, validation of required fields, and null-safe handling of arrays, dates, and nested values. Mark `FAILED` when these safeguards are missing or error messages include raw responses containing customer data or tokens. | automated |
| SCRIPT-11 | Queries and commands are parameterized | Runtime or external values must not be directly interpolated into SQL, commands, or authentication URLs. | Mark `FAILED` for direct interpolation into SQL or commands. Require destination-supported parameters or strict contextual validation and escaping. Credentials and access tokens must be sent through secure headers or bodies, never query strings. | automated |
| SCRIPT-12 | Script file names follow the convention | Only lower-case `.js` files run: `.JS`, `.ts`, `.mjs` and `.js.bak` are ignored, and a backup left as `.js` still runs. Names follow the scope: `y2.mapping.js` (Cegid Y2 mapper), `y2.advisor.js` (Cegid Y2 advisor repository), `secutix.mapping.js`, `openbravo.js`, and `custom.js` for anything tenant-specific. | List `server/scripts/`. Classify each script by the endpoints it `register(…)`s, not by its name. Mark `FAILED` for a file that cannot run (wrong extension or case) and `WARNING` for a file whose name differs from its scope or that mixes two scopes. Endpoints the convention does not cover are reported as "convention to confirm", never as findings. Renaming means deleting and creating a file: list what references it (`server/extensions.yml`, `scriptId` in pass templates) so both change together. | automated |
| SCRIPT-13 | One endpoint, one script | Two files registering the same endpoint leave one of them running, and which one is not guaranteed. | Collect every `register('…')` name across all scripts. Mark `FAILED` for each endpoint registered by two files, naming both files and the methods each provides. | automated |
| SCRIPT-14 | Scripts export a default function | A script without `export default function` loads and does nothing. | Mark `FAILED` for each script without a default exported function. Logs also show `file {file} doesn't export default function`. | automated |
| SCRIPT-15 | Providers describe themselves and use current endpoint names | A pass data provider or custom mapping without `Describe()`, or one registered under a legacy endpoint name (`runtime.scriptable.customerProvider.*` instead of `runtime.scriptable.passDataProvider.*`), is invisible or obsolete. | Mark `WARNING` for each provider without `Describe()` and for each legacy endpoint name. | automated |
| SCRIPT-16 | No inverted status check | `if (response.ResponseCode == 200) throw …` fails on success and lets errors reach `JSON.parse` ("Unexpected end of source"). | Read every status comparison next to a `throw` or an early return. Mark `FAILED` for each inverted check. | automated |
| SCRIPT-17 | Script variables are declared | A variable assigned without `let` or `const` leaks into shared scope. | Mark `WARNING` for each undeclared assignment. | automated |
| SCRIPT-18 | A non-production tenant does not call production | A qa tenant that calls a production URL (host containing `prod`, the client's live domain) writes into a client's live system; the reverse is also a defect. | Use the environment of the run. Mark `FAILED` for a qa script calling a production destination, and `WARNING` for a production script calling a qa or test destination. Never change the URL without the team's decision. | automated |
| SCRIPT-19 | The platform reports no script error | The configuration test and the logs report errors the source reading cannot see. | Use the `twc_config_test` result supplied with the common data: mark `FAILED` for each "Script validation" error (`Error while executing file {file} - {msg}`). Then query Logs with `twc_insights_query` for the last 7 days with `Message has "{file}"`: mark `WARNING` for obsolete-module warnings (`SeverityLevel == 2`) and `FAILED` for runtime exceptions (`SeverityLevel >= 3`) naming a script. | automated |

## Common patterns

- Tenant scripts are ES modules whose default function receives `context`.
- Runtime behavior is registered through exact, case-sensitive `context.register` contracts.
- Production credentials are retrieved asynchronously with `getSecret` from `neo/secrets`.
- The custom fetch wrapper commonly uses PascalCase request and response members such as `Method`, `Headers`, `Body`, `ThrowOnError`, `StatusCode`, and `ResponseText`.
- External destinations should use HTTPS, platform-managed relative endpoints, or secret-backed configuration.
- URL path and query values derived from runtime data should be encoded.
- Response status should be validated before response content is parsed or consumed.
- Mapper scripts should preserve existing collections and fields unless replacement is explicit and justified.
- Polling may be used only when attempts are bounded, delayed, and followed by a terminal success or failure.
- Existing non-compliant scripts are exceptions and must never be treated as precedent.

## Remarks requirements

- Report every script path reviewed and aggregate byte-identical scripts where possible.
- For every fetch, report tenant, script path, normalized destination domain, purpose, HTTP method, authentication source, status handling, response handling, error handling, and concerns.
- Report only normalized domains. Never include full URLs containing query values, customer identifiers, credentials, or tokens.
- Explicitly identify test, staging, QA, UAT, preproduction, placeholder, IP-based, plain-HTTP, dynamic, secret-backed, and previously unseen destinations.
- State whether each credential is retrieved using `getSecret`. Hard-coded credentials always produce `FAILED`.
- Use `FAILED` for syntax, contract, security, hard-coded secret, injection, or unbounded-execution defects.
- Use `WARNING` for suspicious but potentially intentional behavior requiring human confirmation.
- Use `INFORMATIONAL` when a rule does not apply or no fetches are present.
- Never include secret values, authentication headers, raw customer records, raw API responses, or sensitive payloads.

## Fixing

Read only when the user asks to fix findings; workers ignore this section. Local files go under `twc-config/{environment}/{tenantId}/…` (no MCP tool writes raw configuration files). Writes through MCP: qa first, preview, explicit yes.

### Extension script slots

The Admin Scripts tab of an extension (Cegid Y2, Secutix, Shopify, Bloomreach, Aparte) reads and
writes one file per endpoint, named after it (`extensions.cegid.y2.mapper` → `cegid.y2.mapper.js`).
At runtime the team names make no difference, but that tab shows the slot empty, lists the team
file as a conflict, and saving from it creates a second file for the same endpoint. Edit these
scripts in the configuration editor, not in the extension's tab; never rename a team-convention
file to the slot name. Renaming a file is deleting it and creating another: list what references
it (`server/extensions.yml`, `scriptId` in pass templates) so both change together.

### Correct

No MCP tool writes scripts. Write each corrected file locally under
`twc-config/{environment}/{tenantId}/server/scripts/…`, with a short list of changes per file.
The user applies them in the console on qa first; then `twc_config_test` again.
