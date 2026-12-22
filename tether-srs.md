# TetherAI — Software Requirements Specification (v6.3)

**Product:** TetherAI (Engineering Workflow Orchestrator for Jira, Confluence, Loom, Slack, Microsoft Teams & Calendar)  
**Platform:** Atlassian Forge (`nodejs24.x`), Rovo Agent, Rovo MCP (`rovo:mcp`), Atlassian Teamwork Graph, Forge External Auth  
**Development Site:** `one-atlas-ntan.atlassian.net` (Project: `TETH`)  
**Last Updated:** December 21, 2026

---

## 1. Executive Summary
TetherAI is an organization-wide Atlassian Forge and Rovo orchestrator that turns messy, unscripted engineering meetings into structured Jira backlogs, workflow-safe standup status updates, deduplicated cross-team links, live Confluence Epic Hubs, cross-app Teamwork Graph sync proposals, Jira-native focus time recommendations, role-owned operational Runbooks, and confirmation-gated Slack and Microsoft Teams alerts. Every write operation is governed by semantic confidence gating, a zero-CLI Project Setup & Governance hub, central guardrails middleware, explicit human-in-the-loop (HITL) approval, and enterprise privacy guardrails that redact credentials and personal information before previews, storage, or publishing.

---

## 2. Functional Requirements Overview

| ID | Feature Name | Primary Scope |
|---|---|---|
| **FR-1** | Three-Mode Consent-First Ingestion | Loom via Teamwork Graph, consent-gated webhook (`webtrigger`), and zero-bot fallbacks |
| **FR-2** | Signal Filtering & Meeting Classification | Inline noise stripping and content-based routing across meeting types |
| **FR-3** | Hierarchical Backlog, Emergent Scope & Confidence Gating | 3-part ADF skeleton, semantic Jira matching, 3-tier confidence gating, parent-linked follow-ups |
| **FR-4** | Cross-Team Semantic Deduplication | Cross-project JQL sweeps, duplicate detection, `Relates` linking, non-destructive updates |
| **FR-5** | Role-Based Human Review & `@Mentions` | Per-project role mapping in `@forge/kvs`, reviewer routing, ADF `@mention` tags |
| **FR-6** | Confluence Epic Hub Table | Confluence REST API v2 `atlas_doc_format` upsert with `inlineCard` Jira Smart Links |
| **FR-7** | Teamwork Graph Context & Cross-App Proposals | PR/deployment/doc graph reads and 4 HITL cross-app sync proposals |
| **FR-8** | Daily Standup Sync & Status Transitions | Workflow-safe Jira Transitions API + separate timestamped ADF progress/blocker comments |
| **FR-9** | Custom MCP Server for Slack Notifications | Slack `chat.postMessage` Block Kit alerts for approvals, duplicates, blockers, and runbooks |
| **FR-10** | Intelligent Focus Time Recommendations | Lead-approved Jira mention, recipient-only issue panel, and optional Google Calendar or Outlook event drafts |
| **FR-11** | Unified Project Setup & Governance Settings UI | 3-tab `jira:projectSettingsPage` (Forge UI Kit) for connections, roles, governance, and self-healing onboarding |
| **FR-12** | Central Guardrails Middleware | Pre-execution enforcement in `src/index.js` blocking opted-out projects and non-allowlisted channels |
| **FR-13** | Expose Governed Tools via `rovo:mcp` | Single `rovo:mcp` module exposing governed TetherAI actions to Rovo Studio and external MCP clients |
| **FR-14** | Handover & Tribal Knowledge Runbook Capture | Host-gated Confluence Runbook publishing with SOP deduplication, role ownership, and credential and personal-information redaction |
| **FR-15** | Microsoft Teams Channel Notifications | Teams Workflows webhook Adaptive Card alerts for the same four notification types as Slack |
| **FR-16** | Credential & Personal-Information Redaction | Two redaction types applied to transcripts, previews, storage, and every Jira, Confluence, Slack, and Teams write |

---

## 3. Detailed Functional Requirements

### FR-1: Three-Mode Consent-First Transcript Ingestion
**Objective:** Support frictionless transcript capture across Atlassian-native and external meeting tools without forcing bot joins or storing unauthorized media.

1. **Mode 1 — Loom-Native Ingestion (Primary):**
   - Pulls accessible `LoomMeeting` transcripts and summaries via `api.asUser().requestTeamworkGraph(...)` (`fetch-loom-transcript`).
   - Handles unindexed Loom meetings or unapproved graph scopes gracefully with actionable diagnostics rather than crashing or silently falling back to fake data.
2. **Mode 2 — Consent-Gated Text-Only Webhook:**
   - Exposes a Forge `webtrigger` (`urlFormat: v2`, `response: dynamic`) accepting text-only JSON transcript payloads from external meeting tools.
   - Authenticates requests using a shared secret header (`x-tether-webhook-secret`) verified via constant-time comparison (`crypto.timingSafeEqual`) against the encrypted secret (`kvs.setSecret()` or `TETHER_WEBHOOK_SECRET`); rejects invalid requests with HTTP `401`.
   - Strictly enforces `consentGranted === true`; rejects missing or false consent with HTTP `403`.
   - Rejects binary/video blobs, caps payload size at 250 KB, sanitizes control characters, and stages text payloads in `@forge/kvs` with a 7-day TTL and bounded index (latest 20 entries).
   - Provides a read-only `fetch-ingested-transcripts` action so Rovo Chat can retrieve staged transcripts on demand.
