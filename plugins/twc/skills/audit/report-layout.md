# Audit report layout

The audit skill writes the report as one self-contained page: all styles and scripts inside the page, nothing loaded from outside, so it opens offline and can be sent as a single file. It adapts to light and dark display.

## Data

Build the page from the merged results of the workers:

- the date of the audit;
- for each tenant: id, display name, environment, status, purpose, the rulesets that ran, the rulesets that did not apply;
- for each tenant, three lists: the results (rule id, name, status, notes), the questions still open (rule id, question) and the manual rules still unanswered (rule id, name, action);
- statuses: PASS, FAILED, WARNING, INFORMATIONAL, BLOCKED, SKIP.

Embed the data in the page as one JSON value. Every opening angle bracket inside it is written as its escaped character code, so that a value containing a closing script tag cannot end the script.

## Page

- A header with the title, the date and the number of tenants.
- One card per tenant: name, environment, purpose, a verdict (READY when nothing is FAILED or BLOCKED and a rule ran, otherwise NOT READY), a count per status and a proportional bar. One tenant: a single card. Several tenants: the cards side by side, then a comparison table with one row per rule and one column per tenant.
- A sticky toolbar with a search box and one toggle per status to filter the rules.
- For each tenant, a table of rules (id, name, status, notes), failures and warnings first, each status in its own colour: green PASS, red FAILED, amber WARNING, blue INFORMATIONAL, purple BLOCKED, grey SKIP.
- A section for the open questions and one for the manual rules, each with its action.
- Text from the tenant is always inserted as plain text, never as markup.
