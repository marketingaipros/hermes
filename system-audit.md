# System Audit

Captured: December 28, 2026, noon CST; initial collection 18:00 UTC.
Method: read-only host/database/cron checks, git history, default-profile transcripts and authorized Notion API. Documentation-only repository edits; protected operational content excluded. No production changes.

## Host and resources

- Linux 6.8.12-41-pve; uptime 6 days 23 hours 40 minutes at 18:01 UTC.
- Load: 1.81 / 1.48 / 1.27 at 18:01 UTC.
- Root /dev/loop2: 99G total, 55G used, 39G available; 59% used (rounded df -h).
- Initial RAM: 11,963 MiB total, 5,063 MiB used, 6,899 MiB available.
- Swap: 8,191 MiB total, 440 MiB used.
- Failed systemd units: 0.
- Yesterday: 6,906 MiB available RAM, 440 MiB swap; disk unchanged. Point-in-time samples only.

## Runtime and endpoints

- Snapshot version: v0.22.3+22552.ga6d60ed (2026.9.24); stable; local a6d60eda2aa6.
- Installed Hermes /usr/local/lib/hermes-agent clean; no commits today. Snapshot Python 3.14.9 and OpenAI SDK 2.54.0.
- Snapshot model/provider unchanged: gpt-6.1-sol / openai-codex; Honcho memory; retention 90 days, auto-prune false, local STT enabled. Voice-note end-to-end behavior not tested.
- Snapshot CLI advertises update; upstream latest not independently established. No update performed.
- Gateway and Tailscale active.
- 127.0.0.1:8642/health, wiki 9090/, Honcho 8000/health and Workspace 4000/: HTTP 200.
- Dashboard 9119/: connection refused, persistent from yesterday.
- Gateway warning-priority journal since December 28 06:00 UTC: no entries.
- No service restarts/configuration changes; no credential values copied into audit artifacts.

## Inventory and wiki

- Default state.db collection: 371 sessions / 7,941 messages; audit increases counters afterward.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Completed wiki transcript: 222 sessions / 13,801 messages / 17 topics.
- /root/hermes-wiki/site/index.html: 26,525 bytes, modified December 28 12:00:32 UTC.
- Transcript verifies generator execution and nonempty artifact. Counter/source definitions remain inconsistent; cross-profile completeness not established.

## Default-profile cron

Source: /root/.hermes/cron/jobs.json. Snapshot mixed-profile cron material excluded from default-profile health.

- Research sync da88db09c058: December 28 08:00:35 CST, ok.
- Wiki regeneration e441804c0f18: December 28 06:00:41 CST, ok.
- Wiki watchdog c1df09012b9c: December 28 12:00:18 CST, ok.
- Briefing 77e7ff41d6d7: previous completion December 27 12:05:17 CST, ok; current run in progress.
- All enabled jobs: null last_error and last_delivery_error at collection.
- Email triage 74cc581c0903 disabled; retained May 25 provider error not today's active failure.
- No schedules created or changed. Current-run completion/Telegram receipt cannot be verified before run ends.

## Nightly comparison

General sections of a7bec1d:nightly-snapshot.md (December 27 14:00 UTC) versus 6765a23:nightly-snapshot.md (December 28 14:00 UTC):

- Version, configuration, model/provider, session/skill counts and disk unchanged.
- Snapshot memory cache 937 MiB to 949 MiB; used 5.0 GiB, available 6.7 GiB and free 5.8 GiB unchanged at reported precision.
- No newly verified general-runtime regression; dashboard/inventory gaps persist.

## Repositories and sessions

Day boundary: December 28 00:00 CST = 06:00 UTC. General-purpose repositories under /root plus installed Hermes checked. Cache/dependency and protected operational repositories excluded from conclusions.

- Research pre-audit: 6765a23 nightly snapshot at 08:00 CST; main clean.
- Workspace: no commits today; existing dirty UI/profile/generated/test/backup work; 0 ahead / 18 behind existing local origin/main tracking ref.
- Honcho: no commits today; modified uv.lock and untracked bootstrap/service/test/backup files.
- ECC: no commits today; modified yarn.lock.
- Installed Hermes: no commits today, clean.
- Other remotes not refreshed; unrelated changes not committed.
- Same-day default state.db query by session/message timestamps found wiki regeneration and current audit only. Wiki transcript confirms completed work; no other feature delivery established.
- Historical action-plan initial-push/nightly-scheduling checkboxes are stale relative to verified automation.
- GitHub issue API not refreshed today; prior zero count not treated as current evidence.
- Audit commit/push follows collection; exact remote verification reported in briefing.

## Notion

- Hosted connector: CONNECTION_EXPIRED. Existing authorized environment credential used for direct read-only API fallback; no authorization changes.
- Fully paginated search: 2,134 visible objects; none edited since December 28 06:00 UTC.
- Fully paginated database search: 11 databases. Database titles read from top-level title, not properties (which describe schema); emoji-prefixed Projects Database matched.
- Task List: 2 rows, (untitled) To Do and Take Fig on a walk In progress, both edited October 27, 2023.
- Projects Database: 8 rows; Sales Team Agents and YouTube Upload Automation In Progress, edited March 24, 2026 (API UTC date).
- Old labels do not establish current priorities. No Notion writes. Priority/ownership decisions belong with main_agent.
- Sanitized collection evidence: /root/.hermes/cache/scratch/daily-2026-12-28-notion.json (temporary, not a durable source).

## Follow-up and limitations

Open: dashboard backend, approved update assessment, dirty repositories, inventory alignment, retention review, voice-note testing, stale roadmap/status records, connector reauthorization. Prior skill proposal approval states not refreshed. Today's daily-audit evidence reference staged as 4a438587 under enabled skill-write approval, not installed. No operational security assessment or production fixes performed.