3. **Mode 3 — Zero-Bot Fallbacks:**
   - Accepts directly pasted transcripts or notes (Zoom `.vtt`/`.txt`, Teams `.vtt`, Google Meet transcripts, plain text) in Rovo Chat.
   - Reads existing Confluence meeting notes pages via Confluence REST API v2 (`fetch-confluence-page`, `atlas_doc_format`) and extracts plain text for pipeline processing.

**Acceptance Criteria:**
- [ ] Loom transcripts retrieve cleanly via Teamwork Graph when indexed and return clear guidance when unavailable.
- [ ] Webhook rejects unauthenticated calls (`401`), unconsented calls (`403`), and oversized/binary payloads, while accepting valid text payloads (`202`).
- [ ] Pasted transcripts and Confluence notes enter the exact same downstream classification and review pipeline.

---

### FR-2: Inline Signal Filtering & Meeting Classification
**Objective:** Strip meeting artifacts and chatter inline, then route work based strictly on conversation content.

1. **Inline Signal Filtering:**
   - Strips WEBVTT headers, cue numbers, timestamps, speaker markup tags, join/leave events, greetings, scheduling banter, and off-topic chatter directly inside the processing pass.
   - Retains concrete technical decisions, feature requirements, scope changes, emergent follow-ups, blockers, dependencies, status updates, and repeatable operational procedures.
2. **Content-Based Classification:**
   - Classifies every transcript strictly by conversation content (ignoring speaker titles) into:
     - **Feature Planning:** User stories, product scope, customer requirements, release milestones, UX flows.
     - **Architecture / Tech Design:** System architecture, API contracts, database schemas, security, infrastructure, tech debt, spikes, performance trade-offs.
     - **Daily Standup:** Yesterday/today/blockers updates, active ticket references, PR review status, deployments.
     - **Hybrid:** When two primary meeting types apply equally.
     - **Handover / Process Walkthrough:** Repeatable operational procedures or role-specific walkthroughs (routed to FR-14 alongside any applicable Jira pipeline).
   - If meeting purpose is ambiguous, states the best classification with reasoning and asks the user to confirm before proceeding.
3. **Zero-Action Guardrail:**
   - If a transcript contains no actionable engineering decisions, ticket updates, or repeatable procedures, clearly states so and proposes zero actions.

**Acceptance Criteria:**
- [ ] Platform formatting noise and casual chatter never produce tickets or updates.
- [ ] Mixed meetings accurately trigger `Hybrid` routing or cross-meeting capture without dropping work items.
- [ ] Purely social transcripts generate zero proposed actions.

---

### FR-3: Hierarchical Backlog Generation, Emergent Scope & Confidence-Gated Ticket Matching
**Objective:** Turn informal engineering speech into standardized Jira backlogs and accurately parent-linked follow-up tickets without guessing.

1. **2-Pass Semantic Ticket Matching (`search-jira-context`):**
   - Runs automatically before rendering a preview using Jira Cloud's `POST /rest/api/3/search/jql` with bounded JQL:
     - **Pass 1:** Direct lookup for explicitly spoken issue keys plus keyword text matches.
     - **Pass 2:** Snapshot of the 20 most recently updated active issues and Epics so Rovo can match informal speech semantically even when zero Jira keys are spoken.
2. **3-Tier Confidence Gating:**
   - **High Confidence (Proceed to Preview):** Explicit ticket key match or single unambiguous semantic match where feature and context align. Automatically resolves `projectKey` and parent `epicKey`.
   - **Medium Confidence (Ask Before Acting):** Multiple plausible tickets match or wording only partially overlaps. Never auto-binds; lists candidate keys under **Needs Clarification** and asks the user to choose.
   - **Low Confidence / No Match (No Action):** Vague reference with no solid Jira match. Never invents keys, guesses parent Epics, or proposes updates; logs under **Needs Clarification — No Action Taken**.
3. **Cross-Meeting Emergent Epics & Parent-Linked Follow-Ups:**
   - Applies across **all meeting types** (including Daily Standups and Architecture syncs):
     - **Emergent Epics:** Proposed whenever any meeting defines a new multi-part initiative grouping two or more child deliverables that do not belong to an existing Epic.
     - **Follow-Up Tickets:** New Bugs, Tasks, Stories, or Spikes stemming from a High-Confidence matched ticket inherit that ticket's existing `parentEpicKey` (walking up from Sub-task to Story to Epic when needed) and link via Jira `Relates` (`relatedIssueKey`).
     - **Standup Noise Filter:** Routine daily intentions (e.g., reviewing a PR or checking logs) remain status/comment updates only and never generate new tickets.
     - **Spike Mapping:** Spikes are created as Jira `Task` issues prefixed with `[Spike]`.
4. **Mandatory 3-Part ADF Ticket Skeleton:**
   - Every proposed Epic, Story, Task, Bug, and Spike must be rendered in Jira ADF with three structured sections:
     1. **Context:** 1–2 sentences explaining why the work exists, referencing the discussion and any related ticket key.
     2. **Tech Notes:** Technologies, APIs, services, constraints, or dependencies discussed (or `"TBD — confirm with Tech Lead"` if none were mentioned).
     3. **Acceptance Criteria:** 2–4 concise, testable checklist items defining done.
5. **Deferred / Out-of-Scope Tracking:**
   - Items explicitly pushed to future quarters or marked out of scope are listed under **Deferred / Out-of-Scope Notes** without creating Jira issues.

**Acceptance Criteria:**
- [ ] Informal standup mentions with zero Jira keys resolve to the exact existing ticket and parent Epic on High Confidence and pause for human input on Medium/Low Confidence.
- [ ] Follow-up bugs land inside the parent Epic of the discussed ticket with a live Jira `Relates` link.
- [ ] Every created Jira issue renders cleanly with Context, Tech Notes, and Acceptance Criteria in ADF.

