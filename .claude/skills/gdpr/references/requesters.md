# Requester settings and templates

Sources of truth: the Confluence "GDPR TS Request Handling Guide" (v4) and past ticket handling. David Depman's GDPR runbook (Dec 2026) is reference only; the guide and past tickets win where they differ. Check the exact Team in Super Admin before every save: a search for "HPE" alone returns five teams.

## At a glance

| | Okta | Databricks | HPE | Red Hat |
|---|---|---|---|---|
| How to recognise | Sender privacy@okta.com, portal link on `preferences.okta.com` | Sender dsr-noreply@databricks.com, portal link on `privacypreferences.databricks.com` | Sender on hpe.com, subject "TIME SENSITIVE: Customer Removal from People Ai System Request ID: <8 hex>"; or HPE privacy form text ("Delete My Information") | "Contact delete" |
| Subjects seen | "Okta: Processor Request <uuid>"; also "GDPR Processor Request <uuid>" | "Global Privacy Rights Processor Request", "CPRA Processor Request", "GDPR Processor Request", "US Standard Policy Processor Request", each with `<uuid>` | "TIME SENSITIVE: Customer Removal from People Ai System Request ID: <8 hex>" (63 cases in the 60 days to 21 Dec 2026, all from one hpe.com sender; some have two spaces before the ID) | "Contact delete" |
| Super Admin Team | #200000163 Okta_excustomer | #200000476 Databricks Production | #200000197 HPE | #200000400 Red Hat (Confluence guide; team confirmed Dec 2026) |
| Salesforce Account | Okta | Databricks | HPE | Red Hat |
| Type | Task | Task | Task | Task |
| Product Area | GDPR Compliance | "CPRA Processor Request" = CCPA Compliance; all others GDPR Compliance, including "US Standard Policy Processor Request" (83 of 87 past cases, Salesforce, Dec 2026) | GDPR Compliance | GDPR Compliance (34 of 36 past cases; Confluence guide step 1; Harish, Dec 2026) |
| Data subject from | Portal `.json` | Portal `.json` | Form fields in the case | Email list in the case |
| Request type from | Portal `request_kind` | Portal `request_kind` | **Delete** if the request text says to search and remove/delete (note the override in the tracker); otherwise the form's Type of Request | Delete ("Contact delete") |
| Response channel | Okta portal (DataGrail) | Databricks portal (DataGrail) | Reply on the case email | Reply on the case email |
| Post on the case | Yes | Yes | Yes | **No** |
| Super Admin runs | One | One | One | One if the report is all zero; a second run if the first finds data (SKILL.md step 5) |
| Sender check | No | No | No (team decision, Dec 2026) | No (team decision, Dec 2026) |

**Okta vs Databricks is decided by sender and portal host, never by subject.** "GDPR Processor Request" comes from both, and many processor-request cases have no Account. The sender is the case's Supplied Email (or the first incoming EmailMessage); the portal host is in the link in the case text. If the two disagree, or a processor-request subject has neither, treat the case as an other requester (Needs decision). A "Reminder: " prefix doesn't change the requester.

Portal hosts: `preferences.okta.com`, `privacypreferences.databricks.com`. The portal URL is `https://<host>/outbound/<request uuid>/<second id>`; append `.json` for the data. 200 = open, 400 = completed, withdrawn or expired.

## Acknowledgment (HPE and Red Hat only)

From the case email composer, as a reply with the original quoted below, From **support@backstory.ai**, Bcc the case owner. Three paragraphs:

```text
Received.

This request is being processed.

Thank you.
```

HTML: `<p>Received.</p><p>This request is being processed.</p><p>Thank you.</p>`. No sentence about HPE comments.

**Okta and Databricks get no ack.** Source of truth: the Confluence "GDPR TS Request Handling Guide" (v4), which answers them in their portal only, never by replying on the case, and has no ack step (decided by Harish, Dec 2026). They already get Salesforce's automatic "Backstory Case #…" email when the case opens. The runbook's "ack always first" is not followed for them. From address: all outgoing privacy emails in 2026 were sent from support@backstory.ai (Salesforce).

## Super Admin record

