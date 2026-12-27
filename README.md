# AI Content Ops Engine (5-Workflow n8n Pipeline with Human Approval)

A deterministic, five-workflow n8n content operations pipeline built by **Husseini** for agencies, founders, and marketing teams. It turns weekly AI news into topic ideas, repurposes briefs into multi-channel drafts, pauses for human approval before logging anything, sends a daily posting brief, and delivers a weekly queue health report.

## Why Deterministic Pipeline Over Autonomous Agents?

Every stage follows a predictable path with explicit gates, structured outputs, and human sign-off before content enters the publishing queue. Teams get consistent brand formatting without runaway loops or unapproved posts slipping into the calendar.

## Pipeline Architecture

- Automated Industry News Digest (weekly topic ideas via RSS + Gemini)
- Paste chosen topic into AI Content & Social Media Repurposer intake form
- Human-in-the-Loop Approvals (Approve / Decline gate; skips Airtable when record_id is empty)
  - Approved: Insert row into Content Calender AI
  - Declined: HTML rejection notice via Gmail
- Content Calendar Daily Digest (daily 9:00 AM posting brief; marks Status = Sent & SentAt)
- Weekly Content KPI Reporter (Sunday 10:00 AM queue metrics & low-queue alert if < 3 queued)

## Workflow Inventory

| # | File | Workflow | Trigger / Schedule | Core Role |
|---|---|---|---|---|
| 01 | `01-automated-industry-news-digest.json` | Automated Industry News Digest | Weekly schedule | Fetches The Verge AI RSS feed, filters the last 7 days (HTML stripped, deduplicated, capped at 8 stories), gates on fresh stories, summarizes headlines, and emails 3 ready-to-paste topics using Basic LLM Chain + Gemini. |
| 02 | `02-ai-content-social-media-repurposer.json` | AI Content & Social Media Repurposer | Form submission | Generates LinkedIn, Instagram, X/Twitter, and newsletter drafts, builds the approval payload (`Prepare Approval Payload`), calls the approval sub-workflow, checks `approved` as a Boolean (`Draft Approved?`), and either logs the pack or emails a rejection notice. |
| 03 | `03-human-in-the-loop-approvals.json` | Human-in-the-Loop Approvals | Sub-workflow call | Shared approval gate. Checks `record_id` Is Not Empty on both `Approved?` true and false branches so content drafts (empty `record_id`) bypass Airtable updates while lead workflows still update Airtable. |
| 04 | `04-content-calendar-daily-digest.json` | Content Calendar Daily Digest | Daily at 9:00 AM (`Africa/Cairo`) | Pulls 1 queued pack (`Status` not equal to `Sent` or empty), verifies a brand exists (`Has Queued Pack?`), sends an HTML posting brief via Gmail, and updates `Status` to `Sent` plus `SentAt` without modifying content columns. |
| 05 | `05-weekly-content-kpi-reporter.json` | Weekly Content KPI Reporter | Sunday at 10:00 AM (`Africa/Cairo`) | Reads all rows from `Content Calender AI`, computes total packs, all-time sent, sent in the last 7 days, queued count, queued brand names, and triggers a low-queue warning when fewer than 3 packs remain queued. |

## Data Table Schema: `Content Calender AI`

Create a built-in n8n Data Table named `Content Calender AI` (note the `e` spelling in `Calender`) with these 8 String columns:

| Column | Purpose |
|---|---|
| `Brand` | Brand or product name from the intake form |
| `LinkedInPost` | Generated LinkedIn post draft |
| `InstagramCaption` | Generated Instagram caption draft |
| `TwitterThread` | Generated X/Twitter thread draft |
| `NewsletterSubject` | Generated newsletter subject line |
| `NewsletterBody` | Generated newsletter body copy |
| `Status` | Queue state (`Sent` after daily digest dispatch) |
| `SentAt` | ISO timestamp in `Africa/Cairo` set when dispatched |

## Production Guardrails

- **Clean outbound emails:** `Append n8n Attribution` is disabled on all outbound Gmail nodes.
- **Shared error handling:** All five workflows are configured to route runtime failures to Global Error Alert Handler (re-link to your own error workflow after import).
- **Timezone consistency:** Schedules and `SentAt` timestamps use `Africa/Cairo`.
- **Dual-use approval gate:** Content drafts pass an empty `record_id` to skip Airtable updates cleanly while keeping lead-approval branches intact.

## Setup Instructions

1. Create the `Content Calender AI` Data Table with the 8 columns listed above.
2. Import files `01` through `05` into n8n in numbered order.
3. Connect your own Gmail and Gemini credentials, and replace `YOUR_EMAIL_HERE` recipient placeholders.
4. Re-link `02-ai-content-social-media-repurposer.json` to your imported copy of `03-human-in-the-loop-approvals.json`.
5. Attach your shared Error Workflow in each workflow's settings, adjust the timezone if needed, and publish all five workflows.

## Credits

Built and maintained by **Husseini**.