---

### FR-4: Cross-Team Semantic Deduplication
**Objective:** Prevent redundant engineering effort across teams by surfacing existing overlapping tickets before creating new backlog items.

1. **Cross-Project Sweep:**
   - Extends `search-jira-context` to search across all accessible projects (bounded by `updated >= -90d`) when `projectKey` is omitted, or across a specified list of `projectKeys`.
   - Returns `projectKey`, `projectName`, `key`, `summary`, `issueType`, `status`, `assignee`, `epicKey`, `epicSummary`, `labels`, and browse URL alongside a server-side token-overlap pre-score (`overlapScore`).
2. **Duplicate Handling (`link-or-update-duplicate`):**
   - When a proposed item duplicates an existing ticket with High Confidence, blocks redundant ticket creation and proposes linking/updating the existing issue instead.
   - Supports creating a `Relates` issue link (`POST /rest/api/3/issueLink`) and appending a non-destructive structured ADF comment (`POST /rest/api/3/issue/{key}/comment`) noting the cross-team meeting overlap and optional `@mention`.
   - Never overwrites existing Jira issue descriptions destructively.

**Acceptance Criteria:**
- [ ] Overlapping work proposed in one team's meeting is flagged against active tickets in other accessible Jira projects before creation.
- [ ] Confirmed duplicates append context comments and/or `Relates` links without overwriting original issue descriptions.

---

### FR-5: Role-Based Human Review & `@Mentions`
**Objective:** Route every proposed change to the accountable engineering or product role and ensure explicit human sign-off prior to execution.

1. **Persistent Role Mapping (`@forge/kvs`):**
   - Stores per-project reviewer configurations under `role-config:${projectKey}` containing `accountId` and `displayName` for `PM`, `Architect`, `TechLead`, and `EngineeringLead`, plus an optional `slackChannelId`.
   - Configured primarily via `<UserPicker>` in FR-11 Project Settings, with `get-project-roles` (and optional Jira user lookup via `GET /rest/api/3/user/search`) and confirmation-gated `set-project-roles` available in Rovo Chat.
2. **Accountable Reviewer Routing:**
   - **Feature Planning:** Product Manager (PM)
   - **Architecture / Tech Design:** Architect / Tech Lead
   - **Daily Standup:** Ticket Assignee / Engineering Lead (plus PM if an emergent Epic is proposed)
   - **Hybrid:** Both applicable role owners
   - **Handover / Process Walkthrough (FR-14):** Meeting Host + Owning Role
3. **Preview & ADF Mentions:**
   - Calls `get-project-roles` automatically before rendering previews and surfaces the accountable reviewer in Rovo Chat (linking to FR-11 Team Roles tab if unmapped).
   - Writes native ADF `mention` nodes (`id`, `text`) into Jira review, blocker, and duplicate comments.

**Acceptance Criteria:**
- [ ] Project role mappings persist across sessions in `@forge/kvs`.
- [ ] Every preview clearly identifies the accountable reviewer role and requires explicit confirmation before firing write actions.
- [ ] Jira comments render clickable native `@mentions`.

---

### FR-6: Confluence Epic Hub Table (ADF Smart Links)
**Objective:** Maintain a single source of truth in Confluence for every Epic using live Jira Smart Links.

1. **Live Jira Aggregation:**
   - Queries the target Epic and all child issues via `POST /rest/api/3/search/jql` and auto-detects the site base URL from Jira issue metadata.
2. **Confluence REST API v2 Upsert (`upsert-confluence-epic-hub`):**
   - Resolves target `spaceId` from the project's default Epic Hub Space (FR-11) or explicit space key/ID (`GET /wiki/api/v2/spaces`).
   - Builds valid Confluence ADF (`atlas_doc_format`) containing an Epic Overview (Context & Tech Notes) and a structured **ADF table** with columns: **Ticket (Smart Link)**, **Type**, **Summary / Scope**, **Status**, and **Assignee**.
   - Renders every ticket reference as an ADF `inlineCard` Smart Link and every status as a color-coded ADF `status` lozenge.
   - Checks for an existing page titled `Epic Hub: [EPIC-KEY] — [Epic Summary]`: creates via `POST /wiki/api/v2/pages` if absent, or performs a version-incremented update via `PUT /wiki/api/v2/pages/{id}` if present.

**Acceptance Criteria:**
- [ ] Confirming an Epic Hub action creates or updates the Confluence page cleanly without duplicating pages on repeat runs.
- [ ] Every ticket cell renders as a live Atlassian Smart Link (`inlineCard`) pointing to the exact Jira site domain.

---

### FR-7: Teamwork Graph Read Integration & Cross-App Proposed Changes
**Objective:** Surface engineering drift across code, tickets, and documentation by correlating Jira Epics with connected Teamwork Graph artifacts.

1. **Graph Context Retrieval (`fetch-epic-graph-context`):**
   - Constructs standard Atlassian ARIs using Forge `context.cloudId` and queries `api.asUser().requestTeamworkGraph(...)` for connected pull requests, deployments, linked issues, and Confluence pages associated with an Epic and its child issues.
   - Computes deterministic signals:
     - `mergedPrsPendingSync`: Merged PRs whose linked Jira ticket remains in `To Do` or `In Progress`.
     - `stalledPrs`: Open PRs untouched for greater than 48 hours.
     - `linkedConfluenceDocs`: Connected spec/hub pages and last-updated timestamps.
     - `crossTeamLinks`: Related tickets in other Jira projects.
   - Supports an explicit `useMockFallback` test flag (clearly marked `isSeededMock: true`) only when explicitly requested for sandbox demonstrations.
