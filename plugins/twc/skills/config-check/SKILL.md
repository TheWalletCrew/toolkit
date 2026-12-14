---
name: config-check
description: 'Explain and fix the configuration test of a Wallet Crew tenant: run the test, explain each failing check in plain words, blocking errors first, say what to do and on which admin console screen, and apply an offered fix after a preview and your yes. Use for "why does the configuration test fail", "fix the configuration", "what does LOC-005 mean".'
---

# config-check

Runs the configuration test of one Wallet Crew tenant, explains what fails in plain language and helps fix it. Reading changes nothing. A fix changes the tenant configuration, and only after the user has seen what it changes and said yes.

## Steps

1. Choose the tenant. List the tenants with `twc_tenants_list`. A tenant id comes only from that list, never from a name the user gives. Work on production and say so.
2. Run the test with `twc_config_test`: give the tenant, and turn on the slow tests so the checks that contact other systems run too. Leave the passed tests off: the summary counts them. Give rule ids or categories only when the user asks about some.
3. When the result says it was cut short, some findings did not fit. Run the test again once per category, in one parallel batch, and use those results.
4. Answer as described below, then offer to fix.

## How to explain the result

Each finding carries a rule id such as LOC-005, a status, a message, the subject it is about, a recommendation, and sometimes the admin console screens where it is fixed, the fixes the platform can apply, and notes for the assistant.

- Order by impact. When the result says the configuration is not valid, a blocking test failed and the configuration cannot be saved as it is: say so first. Then the errors, then the tests that could not run, then the warnings, then the information notes.
- For each finding, say in plain words what is wrong and why it matters, without the internal jargon of the message. Give the rule id so the user can find it again.
- Say what to do: the recommendation, in plain words, and the admin console screens the finding names, each with its label and its path. The path already names this tenant, so the user can open that screen of their own tenant directly.
- A test that needs a review cannot be decided by the server, because it has no language model. It comes with a question and the data it is about. Judge it only from that data, never from a guess, give a verdict with one short reason, and say it is your judgment. When the data is missing, the user may lack the permission that returns it: say the test cannot be judged and what is missing.
- A test that could not run says why. Run a test that timed out or whose partner did not answer once more on its own. When the platform did not call another system because the tenant does not allow it, say which screen allows it. When the feature is not set up on the tenant, it is information only, unless the user expects the feature.
- The notes for the assistant come once per rule, on its first finding, and name the tools, files and pitfalls for acting on that rule. Read them before proposing a change and apply them to every finding of the same rule.
- Never repeat a secret, and quote personal details only where the explanation needs them.

## How to fix

Only when the user asks, one finding at a time.

- When a finding lists a fix, give its title and its description, which says exactly what the fix will change in the tenant configuration. Ask whether to apply it, and wait for a clear yes.
- Then call `twc_config_fix` with the tenant, the rule id, the fix id and the subject of the finding. This first call changes nothing: it returns a preview of the changes. Show that preview to the user and wait for a clear yes again.
- Only then repeat the call with the same arguments and the confirmation token from the preview. The token is short-lived: when it has expired, ask for a new preview. If the client shows its own yes or no form instead, the user's answer there is the confirmation.
- After the fix, run `twc_config_test` again with that rule id only, and say whether the test now passes. If the fix tool answers that the fix no longer applies, run the test again and explain the new result.
- When a finding lists no fix, walk the user through the change on the admin console screen it names. Use another write tool only when the finding itself names it, with the same preview and the same clear yes.

A fix needs the tenant to allow assistant writes, the user to have allowed writes on that tenant in the console for a limited time, and a role that may fix configuration test findings and write the configuration. A refused write changed nothing. When a write is refused, say so plainly, give the console page the refusal names so the user can allow writes there, and stop. Never try another way to make the same change.
