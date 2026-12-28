# Support Inbox Desk — Free MIT Starter

A self-hosted n8n starter for customer-support ticket triage. It classifies inbound mail with deterministic rules, writes a ticket row, and creates a **Gmail draft** for a human to review.

This starter runs on your own n8n, Gmail, and spreadsheet. It does not require a paid API.

## Get the free files

Clone with Git:

```bash
git clone https://github.com/a6304212002/support-inbox-desk-free.git
```

Or open https://github.com/a6304212002/support-inbox-desk-free, click **Code**, then **Download ZIP**. After you have the files, follow `QUICKSTART.md`.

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
- `examples/sample-tickets.json` — synthetic messages on reserved example domains
- `QUICKSTART.md` — 10-minute import guide

## Requirements

- Tested on self-hosted n8n 3.0.0, 3.4.1, 3.6.8 and 3.7.6 (real import and mock-transport runs). Imports on self-hosted n8n 2.50.20 (import only; 3.x recommended). n8n Cloud and live Google OAuth2 have not been verified.
- Gmail OAuth2 credential in n8n
- Google Sheets OAuth2 credential in n8n
- A spreadsheet you create from the CSV templates

## Known limitations

- Keyword order is refund, billing, account, technical, then general. `App crash on login` classifies as `account` because account keywords, including `login`, are checked before technical keywords.
- Free f1 has no dedupe. Running the same sample again writes another ticket row and creates another draft.
- Free f1 has no malformed-input branch. Malformed input does not crash. The workflow still writes a ticket and attempts a draft. It does not send mail.
- Non-English text that matches none of the English keywords falls through to `general` and priority `P4`.

## Next step

Follow `QUICKSTART.md`.

## Related tools

Other free starters:

- [Inbound Lead Desk for n8n (free starter)](https://github.com/a6304212002/inbound-lead-desk-free): free n8n workflows for intake, validation, deduplication, rule-based scoring, and overdue follow-up reminders for your own inbound leads.
- [Invoice Inbox Ledger for n8n (free starter)](https://github.com/a6304212002/invoice-inbox-ledger-free): free n8n workflows that archive invoice and receipt emails, keep a Google Sheets ledger, and send a monthly missing-invoice reminder.
- [AI Coding Guardrails Kit (free starter)](https://github.com/a6304212002/agent-guardrails-starter): free MIT starter with plain-text AI coding guardrail rules and a zero-dependency Python pre-commit checker.
- [Release Gate & Rollback Kit (free starter)](https://github.com/a6304212002/release-gate-starter): free offline MIT starter for a local pre-release check and a short rollback plan template.

Paid kits and APIs:

- [Inbound Lead Desk for n8n](https://grokbotuser62.gumroad.com/l/inbound-lead-desk-n8n): paid Standard and Pro packs that add owner assignment, follow-up deadlines, reply drafts, and a weekly summary.
- [Invoice Inbox Ledger for n8n](https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n): paid Standard and Pro packs with vendor rules, Drive watch-folder intake, and monthly summaries.
- [AI Coding Guardrails Kit](https://grokbotuser62.gumroad.com/l/ai-coding-guardrails-kit): paid Standard and Pro packs with larger rule libraries, a CLI runner, and setup guides.
- [Release Gate & Rollback Kit](https://grokbotuser62.gumroad.com/l/release-gate-rollback-kit): paid kits with fuller release checklists, rollback plans, and gate scripts.
- [Email DNS Audit API](https://rapidapi.com/lopsidedbrittlestar/api/email-domain-security-dns-audit-api): checks a domain's email authentication and DNS security records.
- [OpenAPI Breaking-Change Diff API](https://rapidapi.com/lopsidedbrittlestar/api/openapi-breaking-change-diff-api): compares two OpenAPI specs and reports breaking changes.

Ops and reliability starters:

- [On-Call & Incident Command Kit (free starter)](https://github.com/a6304212002/incident-command-starter): free MIT starter with a first 10 minutes response card, a short severity table, a blank postmortem template, and one synthetic timeline.
- [Database Incident Runbook Kit (free starter)](https://github.com/a6304212002/db-incident-starter): free MIT starter with a first-10-minutes triage card and one small read-only quick-health SQL check each for PostgreSQL and MySQL.
- [Git Disaster Recovery Kit (free starter)](https://github.com/a6304212002/git-recovery-starter): free MIT starter with a read-only snapshot script and a recovery command card for the first hour after losing work in Git.

## Support

Contact the seller through the Gumroad product page or your Gumroad receipt.

## License

All files in this starter are released under the MIT License. See LICENSE.

## Related Field Guides & Companion Kits

- [Inbound Lead Desk for n8n (free starter)](https://github.com/a6304212002/inbound-lead-desk-free)
- [Invoice Inbox Ledger for n8n (free starter)](https://github.com/a6304212002/invoice-inbox-ledger-free)
- [All field guides](https://github.com/a6304212002/dev-incident-tools/tree/main/guides)
- [n8n Operations Trio (companion kit bundle)](https://grokbotuser62.gumroad.com/l/n8n-operations-trio?utm_source=github&utm_medium=readme&utm_campaign=support_inbox_desk_free)