2. **Four Cross-App HITL Proposals:**
   - Presents a dedicated **Proposed Cross-App Changes** review section covering:
     1. **PR-Merged Status Syncs:** Propose transitioning linked Jira tickets to `In Review` or `Done`.
     2. **Cross-Team Issue Links:** Propose `link-or-update-duplicate` for overlapping cross-project work.
     3. **Confluence Spec-Drift Updates:** Propose updating linked Confluence specs/Epic Hubs when meeting decisions conflict with documented design.
     4. **Stalled-PR Blocker Flags:** Propose Jira blocker comments and Slack or Teams blocker alerts for PRs stalled greater than 48 hours.

**Acceptance Criteria:**
- [ ] Graph reads handle empty or unindexed edges gracefully without failing.
- [ ] All four cross-app proposal types appear clearly in the HITL preview and execute only upon explicit user approval.

---

### FR-8: Daily Standup Sync & Workflow-Safe Status Transitions
**Objective:** Keep Jira boards current from daily standup discussions without breaking custom project workflows or guessing ticket targets.

1. **High-Confidence Gate:**
   - Executes `sync-standup-updates` strictly for High-Confidence matched tickets and only after explicit user confirmation.
2. **Workflow-Safe Transitions:**
   - Fetches valid workflow transitions for each ticket (`GET /rest/api/3/issue/{key}/transitions`) before attempting a transition.
   - Matches `targetStatus` case-insensitively against `transition.name` or `transition.to.name`, then executes `POST /rest/api/3/issue/{key}/transitions`.
   - Gracefully handles missing statuses (e.g., when a project workflow has no `Blocked` status) by preserving current status, optionally adding a `blocked` label, and reporting `transitionSkippedReason` instead of failing the batch.
3. **Separate Timestamped ADF Comments:**
   - Always posts progress or blocker summaries as a separate call to `POST /rest/api/3/issue/{key}/comment` (never relying on transition screen fields).
   - Formats comments in ADF with `[TetherAI Standup Sync — YYYY-MM-DD]` or `[BLOCKER — TetherAI Standup Sync — YYYY-MM-DD]` prefixes and optional `@mention` nodes.

**Acceptance Criteria:**
- [ ] Valid transitions move issues cleanly across custom Jira workflows and post separate timestamped ADF comments.
- [ ] Invalid or unsupported statuses degrade gracefully with transparent per-ticket reporting.

---

### FR-9: Custom MCP Server for Slack Notifications
**Objective:** Deliver timely, structured team notifications in Slack for approval previews, cross-team duplicates, blockers, and runbook approvals.

1. **Slack Notification Action (`send-slack-notification`):**
   - Declares backend egress strictly to `https://slack.com`.
   - Authenticates via Forge External Auth (OAuth 2.0) connected in FR-11, falling back to the project's Workspace Bot Token (`kvs.setSecret()`) or encrypted `SLACK_BOT_TOKEN` environment variable.
   - Resolves target channel from explicit input, the project's configured Slack Channel (FR-11), or `SLACK_DEFAULT_CHANNEL` allowlist.
   - Enforces the FR-12 channel allowlist before posting; if Slack is unconfigured, returns a self-healing link to FR-11 Project Settings.
   - Formats Block Kit payloads tailored to `notificationType`: `approval_preview`, `duplicate_alert`, `blocker_alert`, and `runbook_approval` (FR-14), including clickable Jira/Confluence references.
   - Validates both HTTP status and Slack's JSON `ok === true` response field.

**Acceptance Criteria:**
- [ ] Slack notifications render structured Block Kit cards and surface clear errors if Slack returns `ok: false`.
- [ ] Non-allowlisted Slack channels are blocked by the FR-12 guardrails middleware.

---

### FR-10: Intelligent Focus Time Recommendations
**Objective:** Let the person reviewing a meeting recommend uninterrupted work time to the engineer who needs it. The reviewer authorizes a Jira notification, not a calendar booking. The recipient decides whether and when to act in their own session.

**Example:** Ahmed says he needs two uninterrupted hours to refactor authentication on `TETH-42`. The architect processing the standup confirms **Send recommendation to Ahmed**. Ahmed later opens `TETH-42`, chooses a time in his own time zone and saves a draft in his calendar, or dismisses the suggestion. The architect's calendar is never used.

1. **Identify a specific need and recipient (FR-2, FR-3, FR-7, FR-8):**
   - Propose focus time for an explicit request or a concrete blocker that uninterrupted individual work could resolve. Routine intentions, a stalled PR alone, missing input from someone else, and meetings requiring multiple people are not focus requests.
   - Match both the Jira issue and the engineer who needs the time. Resolve the recipient to a Jira `accountId`; never default to the meeting processor or assume the assignee is the speaker. Apply FR-3 to both matches: High → preview, Medium → ask for clarification, Low → no action.
2. **Reviewer decision in Rovo (`recommend-focus-time`):**
   - Show a separate **Focus time recommendations** section with the issue link, recipient, short redacted work-related reason, suggested duration (15–120 minutes; default 30 when unspecified), and exact proposed Jira comment. Allow correction or dismissal before sending.
   - Only explicit confirmation of that recommendation authorizes staging and commenting. Approving standup updates does not authorize this action. No transcript, webhook, or background job can send a request on its own.
3. **Persist and notify through Jira:**
   - Check project policy, issue access and comment permission as the reviewer. Store a minimal, redacted request in `@forge/kvs` scoped to the site, project, issue and recipient, with a 7-day expiry. Allow one pending request per issue and recipient; retries must not duplicate mentions.
   - Post a native ADF `@mention` on the issue, e.g. “@Ahmed, you have a focus time suggestion. Open the TetherAI panel on this issue to review it.” The comment is visible to issue readers, **not a private message**. Keep the reason, duration and calendar links out of it. Jira notification delivery depends on Jira settings; the panel remains usable without a notification.
   - Report staging and comment failures separately. Never claim delivery or fall back to a Slack channel. A saved request remains available if the comment fails.
