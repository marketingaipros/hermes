# Hermes Needs Assessment

Reviewed: 2026-12-23, noon America/Chicago (18:00–18:05 UTC).
Scope: general Hermes host/default profile. Protected Sentinel operational repositories/transcripts were excluded. No production settings, services, or schedules changed.

## Changes since the previous check

Compared `76af0c5:nightly-snapshot.md` (December 22, 14:00 UTC) with `eec7b7c:nightly-snapshot.md` (December 23, 14:00 UTC), plus yesterday's audit and live state.

- **Briefing recovery now verified at the scheduler level:** job `77e7ff41d6d7` completed December 22 at 12:05:10 CST with `last_status=ok`, `failure_streak=0`, and no recorded delivery error. The previously reported 69-failure streak is historical. Today's running report cannot yet certify its own completion or Telegram receipt.
- **Workspace HTTP probe succeeded on the first attempt today.** Yesterday's transient timeout did not recur in this check.
- **Dashboard remains unavailable:** port 9119 refuses connections; 19119 bridge listens, but does not prove backend health.
- Version/model unchanged: `v0.22.3+22552.ga6d60ed`, `openai-codex / gpt-6.1-sol`. CLI still reports an update available; no upgrade performed.
- Snapshot sessions/skills unchanged at 415/172. Disk unchanged at 59% with 39G available. Snapshot available RAM moved from 7.1Gi to 6.8Gi; current resources remain adequate.
- Snapshot cron output still belongs to `main_agent`, not default. Cross-profile operational rows are not used as default-job findings or investigated here. Fix source attribution before treating this snapshot as a unified health report.

## Current gaps and carry-forward work

### 1. Restore dashboard backend if required

Gateway, wiki, Honcho and Workspace each returned HTTP 200; only dashboard 9119 failed. Diagnose its backend separately from the active UI bridge. No restart or production fix attempted.

### 2. Reconcile reporting inventories

- Direct default `state.db`: 361 sessions / 7,716 messages at 18:03 UTC; current activity can increase these counts.
- Direct default skills tree: 178 `SKILL.md` files.
- Nightly snapshot: 415 sessions / 172 skills.
- Wiki regeneration today: 222 sessions / 13,801 messages / 17 topics, unchanged from yesterday.

Do not infer loss or growth between unlike inventories. Wiki output was rebuilt today and is nonempty, but generation success alone does not establish coverage of all current profiles. Review generator source selection in an approved follow-up. The historical `action-plan.md` is not an authoritative current backlog.

### 3. Uncommitted repository work remains unchanged

- `/root/hermes-workspace`: operations-chat/profile/test/generated/backup changes; 18 behind local origin/main tracking ref.
- `/root/honcho`: modified lockfile and untracked bootstrap/service/test/backup files.
- `/root/ECC`: modified `yarn.lock`.

No commits today in those repositories or the Hermes install. Divergence is against existing tracking refs, not freshly fetched upstream state. No unrelated changes overwritten or committed.

### 4. Notion task statuses need a freshness review

Live paginated search returned 2,134 visible objects and no pages edited since December 23 00:00 CST (06:00 UTC). Direct database queries confirm unchanged stale records:

- Projects Database: `Sales Team Agents` and `YouTube Upload Automation` remain In Progress, last edited March 24, 2026 (API UTC date).
- Task List: `(untitled)` To Do and `Take Fig on a walk` In progress, last edited October 27, 2023.

Search matching alone did not locate the known Projects database; direct query of its previously verified ID succeeded. Do not report absent tasks from search alone. No task status changed. Current business priorities/ownership belong with `main_agent`.

### 5. Existing maintenance items

- Founder-approved Hermes update assessment remains open.
- Session auto-pruning remains false despite 90-day retention configuration; no destructive cleanup.
- STT remains enabled with local `base`; end-to-end voice-note delivery untested.
- Email triage remains intentionally paused, not an active failure today.
- Audit-skill retrieval lessons were staged for approval, not installed; no approval setting changed.

## Healthy areas and today's activity

- Wiki regenerated at 06:00 CST; verified `site/index.html` is 26,525 bytes with today's 12:00:29 UTC mtime.
- Nightly research sync succeeded at 08:00 CST and committed `eec7b7c`; default wiki/watchdog metadata is `ok`, with zero failure streaks.
- No failed systemd units; gateway/Tailscale active; no warning-priority gateway journal entries since local midnight.
- Live disk: 59% used, 39G available. RAM: 6,978 MiB available; swap: 441 MiB used.
- No additional completed conversational work found today in inspected non-protected session stores. No open GitHub issues returned for `marketingaipros/hermes` via the live repository issues API.

No newly verified default-profile regression today; recovery confirmation and persistent dashboard/reporting gaps are the material changes.
