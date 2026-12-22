# TetherAI setup

This page describes the one-time setup for a site that has TetherAI installed.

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
