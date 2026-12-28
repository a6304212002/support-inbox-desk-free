# Quickstart (about 10 minutes)

This guide uses local CSV templates. Create the spreadsheet in your own Google account or Excel. Do not look for a shared copy link.

Tested on self-hosted n8n 3.0.0, 3.4.1, 3.6.8 and 3.7.6 (real import and mock-transport runs). Imports on self-hosted n8n 2.50.20 (import only; 3.x recommended). n8n Cloud and live Google OAuth2 have not been verified.

## 1. Create the tickets sheet

1. Open Google Sheets, Excel, or another spreadsheet tool.
2. Import `templates/tickets.csv`.
3. Name the tab `Tickets`.
4. Copy the spreadsheet ID from your own sheet URL. The ID is the long token between `/d/` and `/edit`. Keep that ID in n8n; do not paste a public copy link into this kit.

## 2. Optional FAQ sheet

1. Import `templates/faq-kb.csv`.
2. Name the tab `FAQ_KB`.
3. The free workflow does not auto-draft from the KB. The file is here so you can grow into Standard later.

## 3. Import the workflow

1. In n8n, choose **Import from File**.
2. Select `workflows/f1-support-triage-basic.json`.
3. Leave the workflow inactive until credentials are set.
4. Open **Append Ticket Row** and replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID.
5. Attach your Gmail OAuth2 and Google Sheets OAuth2 credentials. The exported file does not include credential ids.

## 4. Dry-run

1. Click **Execute workflow**.
2. The Set node loads a synthetic message from `alex.customer@example.com`.
3. Confirm a row appears on `Tickets`.
4. Confirm Gmail created a **draft**, not a sent message.
5. Review the draft yourself. Send it only if the text is correct.

## 5. Try another sample

Edit **Load Sample Ticket** with a message from `examples/sample-tickets.json` and run again.

Keyword order is refund, billing, account, technical, then general. `App crash on login` classifies as `account` because `login` is an account keyword and account is checked before technical.

Free f1 has no dedupe and no malformed-input branch. A repeated sample writes another row. Malformed input does not crash. Non-English text that matches none of the English keywords falls through to `general` and `P4`.

## Draft-only rule

F1 creates a Gmail draft on the sample thread. It does not send customer email. Keep that rule if you extend the workflow.
