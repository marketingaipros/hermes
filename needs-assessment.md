# Hermes Needs Assessment

Reviewed: December 28, 2026, noon America/Chicago (18:00 UTC onward).
Scope: default-profile/general-host audit; documentation-only changes. Protected operational content excluded. No production, schedule, or Notion changes.

## Changes since previous check

Compared yesterday's audit and general sections of `a7bec1d:nightly-snapshot.md` (December 27 14:00 UTC) with `6765a23:nightly-snapshot.md` (December 28 14:00 UTC), plus live state.

- No newly verified general-runtime regression or new feature delivery. Version/model/configuration and snapshot inventory unchanged; snapshot cache increased from 937 MiB to 949 MiB.
- Wiki rebuilt at 06:00 CST and nightly research snapshot committed at 08:00 CST. Today's completed wiki transcript confirms 222 sessions / 13,801 messages / 17 topics and a verified nonempty artifact.
- Gateway, wiki, Honcho and Workspace returned HTTP 200. Dashboard port 9119 still refuses connections. Gateway and Tailscale active; zero failed systemd units; no gateway warning-priority entries since local midnight.
- Disk unchanged: 59% used, 39G available. Initial RAM available 6,899 MiB versus 6,906 MiB yesterday; swap unchanged at 440 MiB used. Point-in-time samples do not establish a trend.
- Default database collection: 371 sessions / 7,941 messages versus yesterday's 369 / 7,888. Audit activity contributes; counts are not completed-work evidence.
- Fully paginated Notion search: 2,134 visible objects, none edited today. Hosted connector still expired; existing authorized API credential supports read-only fallback.

## Open gaps

### Dashboard unavailable

Port 9119 remains connection-refused. No restart or repair attempted.

### Inventory/source mismatch

- Default state.db: 371 sessions / 7,941 messages at collection.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills.
- Today's wiki: 222 sessions / 13,801 messages / 17 topics, unchanged.

Fresh wiki output does not prove complete profile coverage. Align inventory definitions and generator sources; mixed-profile snapshot cron material is not default-profile health evidence.

### Uncommitted repository work

No commits today in Workspace, Honcho, ECC or installed Hermes before this audit. Workspace remains dirty and 18 commits behind its existing local origin/main tracking ref (not refreshed). Honcho retains modified uv.lock and untracked bootstrap/service/test/backup files; ECC retains modified yarn.lock. Installed Hermes clean. Unrelated changes not committed.

### Notion integration and stale task statuses

Hosted connector returned CONNECTION_EXPIRED. Existing authorized environment credential used for read-only API fallback, with no authorization changes. Search fully paginated; separate database search returned 11 databases. Task/project queries returned 2 Task List rows and 8 project rows:

- Sales Team Agents and YouTube Upload Automation: In Progress, last edited March 24, 2026 (API UTC date).
- Task List: (untitled) To Do; Take Fig on a walk In progress; both last edited October 27, 2023.

These stale labels do not establish current priorities. No Notion writes. Priority/ownership decisions belong with main_agent.

### Maintenance backlog

- Founder-approved Hermes update assessment; installed snapshot still v0.22.3+22552.ga6d60ed. CLI update advertisement does not establish upstream latest.
- Retention review: snapshot auto-prune false, retention 90 days; no cleanup.
- Local STT end-to-end voice-note testing remains unverified.
- Email triage intentionally disabled, not today's active failure.
- Historical action-plan initial-push/nightly-scheduling checkboxes conflict with verified automation; not current pending tasks.
- Earlier skill proposals remain unverified; do not assume staged proposals are installed.

## Coverage and outcome

Same-day timestamp query of default state.db found today's wiki regeneration and current audit only. General-purpose repository discovery found today's research snapshot; no other completed conversational/product work established. Other profiles and protected operational work excluded. GitHub open-issue count was not refreshed today; yesterday's zero count is not asserted as current.

All enabled default-profile jobs report last_status=ok with null last_error/last_delivery_error. Previous briefing completed December 27 at 12:05:17 CST; this run cannot certify its own completion or delivery. Material outcome: refreshed audit evidence, successful routine maintenance, persistent known gaps; no newly verified regression.
