# Support Inbox Desk — Free MIT Starter

A self-hosted n8n starter for customer-support ticket triage. It classifies inbound mail with deterministic rules, writes a ticket row, and creates a **Gmail draft** for a human to review.

This starter runs on your own n8n, Gmail, and spreadsheet. It does not require a paid API.

Public MIT repository: [https://github.com/a6304212002/support-inbox-desk-free](https://github.com/a6304212002/support-inbox-desk-free)

## Safety

- Customer replies are created as Gmail drafts only.
- Workflows never auto-send mail to external customers.
- Import the CSV templates into a spreadsheet you own. This kit does not ship shared copy links.

## Tiers

| Capability | Free MIT | Standard ($29) | Pro ($49) |
| --- | --- | --- | --- |
| License | MIT | Single-company commercial | Single-company commercial |
| Basic triage workflow | Yes (`f1`) | No | No |
| Gmail poll, VIP lookup, thread dedup | No | Yes (`s1`) | Yes (`s1`) |
| KB FAQ auto-draft | No | Yes (`s2`) | Yes (`s2`) |
| SLA overdue internal alerts | No | Yes (`s3`) | Yes (`s3`) |
| Resolution and SLA-met sync | No | Yes (`s4`) | Yes (`s4`) |
| Business-hours SLA and holidays | No | No | Yes (`p1`) |
| 75% / 100% / 150% escalation | No | No | Yes |
| Daily open-ticket digest | No | No | Yes |
| Optional BYOK AI polish (off by default) | No | No | Yes (`p2`) |
| CSV / JSON / Markdown templates | Starter set | Full Standard set | Full Pro set |

Standard and Pro packages contain S1–S4. They do not include the Free `f1` workflow. Pro adds `p1` and `p2`.

Standard and Pro: [https://grokbotuser62.gumroad.com/l/support-inbox-desk-n8n](https://grokbotuser62.gumroad.com/l/support-inbox-desk-n8n)

## What is in this starter

- `workflows/f1-support-triage-basic.json` — manual dry-run workflow
- `templates/tickets.csv` and `templates/faq-kb.csv` — import these into your own sheet
- `examples/sample-tickets.json` — synthetic messages on `example.com` / `example.org`
- `QUICKSTART.md` — 10-minute import guide

## Requirements

- self-hosted n8n 2.50.x+ (verified on 2.50.20)
- Gmail OAuth2 credential in n8n
- Google Sheets OAuth2 credential in n8n
- A spreadsheet you create from the CSV templates

## Next step

Follow `QUICKSTART.md`.
