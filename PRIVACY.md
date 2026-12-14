# Alert Ledger: Privacy

Last updated: 14 December 2026. Alert Ledger is a Forge app for Jira, built by Taha Bagatur.

## What the app stores
All data stays in Atlassian Forge storage for your own site. The app has no server of its own, and it sends no data outside Atlassian.

- Alert records your team sends to the app's webhook, saved against Jira issue keys.
- Verdicts and triage notes your team writes, together with the Atlassian account ID of the person who wrote them.
- App settings and the webhook secret. The secret is kept in Forge secret storage.

## What the app reads
Jira issues in the projects you connect (`read:jira-work`). It creates and updates Jira issues for incoming alerts (`write:jira-work`). The Rovo actions check that the person asking can see the issue before they answer.

## What the app does not do
No tracking, no analytics, no advertising, no selling or sharing of data, and no calls to outside services.

## Retention and deletion
Data stays until you uninstall the app. When you uninstall, Atlassian deletes the app's Forge storage under its own retention rules. Don't send credentials or sensitive log content to the webhook.

## Contact
taha@tahabagatur.com