app.people.ai/superadmin/gdprrequest/ → More > GDPR requests > Create > Create New Record.

- **Team:** per the table above.
- **Request Type:** delete, or information.
- **Emails:** real emails, comma separated.
- **Ticket Number:** case numbers without leading zeros, comma and space separated, same order as the emails. Max 50 characters (7 tickets).
- **Date Requested:** leave the default.
- "Save and Add Another" keeps Team and Request Type filled.

## DataGrail portal form (Okta, Databricks)

Field names (runbook): never write to the hidden `kind` input or the hidden textarea holding "x".
- Radio `input[name=confirmation]`:
  - deletion: `0` = "No, we do not hold personal data about the data subject"; `true` = "Yes, we have deleted any applicable data belonging to the data subject"; `false` = "No, we could not delete data" (often preselected: always set the radio explicitly).
  - access: `true` = "Yes, we do hold personal data" (preselected); `false` = "No, we do not hold personal data".
- `input[name=email]` Your Email Address: the case owner's own Backstory work email.
- `textarea[name=notes]`: template below.
- `input[name=perjury_confirmation]`: the declaration. This is a legal certification.
- React inputs need the native value setter plus `input` and `change` events. Read each field back by name and check the screenshot; never trust the setter.
- Success page: "Request submitted. Thank you for completing this request." Keep its screenshot: a completed ticket can't be viewed again.

### Notes, no data

```text
Data Subject: <masked email>

Our investigation regarding the above data subject shows we had no data for this data subject.

Our investigation is complete.

Please let us know if you have any questions.
```

### Notes, data deleted

```text
Data Subject: <masked email>

Our investigation regarding the above data subject shows we had data for this data subject and it has been deleted.

Our investigation is complete.

Please let us know if you have any questions.
```

## HPE reply (case email, Reply All)

No data:

```text
Data Subject: <masked email>

Our investigation regarding the above data subject shows we had no data for this data subject.

Our investigation is complete.

Please let us know if you have any questions.

Best regards,
People.ai Support
support@people.ai
```

Data deleted: the data-deleted Notes text above. Whether it carries the signature is undecided: ask Harish.

Composer: Return Return for a blank line; click the blank first line before typing; never use ctrl+Home. Before editing, check the draft isn't already sent (EmailMessage Status 3 = sent, 5 = draft).

## Red Hat reply

Use the run's report, as a real HTML table (`border="1" cellpadding="5" cellspacing="0"`, bold header, masked emails, name/title/phone fields "None", Total row), set through the composer's CKEditor (`CKEDITOR.instances.editor.setData(html)` in the "CK Editor Container" iframe). Body above the table:

**One run (first report all zero):**

```text
We have completed our work. No activities exist for any User in the list you sent.

Thanks,

<case owner's first name>
```

**Two runs (first report found data, second all zero).** Table = the second report:

```text
We have completed our work. Activities were found for some of the addresses you sent and have been deleted. We ran the process a second time to confirm: no activities now exist for any User in the list.

Thanks,

<case owner's first name>
```

Not GDPR wording. No Post on the case. Based on past replies (00017652 one run; 00013932, 00015496, 00016856 two runs).

## Post (Okta, Databricks, HPE)

Post tab, visibility People.ai Only, three lines from the report row:

```text
<masked email>
| None | None | None | None | None | None | None | <emails> | <meetings> | <calls> |
<hash>
```

Reminder or duplicate with an unavailable ticket: `This Ticket is not accessible.`

## Salesforce UI notes (runbook lessons)

- Use element lookups, never screen coordinates: the window size changes between pages.
- Wait for the case page to finish loading before clicking the Post tab, or a stray email draft opens. Discard it (trash icon > Discard) and confirm no draft remains.
- Close: path "Closed" > "Select Closed Status" > set the select to Closed (dispatch `change`) > Save. The list view can't close cases in bulk.
- Account is set on the case page (Account Details > Search Accounts; click the result straight away).
- Batches of about 5 cases per browser pass; larger ones have timed out.
- Verify Posts with `SELECT Parent.CaseNumber, Type, CreatedDate FROM CaseFeed WHERE Type = 'TextPost' AND Parent.CaseNumber IN (...)`.