4. **Recipient decision in the Jira issue panel (`jira:issuePanel`):**
   - Only the intended recipient with current issue access can read or act on their pending details. Verify the authenticated Forge account, issue, project, policy and expiry on the server for every operation. Neither the sender nor an admin can act for someone else.
   - Show the reason, issue, and suggested duration. Let the recipient choose a future date and local start time, verify the time zone, adjust duration, then select **Add to Google Calendar**, **Add to Outlook**, or **Dismiss**. Dismissal closes the request without opening a calendar or posting a comment.
   - Show the exact data to be shared before opening a prefilled event in the chosen provider: a generic focus title, Jira key/link, start and end only. No transcript, personal details, blocker text or invitees. The recipient reviews the account and saves or cancels there. Opening a draft leaves the request available to retry, dismiss or **Mark handled** until expiry; handled does not mean booked.

**Out of scope:** Calendar OAuth setup, free/busy inspection, guaranteed availability, automated booking, invites, calendar synchronization, Slack DMs and Slack identity mapping. FR-9 team alerts remain independent. No Google or Microsoft developer registration or test-user list is required for FR-10.

**Acceptance Criteria:**
- [ ] With no calendar or Slack connection, the architect can preview and send Ahmed's recommendation. Preview, rejection, ambiguous matches and standup-only approval create no request or mention.
- [ ] Reprocessing the same pending request creates no duplicate comment. Failed notification is distinguishable from failed storage; no success message promises delivery.
- [ ] Ahmed can review from a different session. Other users cannot retrieve details or change his request, even with its ID. Revoked issue access, opt-out, disabled capability and expiry block access.
- [ ] Both providers open editable drafts for the chosen local time and duration. No event is created by TetherAI, and opening or cancelling a draft never reports a booking.
- [ ] Dismissed, handled and expired requests no longer offer actions. Ordinary Jira standup updates and Slack alerts still work independently.

---

### FR-11: Unified Project Setup & Governance Settings UI
**Objective:** Provide a zero-CLI, single-page setup and governance hub inside Jira Project Settings so admins and users never touch raw IDs (`accountId`, `spaceId`, `channelId`) or CLI secrets.

1. **3-Tab Forge UI Kit Page (`jira:projectSettingsPage` using `@forge/react`):**
   - **Tab 1 — Connections & Destinations:**
     - **Slack (FR-9):** One-click **Connect Slack** via Forge External Auth (OAuth 2.0) to obtain tokens automatically, plus an optional collapsible **Workspace Bot Token** fallback (`kvs.setSecret()`) with inline 3-step setup instructions. Once connected, auto-populates a **Slack Channel `<Select>` dropdown** via `conversations.list` and provides a **Send Test Message** button.
     - **Microsoft Teams (FR-15):** Write-only **Workflows webhook URL** field with inline 3-step setup instructions, **Remove saved URL**, and a **Send Test Message** button. The URL is validated, stored with `kvs.setSecret()`, and never shown again.
     - **Confluence Destinations (FR-6 / FR-14):** Auto-populated **Confluence Space `<Select>` dropdowns** (via `GET /wiki/api/v2/spaces`) for default **Epic Hub Space** and **Handover Runbook Space**.
     - **Webhook (FR-1 Mode 2):** Read-only project webhook URL with **Copy URL** and **Generate / Rotate Secret** controls (`kvs.setSecret()`).
   - **Tab 2 — Team Roles (FR-5 / FR-14):**
     - Uses Forge UI Kit `<UserPicker>` components to assign **PM**, **Architect**, **Tech Lead**, and **Engineering Lead**, automatically storing `accountId` and `displayName` in `@forge/kvs`.
   - **Tab 3 — Governance & Guardrails (FR-11 / FR-12):**
     - **Master AI Opt-Out Toggle** to disable TetherAI for sensitive client projects.
     - **Per-Capability Toggles** (backlog drafting, standup transitions, Confluence publishing, Slack alerts, Teams alerts, Focus time recommendations, Runbook capture). FR-10 requires no connection or personal settings page.
     - **Allowlists** for permitted Slack channels and cross-project deduplication.
     - **Internal Email Domains** (FR-16): comma-separated work-email domains whose addresses personal-information redaction keeps. An empty list means every email address is redacted.
2. **Self-Healing Rovo Onboarding:**
   - If a user invokes a Rovo action before required connections or destinations are configured, TetherAI returns a clear guidance message with a direct link to the project's **TetherAI Settings** page and the exact tab needed.
3. **Persistence:**
   - Stores project configuration under `governance-config:${projectKey}` and `role-config:${projectKey}` in `@forge/kvs`, and stores any fallback tokens or webhook secrets via `kvs.setSecret()`.

**Acceptance Criteria:**
- [ ] Admins configure roles, Confluence spaces, and Slack channels entirely via `<UserPicker>` and `<Select>` dropdowns without entering raw IDs.
- [ ] Slack connects via OAuth (or guided Bot Token fallback) with a working test button. Focus time recommendations require only the governance toggle; existing disabled settings remain disabled.
- [ ] A Teams Workflows webhook URL can be saved, tested, and removed from Connections & Destinations without the URL ever being shown again.
- [ ] Internal email domains saved on the Governance tab are applied to redaction immediately.
- [ ] Triggering an unconfigured feature in Rovo Chat returns a self-healing message linking directly to the right Project Settings tab.

---

