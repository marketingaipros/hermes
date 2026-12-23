# System Audit

Captured: 2026-12-23, approximately 12:00–12:05 CST (18:00–18:05 UTC).
Method: live host checks, default config/database/cron inspection, git history, non-protected session transcripts, Notion API reads, and GitHub issues API. Documentation-only repository changes; no production changes.

## Host and resources

- Host: `ai-hub-hermes`; Linux `6.8.12-41-pve`; 6 available processors (`nproc`).
- Uptime at 18:03 UTC: 1 day 23 hours 41 minutes.
- Load: 0.91 / 0.77 / 0.64.
- Root `/dev/loop2`: 99G total, 55G used, 39G available; 59% used (`df -h`, rounded).
- RAM (`free -m`): 11,963 MiB total, 4,984 MiB used, 6,978 MiB available.
- Swap: 8,191 MiB total, 441 MiB used.
- Failed systemd units: 0.
- Compared with yesterday: disk unchanged; available RAM 7,338 → 6,978 MiB; swap used 449 → 441 MiB. These are point-in-time readings, not a memory-leak diagnosis.

## Hermes runtime/configuration

- `hermes --version`: `v0.22.3+22552.ga6d60ed (2026.9.24)`, stable, local `a6d60eda2aa6`.
- Git install: `/usr/local/lib/hermes-agent`, clean detached HEAD; Python 3.14.9, OpenAI SDK 2.54.0.
- CLI reports update available; upstream backlog not quantified and update not performed.
- Default model: `gpt-6.1-sol`; provider: `openai-codex`, unchanged.
- Memory: Honcho, enabled; user profile enabled; memory-write approval enabled.
- Session auto-prune false; retention_days 90; no cleanup performed.
- STT enabled, local `base`; no end-to-end voice test.
- Credentials were used only for permitted authenticated reads and not copied into committed artifacts.

## Services/endpoints

- Gateway active; port 8642 `/health`: HTTP 200.
- Tailscale active.
- Wiki 9090: HTTP 200.
- Honcho 8000 `/health`: HTTP 200; server/deriver services running.
- Workspace 4000: HTTP 200 on first probe; no repeat of yesterday's timeout during this check.
- Dashboard 9119: connection refused; no listener. UI bridge service and 19119 listener are present, not proof of backend health.
- Gateway warning-priority journal since December 23 06:00 UTC: no entries.
- No services restarted or configuration changed.

## Counters and wiki artifact

- Default `/root/.hermes/state.db`, read-only query at 18:03 UTC: 361 sessions / 7,716 messages; current run can add messages afterward.
- Default `/root/.hermes/skills`: 178 `SKILL.md` files.
- Nightly snapshot source: 415 sessions / 172 skills, both unchanged from previous nightly snapshot.
- Today's wiki transcript reports 222 sessions / 13,801 messages / 17 topics, unchanged from yesterday.
- `/root/hermes-wiki/site/index.html`: 26,525 bytes; mtime December 23 12:00:29 UTC (06:00:29 CST).
- Generation and nonempty output are verified; cross-profile data coverage is not. These counters have different source definitions and must not be subtracted interchangeably.

## Default-profile cron state

Read `/root/.hermes/cron/jobs.json`, not the mixed-profile nightly cron section:

- Research sync `da88db09c058`: December 23 08:00:30 CST, `ok`, failure streak 0.
- Wiki regeneration `e441804c0f18`: December 23 06:00:42 CST, `ok`, failure streak 0.
- Wiki watchdog `c1df09012b9c`: December 23 12:00:18 CST, `ok`, failure streak 0.
- Briefing `77e7ff41d6d7`: previous completed run December 22 12:05:10 CST, `ok`, failure streak 0, `last_error=null`, `last_delivery_error=null`. This confirms recovery from the prior authentication failure at the scheduler level. Today's run remains in progress; actual Telegram receipt is not independently established.
- Email triage `74cc581c0903`: paused since May 25; its old failure is not today's active service issue.
- Retained `last_failure` fields are history and do not override newer successful results.
- No schedules created or changed.

## Nightly snapshot comparison

Compared `76af0c5:nightly-snapshot.md` (December 22 14:00 UTC) with `eec7b7c:nightly-snapshot.md` (December 23 14:00 UTC):

- Version, model, snapshot session/skill counts, and disk utilization unchanged.
- Snapshot available RAM: 7.1Gi → 6.8Gi.
- Cron rows advanced timestamps; section remains attributed to `main_agent`, not default. Cross-profile operational details were not used as general default-profile findings or investigated further.
- Needs-assessment now records confirmed briefing recovery rather than carrying forward yesterday's 69-failure streak as current.

## Repositories, sessions, and issues

Day boundary: December 23 00:00 CST = 06:00 UTC. Discovery covered meaningful repositories under `/root` and `/opt` plus the installed Hermes repository. Dependency/cache internals and protected Sentinel operational repositories were excluded from work-content inspection.

- `/root/hermes-research`: pre-audit commit `eec7b7c`, nightly snapshot at 08:00 CST; main clean and aligned with local origin/main before audit.
- `/root/hermes-workspace`: no commits today; unchanged dirty operations-chat/profile/test/generated/backup files; 18 behind existing origin/main tracking ref.
- `/root/honcho`: no commits today; modified `uv.lock` plus untracked bootstrap/service/test/backups.
- `/root/ECC`: no commits today; modified `yarn.lock`.
- `/usr/local/lib/hermes-agent`: no commits today; clean detached HEAD. Upstream branch divergence not applicable.
- Other repositories' remotes not refreshed; no unrelated changes committed.
- Default and non-protected profile session databases checked for messages since local midnight: wiki regeneration is the only completed conversational task found outside this current audit.
- GitHub issues API for `marketingaipros/hermes`: HTTP 200, zero open issues, no further page. `gh` CLI was unavailable, so the live API was used instead. Other repositories' remote issue trackers were not checked.
- This audit's commit/push is performed after collection; final hash and remote verification are reported in the briefing.

## Notion

- Hosted connector not connected; existing environment credential enabled direct read-only API access. No connection or authorization changed.
- Fully paginated workspace search: 2,134 visible objects, no pages edited today.
- Task List direct query: 2 rows; `(untitled)` To Do and `Take Fig on a walk` In progress, edited October 27, 2023.
- Projects database direct query: 8 rows, no further page. `Sales Team Agents` and `YouTube Upload Automation` In Progress, edited March 24, 2026 (API UTC date).
- Known Projects database ID queried directly after title-based search matching did not locate it; task membership is not inferred from search alone.
- Stale labels are not evidence of present-day work. No Notion records modified; current business priorities belong with `main_agent`.

## Limitations and follow-up

- Dashboard remains unavailable; update assessment, dirty-repo reconciliation, inventory/source alignment, retention approval and voice-note testing remain open.
- No protected Sentinel operational analysis or production fixes performed.
- Skill retrieval lessons were submitted but staged by the approval gate; they are not yet installed.
- Current report's final scheduler completion and delivery are only checkable after this run finishes.
