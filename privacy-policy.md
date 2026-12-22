# TetherAI Privacy Policy

**Effective date:** 22 December 2026  
**Last updated:** 22 December 2026  
**App:** TetherAI (Atlassian Forge app)  
**Provider:** the TetherAI app owner identified on the Atlassian app listing

This Privacy Policy explains how TetherAI processes personal data when an organization installs the app on an Atlassian Cloud site. It is written for site administrators, users of the installed app, and anyone whose personal data appears in meetings or Atlassian content that TetherAI processes.

TetherAI is a Forge app. It runs on Atlassian’s Forge platform and uses Jira, Confluence, Rovo, and Teamwork Graph APIs. It does not operate a separate TetherAI customer database outside Atlassian.

This policy is the public privacy notice for the app listing. It is not a substitute for the privacy terms of Atlassian, Slack, Microsoft, or the organization that installed the app.

## 1. Who is responsible

**The installing organization** is the controller of Jira issues, Confluence pages, meeting content, and other workspace data that already lives on its Atlassian site.

**The TetherAI provider** processes that content only to provide the app’s features, and is responsible for personal data stored in TetherAI’s Forge app storage.

**Atlassian** provides the Forge platform, Jira, Confluence, Rovo, and related services under Atlassian’s own terms and privacy policy.

If Slack or Microsoft Teams notifications are enabled, those services process the alert content under their own terms.

## 2. What TetherAI does

TetherAI helps an engineering team turn meeting transcripts into Jira and Confluence work. Depending on admin settings, it can:

- read meeting transcripts from Loom, a consent-gated webhook, pasted notes, or Confluence pages
- search existing Jira issues and propose backlog items, standup updates, duplicate links, and Epic Hubs
- recommend focus time on a Jira issue
- draft Confluence runbooks
- send confirmation-gated Slack or Microsoft Teams alerts

TetherAI does not create, update, link, transition, publish, or notify until a person confirms the action, except for storing a redacted inbound webhook transcript after the sender has confirmed consent.

## 3. Personal data we process

TetherAI may process the following categories of personal data:

| Category | Examples | Why |
|---|---|---|
| Account identifiers | Atlassian `accountId` of the acting user, reviewers, meeting host, and focus-time recipient | Authorization, @mentions, role routing, and showing a request only to the intended person |
| Profile details | Display name of a reviewer stored in project role settings; optional meeting host name supplied with a webhook | Show who holds a review role and who hosted a meeting |
| Meeting content | Transcript text, meeting title, source, timestamps | Draft Jira and Confluence work for human review |
| Work content | Jira issue keys and summaries, Confluence page text, pull-request or deployment signals from Teamwork Graph | Match work, detect duplicates, and propose updates |
| Contact details that appear in meetings | Names, work emails on an admin allowlist, and other details that remain after redaction | Needed to understand the meeting; personal emails and similar identifiers are redacted where detected |
| Admin configuration | Slack channel IDs, Confluence space IDs, allowlists, capability switches | Run the features the site admin enabled |
| Secrets configured by an admin | Slack bot token, Teams workflow webhook URL, webhook shared secret | Authenticate outbound alerts and inbound webhooks |

TetherAI does **not** collect calendar credentials, does **not** book calendar events, and does **not** store meeting audio or video. Focus-time recommendations only open an editable Google Calendar or Outlook draft in the recipient’s own browser after that person chooses to do so.

## 4. Redaction

Before a webhook transcript is stored, and before previews, Slack or Teams posts, or Confluence publishing, TetherAI redacts detected credentials and personal identifiers, including personal email addresses, phone numbers, payment card numbers, government ID numbers, and certain labelled dates of birth or home addresses.

Team member names, Jira @mentions, ticket keys, and work emails on the project’s Internal Email Domains allowlist may be kept because reviewer routing depends on them. Redaction is a safeguard. It is not a guarantee that every personal detail in free-form speech will be detected. A person still reviews proposed writes.

## 5. Where data is stored and how long it is kept

TetherAI stores app data in Atlassian Forge Key-Value Storage for the installed site.

| Data | Retention |
|---|---|
| Webhook transcripts | Up to 7 days, then deleted by storage TTL. The recent-transcript index keeps at most 20 entries. |
| Runbook drafts awaiting approval | Up to 7 days, then deleted by storage TTL. The draft index keeps at most 20 entries. |
| Focus-time requests | Up to 7 days, then deleted by storage TTL. |
| Project roles, including reviewer `accountId` and display name | Until an admin changes them, or until the app is uninstalled and the data is no longer required |
| Governance settings, including the `accountId` of the admin who last saved them | Until an admin changes them, or until uninstall |
| Encrypted Slack, Teams, and webhook secrets | Until an admin replaces or removes them, or until uninstall |

Jira comments, Jira issues, and Confluence pages created after a user confirms an action are stored in the customer’s Atlassian site under that site’s retention rules, not in TetherAI’s temporary Forge storage.

## 6. Legal bases

Where the GDPR or similar laws apply, processing is based on:

- **Performance of a contract** or steps requested by the installing organization, to provide the app the organization installed
- **Legitimate interests** of the installing organization in coordinating engineering work, balanced against the rights of the people whose data appears in meetings and tickets
- **Consent**, where a webhook sender must set `consentGranted` to true before a transcript is accepted
- **Legal obligation**, where a privacy request or applicable law requires a response

The installing organization is responsible for having a lawful basis to put meeting content and employee data into Jira, Confluence, Slack, or Teams.

## 7. Who receives data

TetherAI shares or discloses personal data only as needed to provide the app:

- **Atlassian**, to run Forge, Jira, Confluence, Rovo, and Teamwork Graph
- **Slack**, only if an admin connects Slack and a user confirms an alert
- **Microsoft Teams / Power Automate**, only if an admin saves a Teams workflow webhook and a user confirms an alert
- **The installing organization’s users**, according to that site’s Jira, Confluence, Slack, and Teams permissions

TetherAI does not sell personal data. It does not use meeting content for advertising.

## 8. International transfers

Atlassian, Slack, and Microsoft may process data in countries other than the user’s own country. Those providers publish their own transfer safeguards. Forge storage location follows the Atlassian site and Forge platform configuration for that installation.

## 9. Security

TetherAI uses Forge authentication, encrypted Forge secrets, timing-safe webhook secret checks, consent checks, allowlists, and human confirmation before writes. Secrets are not written to previews, logs, Slack, Teams, or Confluence pages. No internet service can promise absolute security.

## 10. Your rights

Depending on applicable law, you may have the right to request access, correction, deletion, restriction, portability, or objection, and to lodge a complaint with a data protection authority.

Because most workspace content lives on the installing organization’s Atlassian site, start with that organization’s Jira or Confluence administrator. For personal data stored only in TetherAI Forge storage, contact the app provider using the customer support contact published on the TetherAI Atlassian app listing.

If you are an Atlassian user, you can also review apps associated with your Atlassian account through Atlassian’s account privacy tools.

## 11. Children

TetherAI is a workplace app. It is not directed at children and is not intended for use by anyone under 16.

## 12. Changes

If this policy changes, the updated version will be published at the same public URL, and the “Last updated” date will change.

## 13. Contact

Privacy questions and requests: use the **Customer support contact** published with the TetherAI app on Atlassian.

App owner profile: [https://github.com/HebaShamardy](https://github.com/HebaShamardy)

Public documentation: [https://github.com/HebaShamardy/tetherai-docs](https://github.com/HebaShamardy/tetherai-docs)