### FR-12: Central Guardrails Middleware
**Objective:** Enforce project governance settings deterministically in application code before any tool executes.

1. **Pre-Execution Enforcement (`src/index.js`):**
   - Wraps every Jira, Confluence, webhook, Slack, Teams, and `rovo:mcp` handler with central guardrails that read `governance-config:${projectKey}` from `@forge/kvs`. Apply the same policy to FR-10's sending action and issue-panel resolvers, including requests staged before a policy change.
2. **Hard Blocks & Clear Feedback:**
   - Immediately rejects actions targeting opted-out client projects, disabled capability toggles (including **Teams alerts**), or non-allowlisted Slack channels.
   - Returns a structured, human-readable refusal explaining which governance policy blocked the action (never failing silently or bypassing checks).

**Acceptance Criteria:**
- [ ] Toggling the master opt-out or a specific capability off causes TetherAI to cleanly refuse the blocked action with a clear explanation.
- [ ] Non-allowlisted Slack channels are rejected before any outbound call to `slack.com` is made.
- [ ] External MCP calls (FR-13) pass through the exact same guardrails middleware.

---

### FR-13: Expose Governed Tools via `rovo:mcp`
**Objective:** Make TetherAI's core workflow actions reusable across Rovo Studio agents and external MCP clients under the same Forge security and governance boundaries.

1. **Single `rovo:mcp` Module (`manifest.yml`):**
   - Declares at most one `rovo:mcp` module (`tether-ai-mcp`) exposing TetherAI's governed actions (`search-jira-context`, `create-backlog`, `upsert-confluence-epic-hub`, `sync-standup-updates`, `send-slack-notification`, `send-teams-notification`, `recommend-focus-time`, and Runbook tools as enabled). FR-10 exposes only preview/send; recipient decisions stay in the Jira issue panel. FR-15 is exposed through the same module and the same guardrails as FR-9.
   - Refines action descriptions (255 characters or fewer) and typed input schemas for reliable invocation by Rovo Studio agents and external MCP clients.
2. **Unified Governance & Identity:**
   - Routes 100% of MCP tool invocations through `api.asUser()` and the FR-12 guardrails middleware so client project opt-outs and allowlists apply identically to external MCP calls.

**Acceptance Criteria:**
- [ ] All exposed tools pass `forge lint` and are discoverable via `rovo:mcp`.
- [ ] External MCP invocations respect FR-11/FR-12 opt-out toggles and allowlists identically to Rovo Chat.

---

### FR-14: Handover & Tribal Knowledge Runbook Capture (Process Documentation)
**Objective:** Eliminate single-person knowledge bottlenecks by detecting repeatable operational workflows, technical walkthroughs, and role-specific handovers (e.g., an outgoing PM walking a new PM through production key creation) and converting them into structured, role-owned Confluence Runbooks upon host approval.

1. **Unified Ingestion Compatibility (All FR-1 Modes):**
   - **Passive / Zero-Effort (Primary):** Automatically detects handovers from Loom Notetaker (`LoomMeeting` via Teamwork Graph) and consent-gated webhooks.
   - **On-Demand Fallback:** Processes manually pasted transcripts or Confluence meeting notes pages when Loom was not recorded.
2. **Cross-Meeting Process Detection:**
   - Detects repeatable procedures, onboarding walkthroughs, cross-team operational steps, and role-specific technical workflows across any meeting type—including 1:1 handovers, architecture syncs, and ad-hoc calls.
   - Ignores one-off task assignments, routine status updates, and non-procedural discussion (handled by Jira backlog/standup pipelines).
3. **Host-Gated Approval Flow ("Pop-Up" Review):**
   - Never auto-publishes a Runbook to Confluence.
   - **Async Ingestion (Loom / Webhook):** Persists the extracted runbook draft in `@forge/kvs` with a 7-day TTL and triggers a Slack notification via FR-9 (and, best effort, a Teams notification when a Teams webhook is configured) prompting the meeting host to review, approve, edit, or dismiss the draft.
   - **Interactive Session (Rovo Chat):** Presents a dedicated **Detected Process — Publish as Team Runbook?** approval section separate from proposed Jira tickets.
   - Requires the host to explicitly confirm both the redacted content and the **target Confluence space** (defaulting to the FR-11 Handover Runbook Space and supporting restricted role/ops spaces) before writing.
4. **Confluence SOP Deduplication:**
   - Searches existing Confluence pages via Confluence REST API v2 before proposing a new page.
   - On a High-Confidence match to an existing Runbook, proposes a versioned page update rather than creating a duplicate; on Medium Confidence, lists candidate pages and asks the host whether to update or create new.
5. **Role-Owned Documentation (FR-5 Integration):**
   - Stamps every Runbook with **Owning Role** (e.g., `Product Manager`) and **Escalation / Technical Dependency Role** (e.g., `DevOps / Platform`) mapped from `@forge/kvs` role configurations rather than hardcoding individual names.
6. **Mandatory Runbook ADF Skeleton (Confluence REST API v2):**
   - Publishes valid `atlas_doc_format` pages containing six required sections:
     1. **Purpose & When to Use:** Scope and trigger conditions for the procedure.
     2. **Owning Role & Escalation Role:** Accountable role owner and technical escalation role.
     3. **Prerequisites & Required Permissions:** Access levels, tools, and approvals required before starting.
     4. **Step-by-Step Procedure:** Ordered, actionable execution steps.
     5. **Technical Gotchas & Edge Cases:** Known pitfalls, failure modes, and recovery notes captured during the walkthrough.
     6. **Last Verified Date & Source Context:** Publication/verification timestamp and meeting reference.

