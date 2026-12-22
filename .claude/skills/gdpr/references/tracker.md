# GDPR Request Tracker

Google Sheet "GDPR Request Tracker", ID `1YVPtdtwxulZlgqkQw0xl5rmdd0kBkGT0nlV4n-IEEkU`, time zone America/New_York. Read and write it with the Google Sheets connector.

## When a row is written

- Right after **each Super Admin save** (one row per case in that save), or
- When a case needs Harish's decision (Status **Needs decision**).

No row is written for a case that was only looked at.

## Requests tab (A–L)

| Col | Field | Notes |
|---|---|---|
| A | Request ID | Okta, Databricks: portal uuid. HPE: the 8-character ID after "Request ID:" in the subject (trim spaces); the case number if the subject has none. Red Hat: the case number |
| B | Case number | 8 digits, text |
| C | Requester | Okta, Databricks, HPE, Red Hat; blank for an "other requester" case (the Account goes in the Note) |
| D | Team | Super Admin team number, text |
| E | Type | delete, information |
| F | Deadline | yyyy-mm-dd |
| G | Run requested on | yyyy-mm-dd |
| H | Status | see below |
| I | Decision | Harish fills it for Needs decision rows |
| J | Last updated (ET) | |
| K | Note | Reason, outcome, "Reassigned to <name>, <date>". **Never an email or a name of a data subject.** |
| L | Email hash (SHA-256) | Of the lowercased, trimmed email: `printf '%s' "<email>" \| sha256sum` |

### Status values (Lists tab, column A)

Run requested · Run 2 requested · Report received · Responded · Closed · Failed · Escalated · Needs decision

### Decisions (Lists tab, column F)

Close as not accessible · Run deletion anyway · I'll handle it

A Needs decision case appears in the push summary every morning until Harish picks a Decision here or decides in a live session. Setting a Decision doesn't act by itself: the next run reads it (SKILL.md step 1, item 8). To act the same day, set it and run `/gdpr <case number>`; otherwise the 8:44 run lists the case as ready and the next live `/gdpr` acts on it, after Harish approves the batch.

| Decision | Leads to |
|---|---|
| Close as not accessible | Batch C: Post "This Ticket is not accessible.", close |
| Run deletion anyway | Back to step 2 with the held check overruled; continues as the type it arrived as |
| I'll handle it | Out of every batch and the push; Note "Harish handling, <date>" |

Which Decisions are allowed depends on why the row was held (the reason is in the Note):

| Held because | Allowed |
|---|---|
| Portal 400 on a new case (cases B, C) | All three |
| Portal 400 after Super Admin was saved (case E) | Close as not accessible, I'll handle it |
| Anomaly check failed | All three (Close as not accessible for spam, tests or requests that turn out not to be real; Harish, 2026-12-22) |
| Report didn't match (step 5) | I'll handle it |
| Other requester | I'll handle it (the agent never works these, hard rule 8; confirmed by Harish 2026-12-22: about 79 real requests since mid-2024, mostly to Backstory itself via OneTrust, the website form or staff forwards, with no single team to run in) |
| Reply to an earlier request | I'll handle it |

Every Needs decision Note starts with the hold reason as written in the first column above (e.g. "Anomaly check failed: …"), so a run can tell which Decisions are allowed.

Any other Decision keeps the row as Needs decision and is named in the push.

## Daily log tab (A–K)

Date · Case number · Request ID · Requester · Team · Type · Outcome · QA result · QA reason · Approved by · Email hash

- One row per case per day it was worked.
- Outcome values: No data held, Data deleted, Ticket not accessible, Failed.
- QA result: Pass, Fail, or blank when a check can't run yet (e.g. report pending). QA results are written by the processor from the `gdpr-qa` report; the QA agent itself writes nothing.

## Evidence

Form and confirmation screenshots go to a restricted Drive folder (location: open decision 6). Never into the sheet, the repo, Slack or a notification.
