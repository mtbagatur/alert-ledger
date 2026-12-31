# Alert Ledger: Privacy

Last updated: 31 December 2026. Alert Ledger is a Forge app for Jira, built by Taha Bagatur.

## What the app stores
The app stores its own records in Atlassian Forge storage. It has no server of its own.

- Alert records your team sends to the app's webhook: rule name, summary, labels and log lines, saved against Jira issue keys.
- Verdicts and triage notes, with the time and the Atlassian account ID of the person who saved them.
- App settings and the webhook secret. The secret is kept in Forge secret storage.

The Jira issues the app creates also contain the alert's rule name, severity and summary. They stay in your Jira site and follow your Jira permissions.

## What the app reads and writes in Jira
It reads project and issue information (`read:jira-work`) and creates Jira issues for incoming alerts (`write:jira-work`).

## Who can see what
Actions that read or change one incident through Rovo first check that the person asking can see the Jira issue. The question about noisy alert rules returns rule names and counts for the whole site without a check per issue. Do not put confidential information in alert rule names.

## Rovo
If you use the Rovo agent, the evidence of the incident you ask about is passed to Rovo, which is run by Atlassian. The app calls no other AI service.

## What the app does not do
No tracking, no analytics, no advertising, no sale of data, and no calls to services outside Atlassian.

## Retention and deletion
Records stay in the app's storage while the app is installed. Deleting a Jira issue does not delete the app's record for it. The app cannot remove a single record yet; if you need that, write to the address below. After uninstall, the storage is handled under Atlassian's retention rules for Forge apps. Do not send passwords, keys or sensitive logs to the webhook.

## Contact and security reports
taha@tahabagatur.com