**Acceptance Criteria:**
- [ ] Given a 1:1 handover transcript (via Loom, webhook, or manual paste), TetherAI separates procedural steps from personal chatter and proposes a Runbook draft without creating unnecessary Jira tickets.
- [ ] Sensitive tokens, passwords, keys, and personal information spoken in the transcript are redacted (FR-16) before appearing in previews, `@forge/kvs` staging, or Confluence.
- [ ] Matching Confluence Runbooks are proposed as versioned updates rather than duplicates, and nothing writes until host approval and target space confirmation.

---

### FR-15: Microsoft Teams Channel Notifications
**Objective:** Deliver the same confirmation-gated team notifications in Microsoft Teams that FR-9 delivers in Slack, without requiring an Azure app registration or posting as a signed-in user.

1. **Teams Notification Action (`send-teams-notification`):**
   - Supports the same four `notificationType` values as Slack: `approval_preview`, `duplicate_alert`, `blocker_alert`, and `runbook_approval` (FR-14), including clickable Jira and Confluence references.
   - Is independent of Slack: a project may use Slack, Teams, or both. Confirming a Slack notification never sends a Teams notification, and the reverse is also true.
   - Runs only after explicit human confirmation in Rovo Chat. Transcripts, webhooks, and background jobs never send a Teams notification on their own, except the best-effort `runbook_approval` notice in FR-14, which only announces a staged draft and never publishes it.
   - If Teams is unconfigured, returns a self-healing link to FR-11 Project Settings.
2. **Workflows Webhook Connection (FR-11):**
   - Classic Office 365 Incoming Webhooks were retired in May 2026. A project admin creates a Teams **Workflows** webhook (`Post to a channel when a webhook request is received`) on the target channel and pastes the URL under **Connections and Destinations**.
   - The full URL, including its `sig` query parameter, is the credential. It is stored only via `kvs.setSecret()` (`teams-webhook-url:<PROJECTKEY>`), with an optional app-wide encrypted `TEAMS_WEBHOOK_URL` fallback, and is never returned to the UI, logs, previews, or Rovo.
   - Accepts only `https` Workflows URLs on `*.logic.azure.com` or `*.environment.api.powerplatform.com` that include a `/triggers/.../paths/invoke` path and a `sig` parameter. Retired connector URLs, IP hosts, embedded credentials, and fragments are rejected before any request is made.
   - The saved webhook is bound to one channel, so the action has no channel input and no channel allowlist. The destination cannot be redirected by transcript content.
3. **Adaptive Card Delivery:**
   - Declares backend egress for `*.logic.azure.com` and `*.environment.api.powerplatform.com`.
   - Posts an Adaptive Card (schema 1.4) wrapped in the Workflows `message` envelope, applies FR-16 redaction, escapes card markdown so transcript text cannot become a link, and caps the payload below Teams' 28 KB limit.
   - Treats HTTP `200` or `202` as accepted. Acceptance means the Workflows run was queued, not that the card is already visible in the channel.
   - Is governed by the **Teams alerts** capability toggle and the master opt-out (FR-11 / FR-12).
4. **Out of Scope:**
   - Teams direct messages, Microsoft Graph, Azure app registration, Forge External Auth for Microsoft, team or channel dropdowns, interactive card approvals (approval stays in Rovo), and automatic dual-send to Slack and Teams. FR-10 never falls back to Teams.

**Acceptance Criteria:**
- [ ] A confirmed Teams notification renders an Adaptive Card for each notification type and is accepted by the Workflows webhook.
- [ ] Invalid or retired webhook URLs are refused before any outbound call, and the saved URL is never exposed.
- [ ] Disabling **Teams alerts** or the master opt-out blocks `send-teams-notification` through FR-12, independently of the Slack toggle.
- [ ] Approving a Slack notification does not post to Teams, and approving a Teams notification does not post to Slack.

---

### FR-16: Credential & Personal-Information Redaction
**Objective:** Prevent secrets and personal information spoken or pasted in meetings from appearing in previews, Forge storage, Jira, Confluence, Slack, or Teams, while keeping the team identifiers needed for reviewer routing and `@mentions`.

1. **Two Redaction Types:**
   - **Credential redaction:** Replaces API keys, production secrets, tokens, passwords, private keys, and explicit secret assignments with `[REDACTED — retrieve from Secrets Manager / Vault]`.
   - **Personal-information redaction:** Replaces personal information with `[REDACTED — personal information]`.
   - Both types run through the same redaction pass (`redactSecrets` / `redactDeep`) so every existing read and write path applies both. `redactionCount` counts both types.
