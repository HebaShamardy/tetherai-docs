# TetherAI setup

This page describes how to install TetherAI and complete the one-time setup.

## Install TetherAI

Open this link while signed in to the Atlassian site where you want to try the app. It installs TetherAI for Jira and Confluence:

[Install TetherAI](https://developer.atlassian.com/console/install/26d28972-d027-4f49-ad6e-4cb9fbbcabad?signature=AYABeMc99k9It69OeZLNuR4yPrQAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBbLb5dlVjDY8onxd441Yj1QAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDGZRigUoTBvDCUbptQIBEIA7oDvmEZyP15pYuNd1MiMB0X04C%2BaXN4wq%2BpkVlkiLTcX2OA5tUoQ2zjAzKq6r7JFqEDiyhWg%2FdeLleswAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGkfvuMFneQRM0sXymrFWHoAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQM9LvZ8Hw4%2B6Gx0dyVAgEQgDuLQglQ6d%2F%2BCqDoJUVDFGlhwP9VNLj8XFxp%2BJGrgfWMyYIqFYXo6yZK1dPhjZiBT6nGvlujkN6JVW8GWgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAUHBlOtwXCmWtVi9OLwYBiMAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAykMVXWKRFqmLhGEP8CARCAO%2Bu7pFpplw1Fp%2BVKCrdlx%2FzS77QxiqMVtDEoLzu%2BAQIubqr3TsVXVqnBkiDipkC6W4NOzI0ENZiiSUmrAgAAAAAMAAAQAAAAAAAAAAAAAAAAACSHX9e3%2FTTtXwwWbPStWjD%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIRcVP3eT8hZgBFbEB1ESZExxNxC1lXLfyrCe9YR%2FtnAiMDXE98TZNhrEtCCn4Fdkj9wkjk%2Bs%2B8FHphrUK%2FIttTQvE%3D&product=confluence&product=jira)

After installation, continue with the steps below.

## 1. Open settings

In Jira, open the space, then:

**Space settings > Apps > TetherAI Settings**

The page has three tabs:

- **Connections and Destinations**
- **Team Roles**
- **Governance and Guardrails**

## 2. Slack

Create a Slack app with the bot scopes `chat:write`, `channels:read`, and `groups:read`. Install it to the workspace and invite the bot to the target channels.

Then paste the Bot Token (`xoxb-...`) under **Connections and Destinations**. The token is stored as an encrypted Forge secret and is never shown again.

Choose the Slack channel, save destinations, and send a test message.

Channels outside the project allowlist are refused.

## 3. Microsoft Teams

TetherAI uses a Teams **Workflows** webhook:

1. In Teams, open the target channel, choose **... > Workflows**, and pick **Send webhook alerts to [channel]**.
2. Save the workflow and copy the webhook link.
3. Paste the link under **Connections and Destinations > Microsoft Teams** and choose **Save webhook URL**.
4. Send a test message.

The webhook URL is stored as an encrypted Forge secret and is never shown again.

## 4. Confluence destinations

On **Connections and Destinations**, choose:

- the default Epic Hub space
- the default Runbook space

## 5. Webhook transcripts

On **Connections and Destinations**, copy the webhook URL and use **Rotate secret**. The secret is shown once.

Send `POST` with header `x-tether-webhook-secret` and a JSON body that includes:

- `projectKey`
- `transcriptText`
- `consentGranted`: `true`
- `meetingTitle`
- `source`
- `timestamp`

Optional fields: `hostAccountId`, `hostName`.

## 6. Team roles

On **Team Roles**, assign Product Manager, Architect, Tech Lead, and Engineering Lead. TetherAI uses these roles for review routing and @mentions.

## 7. Governance

On **Governance and Guardrails**, a project admin can:

- enable or disable TetherAI for the project
- switch individual capabilities on or off
- set the Slack channel allowlist
- set the cross-project duplicate-search allowlist
- set internal email domains that personal-information redaction should keep

Everything is enabled until an admin changes it.

## 8. Focus time

No calendar connection is required. A reviewer confirms a focus-time recommendation in Rovo. The recipient opens the **TetherAI Focus Time** panel on the Jira issue and can open a Google Calendar or Outlook draft.

## 9. Runbooks

Handover and procedure meetings can produce a Confluence runbook draft. Nothing is published until the host approves the content and target space.
