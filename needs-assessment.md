# Hermes Needs Assessment

Reviewed: December 27, 2026, noon America/Chicago; collection began 18:00 UTC.
Scope: general host/default profile, documentation-only edits. No production or schedule changes; protected operational content excluded from conclusions.

## Changes since previous check

Compared general configuration/resource sections of `54ea7ba:nightly-snapshot.md` (December 26 14:00 UTC) and `a7bec1d:nightly-snapshot.md` (December 27 14:00 UTC), yesterday's audit, and live state.

- No newly verified default-profile regression. Gateway, wiki, Honcho and Workspace returned HTTP 200; dashboard port 9119 remains connection-refused.
- Wiki rebuilt at 06:00 CST; research snapshot committed at 08:00 CST. Enabled default-profile cron jobs have last_status=ok. Yesterday's briefing completed at 12:04:25 CST, with no recorded delivery error; today's run cannot certify its own delivery.
- Hermes remains `v0.22.3+22552.ga6d60ed`; snapshot model/provider unchanged (`gpt-6.1-sol / openai-codex`). CLI advertises an update; no latest-version assertion or upgrade.
- Disk unchanged: 59% used, 39G available. Available RAM 6,906 MiB versus 6,911 MiB yesterday; swap unchanged at 440 MiB used. Point-in-time measurements do not establish a trend.
- Default database initial collection: 369 sessions / 7,888 messages versus 367 / 7,846 yesterday. Audit activity contributes to counts; growth is not proof of completed user work.
- Newly documented stale roadmap gap: `action-plan.md` still leaves initial push/nightly scheduling unchecked despite verified recurring snapshot commits and enabled sync. Do not treat those checkboxes as current tasks.

## Open gaps

### Dashboard unavailable

Port 9119 remains connection-refused. No restart or repair attempted.

### Inventory/source mismatch

- Default state.db initial collection: 369 sessions / 7,888 messages.
- Default skills tree: 178 SKILL.md files.
- Snapshot: 415 sessions / 172 skills, unchanged.
- Today's wiki: 222 sessions / 13,801 messages / 17 topics, unchanged.

Wiki artifact freshness and nonempty output are verified, not complete profile coverage. Align inventory definitions and generator sources. Mixed-profile snapshot cron content is not evidence of default-profile health.

### Uncommitted repository work

No commits today in Workspace, Honcho, ECC or installed Hermes before this audit. Workspace remains dirty and 18 commits behind its existing local origin/main tracking ref. Honcho retains a modified lockfile and untracked bootstrap/service/test/backup files; ECC retains a modified yarn.lock. Installed Hermes is clean. Other remotes not refreshed; unrelated changes not committed.

### Notion integration and stale task statuses

Hosted connector reports CONNECTION_EXPIRED. Existing authorized environment credential supports direct read-only Notion API access; no authorization changed.

Fully paginated search returned 2,134 visible objects, none edited since December 27 00:00 CST (06:00 UTC). Separate database search returned 11 databases. Fully paginated task/project queries returned 2 Task List rows and 8 project rows:

- Sales Team Agents and YouTube Upload Automation remain In Progress, last edited March 24, 2026 (API UTC date).
- Task List: (untitled) To Do; Take Fig on a walk In progress, last edited October 27, 2023.

These old labels do not establish current priorities. No Notion changes made. Priority/ownership decisions belong with main_agent.

### Maintenance backlog

- Founder-approved Hermes update assessment.
- Retention review: snapshot auto-prune false; retention 90 days. No cleanup performed.
- Local STT end-to-end voice-note testing remains unverified.
- Email triage remains intentionally disabled, not today's active failure.
- Prior skill proposals `8cce9f4b`, `4a5e421b`, `cfa0848a` carried forward without fresh approval-state verification. Today's daily-briefing evidence patch staged as `378947d6`, not installed.

## Verified work and coverage

- Wiki generation exit 0 and nonempty artifact verified in today's completed transcript; index.html 26,525 bytes, modified December 27 12:00:28 UTC.
- Same-day state.db timestamp query identified wiki regeneration and this audit only. No other completed conversational work found in default-profile scope; other profiles not reviewed.
- GitHub issues API returned zero open entries for marketingaipros/hermes, with no pagination link.
- Gateway and Tailscale active, zero failed systemd units, no warning-priority gateway journal entries since local midnight.

Material change: successful maintenance cycle, refreshed metrics and explicit stale-roadmap finding. Persistent dashboard, inventory, connector and dirty-repository gaps remain; no new feature delivery established.
