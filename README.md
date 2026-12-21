# Zayis waitlist confirmation

A signup should create a record and give the visitor a clear acknowledgment. I connected Google Forms, Apps Script, a self-hosted n8n webhook, Sheets and Gmail, then tested the path from submission through email delivery.

```mermaid
flowchart LR
  A[Google Form] --> B[Apps Script]
  B --> C[n8n webhook]
  C --> D[Google Sheets]
  D --> E[Gmail confirmation]
```

## Try a safe sample

[Download the demo workflow](waitlist-demo.json) using GitHub’s download button. Import the JSON into n8n and select **Execute workflow**. Open the second node to inspect the output.

| Sample | Result |
| --- | --- |
| W01 | A spreadsheet row and confirmation draft |
| W01 again | Duplicate skipped within this run |
| W02 | Missing email flagged for review |

This standalone simulation uses fictional records. It previews the outputs locally without sending email or writing to a spreadsheet. The original integration is described below. The sample resets with each run.

## Reproducing the checks

Use a test form, a separate sheet and an inbox you control. The original lab used Docker Compose on AlmaLinux in VirtualBox and Gmail OAuth2.

1. Submit a fictional name and test address. Confirm that the form trigger runs.
2. Inspect the n8n execution to confirm the webhook received the intended fields.
3. Match the sheet row to the submission and check the recipient inbox.
4. If the row exists but the email is missing, inspect the Gmail step before replaying the entire flow.

For production, add a unique submission key and delivery timestamp so retries cannot send a second confirmation. This walkthrough omits live webhook URLs, credentials and subscriber records.

[View all projects](https://github.com/kdavis46#readme)
