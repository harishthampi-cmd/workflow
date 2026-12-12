# The 8:44am cloud run

**Not scheduled yet.** Create the scheduled task only after the team approves the workflow and Harish asks. Settings when that happens:

- Name: "GDPR daily run"
- Schedule: `CRON_TZ=America/New_York 44 8 * * 1-5` (weekdays 8:44am ET)
- A fresh cloud session on each run, push notification on (email only if Harish asks)
- The cloud environment must allow `preferences.okta.com` and `privacypreferences.databricks.com` (open decision 5), or the run skips the portal `.json` reads and says so

## Prompt for the scheduled task

```text
Run the /gdpr skill in cloud mode (read only). Follow .claude/skills/gdpr/SKILL.md and its references/cloud-run.md.
Do steps 1, 2, 3 and 5, build the Batch A, B and C tables, run the gdpr-qa agent on the previous business day's cases, and update the tracker sheet. Do not accept queue cases, write to Salesforce, Super Admin, a portal or Gmail, or send anything. End with the one-line push summary.
```

## What the cloud run does

1. Steps 1–3 (intake, identify, checks). Queue cases are listed, not accepted: accepting happens in the live session.
2. Step 5 (reports) for rows already saved.
3. Builds the Batch A, B and C tables and shows them in full in the session (masked emails only), so Harish can read them from the push on his phone.
4. Runs `gdpr-qa` on the previous business day's cases; writes the results to the daily log.
5. Updates the tracker (Needs decision rows, Report received). Rows Harish has decided are listed in the batch they lead to, marked "decided"; the cloud run doesn't act on them.
6. Ends with the push summary line (see SKILL.md).

The live session rebuilds the tables from fresh data before asking for approval: it never acts on the morning's tables.

## What it never does

Send, reply, forward, label, archive or draft email; post anywhere; change Salesforce, Super Admin or a portal; accept cases. If a connector fails, say which one and stop that part.