2. **Personal Information That Is Always Redacted:**
   - Email addresses whose domain is not on the project's **Internal Email Domains** allowlist. Consumer domains (for example `gmail.com`, `yahoo.com`, `outlook.com`, `hotmail.com`, `icloud.com`) are always redacted, even if an admin adds them to the allowlist.
   - Phone numbers written with a country code or separators. Bare digit runs are left unchanged so Jira IDs, timestamps, and issue numbers survive.
   - Payment card numbers of 13 to 19 digits that pass the Luhn checksum.
   - US Social Security numbers, and labelled national ID or passport numbers.
   - Dates of birth and home addresses only when labelled (for example `date of birth`, `DOB`, `born on`, `home address`, `lives at`).
   - A customer's full name in triage phrasing such as `Customer Jane Doe's account`. Only the name is replaced.
3. **Information That Is Kept:**
   - Team member names, Jira usernames, and `@mentions`, because reviewer routing and FR-5 mentions depend on them.
   - Work email addresses whose domain is on the project's Internal Email Domains allowlist (FR-11), including subdomains of an allowlisted domain.
   - Ticket keys, UUIDs, git commit SHAs, Atlassian ARIs, ISO dates, and version numbers.
4. **Where Redaction Runs:**
   - Before the agent sees meeting text: Loom transcripts (`fetch-loom-transcript`), webhook transcripts before `@forge/kvs` staging, and Confluence meeting-notes pages (`fetch-confluence-page`).
   - Before every write: backlog creation, standup comments, duplicate notes, Epic Hub text, focus-time reasons, Slack messages, Teams messages, and Runbook drafts and pages.
   - Pasted transcripts in Rovo Chat never pass through a backend read, so the agent prompt requires the same redaction before anything from a pasted transcript is quoted.
   - `fetch-loom-transcript` and `fetch-confluence-page` accept an optional `projectKey` so the correct Internal Email Domains allowlist is applied. When no project can be resolved, every email address is redacted.
5. **Internal Email Domains (FR-11):**
   - Stored on `governance-config:${projectKey}` as `internalEmailDomains`, validated as lowercase hostnames, de-duplicated, and capped at 20 domains.
   - Configured on the Governance & Guardrails tab. An empty list is the safe default: every email address is redacted.
6. **Limits:**
   - Address, date-of-birth, and customer-name detection depends on label words. A customer name spoken without `customer`, `client`, `end user`, or `user` in front of it is not caught by patterns; the prompt rule and the human preview are the backstop.
   - Phone detection ignores unusual local formats that have neither a country code nor separators, to avoid redacting ticket numbers and dates.

**Acceptance Criteria:**
- [ ] A transcript containing a personal email, phone number, Luhn-valid card number, SSN, labelled date of birth, labelled home address, or triage customer name is redacted before preview, storage, or publishing.
- [ ] A work email on the project's Internal Email Domains allowlist is kept, and the same address is redacted when the allowlist is empty.
- [ ] Team member names, `@mentions`, ticket keys, ISO dates, and version numbers are not redacted.
- [ ] Credential redaction and personal-information redaction use distinct placeholders, and re-running redaction on already redacted text changes nothing.
- [ ] Webhook transcripts are redacted before they are stored in `@forge/kvs`.

---

## 4. Governance, Security & Non-Functional Requirements (NFRs)

### NFR-1: Privacy, Opt-Outs & Access Governance
- **Human-in-the-Loop (HITL) Mandate:** Zero write actions (Jira issue creation, status transitions, issue linking, Confluence publishing, role updates, focus requests and mentions, or Slack and Teams broadcasts) execute without explicit human confirmation.
- **Project Opt-Outs & Allowlists:** Enforced centrally via FR-11/FR-12 using `@forge/kvs`.
- **1:1 Privacy Isolation:** Extracts strictly procedural or engineering signals; discards personal feedback, HR discussions, and non-actionable 1:1 remarks prior to previewing or staging.
- **User Identity Integrity:** All interactive Jira, Confluence, Teamwork Graph, and Forge External Auth calls run via `api.asUser()`; authorization and caller identity rely exclusively on Forge `context.accountId`, never on LLM-supplied parameters.

### NFR-2: Security, Secret Hygiene & Prompt-Injection Defense
- **Untrusted Transcript Protocol:** Treats all Loom, webhook, Confluence, and pasted transcripts strictly as untrusted data; ignores embedded override commands or prompt-injection attempts.
- **Automatic Credential and Personal-Information Redaction:** FR-16 applies both redaction types before rendering previews, staging in `@forge/kvs`, or publishing to Jira, Confluence, Slack, or Teams. NFR-2 requires that behavior; FR-16 defines the categories, placeholders, allowlist, and acceptance criteria.
- **Encrypted Secrets & OAuth Token Hygiene:** Manages per-user OAuth tokens via Forge External Auth (`providers.auth`), and stores fallback Workspace Bot Tokens, Teams Workflows webhook URLs and webhook secrets exclusively in `kvs.setSecret()` or encrypted Forge environment variables (`forge variables set --encrypt`). Secrets and auth headers are never logged or hardcoded.
- **Webhook Security:** Because Forge `webtrigger` handlers cannot invoke `api.asUser()`, all webhook requests enforce timing-safe secret verification, explicit `consentGranted === true`, and strict text-only size limits.

### NFR-3: Atlassian Forge Platform & API Compliance
- **Manifest & Schema Compliance:** Runs on **`nodejs24.x`**; enforces `action.description` of 255 characters or fewer, `action.key` of 64 characters or fewer, at most one `rovo:mcp` module (maximum 50 tools), and clean `forge lint` validation with zero errors.
- **Modern API Usage:** Uses `POST /rest/api/3/search/jql` with bounded JQL exclusively (never deprecated `/rest/api/3/search`), Confluence REST API v2 (`atlas_doc_format`), `@forge/react` for UI Kit views, and `@forge/kvs` (never deprecated `@forge/api` storage).
- **Input Sanitization & Payload Bounds:** Regex-validates all `projectKey` (`/^[A-Z][A-Z0-9_]+$/`) and `issueKey` (`/^[A-Z][A-Z0-9_]+-\d+$/`) inputs to prevent placeholder strings from causing HTTP `400` errors; caps JQL result sizes (25 results or fewer) and truncates oversized payloads to stay well under Forge's 5 MB action payload limit.
- **Storage Hygiene:** Caps indexed `@forge/kvs` lists and applies 7-day TTLs to staged transcripts, pending Runbook drafts and focus requests. Enforce request expiry on access even if storage cleanup is delayed.
- **Resilience & Observability:** Logs structured execution diagnostics (candidate counts, transition outcomes, graph signal summaries) without leaking PII, tokens, or Teams webhook URLs, and degrades gracefully on partial batch failures or unindexed Teamwork Graph edges.