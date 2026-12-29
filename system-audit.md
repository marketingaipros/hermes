# System Audit

Captured: December 29, 2026, noon CST; collection from 18:00 UTC.
Method: read-only host/database/cron checks, git history, default-profile transcripts and authorized Notion API. Documentation-only repository edits; protected operational content excluded. No production changes.

## Host and resources

- Linux 6.8.12-41-pve; uptime 7 days 23 hours 39 minutes at 18:01 UTC.
- Load: 2.08 / 1.43 / 1.21 at 18:01 UTC.
- Root /dev/loop2: 99G total, 55G used, 39G available; 59% used (rounded df -h).
- RAM sample: 11,963 MiB total, 5,088 MiB used, 6,874 MiB available.
- Swap: 8,191 MiB total, 440 MiB used.
- Failed systemd units: 0.
- Yesterday: 6,899 MiB available RAM, 440 MiB swap; disk unchanged. Samples do not establish trends.

## Runtime and endpoints

- Snapshot version: v0.22.3+22552.ga6d60ed (2026.9.24); stable. Live installed HEAD a6d60eda2aa6, clean; no commits today.
- Snapshot Python 3.14.9; OpenAI SDK 2.54.0.
- Snapshot configuration unchanged: gpt-6.1-sol / openai-codex; Honcho memory; retention 90 days, auto-prune false; local STT enabled. End-to-end voice-note behavior not tested.
- Snapshot CLI advertises update; upstream latest not independently established. No update performed.
- Gateway, Tailscale, Workspace, Honcho server/deriver services running.
- 127.0.0.1:8642/health, wiki 9090/, Honcho 8000/health and Workspace 4000/: HTTP 200.
- Dashboard 9119/: connection refused (curl HTTP 000), persistent from yesterday; bridge service running does not prove backend health.
- Gateway warning-priority journal since December 29 06:00 UTC: no entries.
- No service restarts/configuration changes; no credential values copied into audit artifacts. Protected operational container/service findings excluded from general-business reporting.

## Inventory and wiki

- Default state.db initial collection: 373 sessions / 7,984 messages. Later sample: 373 / 7,994; current audit increases counters.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Completed wiki transcript: 222 sessions / 13,801 messages / 17 topics, unchanged.
- /root/hermes-wiki/site/index.html: 26,525 bytes, modified December 29 12:00:29 UTC.
- Transcript verifies generator execution and nonempty artifact. Counter/source definitions remain inconsistent; full-profile coverage not established.

## Default-profile cron

Source: /root/.hermes/cron/jobs.json. Mixed-profile snapshot cron details excluded from default-profile health conclusions.

- Research sync da88db09c058: December 29 08:00:32 CST, ok.
- Wiki regeneration e441804c0f18: December 29 06:00:42 CST, ok.
- Wiki watchdog c1df09012b9c: December 29 12:00:18 CST, ok.
- Briefing 77e7ff41d6d7: previous completion December 28 12:04:09 CST, ok; current run in progress.
- All enabled jobs: null last_error and last_delivery_error at collection.
- Email triage 74cc581c0903 disabled; retained May 25 provider error not today's active failure.
- No schedules created or changed. Current-run completion/Telegram receipt cannot be verified before run ends.

## Nightly comparison

General sections of 6765a23:nightly-snapshot.md (December 28 14:00 UTC) versus e6e8883:nightly-snapshot.md (December 29 14:00 UTC):

- Version, configuration, model/provider, session/skill counts and disk unchanged.
- Snapshot memory cache 949 MiB to 923 MiB; used 5.0 GiB, available 6.7 GiB and free 5.8 GiB unchanged at reported precision.
- No newly verified general-runtime regression or improvement; dashboard/inventory gaps persist.

## Repositories and sessions

Day boundary: December 29 00:00 CST = 06:00 UTC. Five general-purpose repositories checked; selected general project roots searched for additional repositories. Backups, dependencies, other profiles and protected operational repositories excluded.

- Research pre-audit: e6e8883 nightly snapshot at 08:00 CST; main clean and aligned with local tracking ref.
- Workspace: no commits today; existing dirty UI/profile/generated/test/backup work; 0 ahead / 18 behind existing local origin/main tracking ref.
- Honcho: no commits today; modified uv.lock and untracked bootstrap/service/test/backup files.
- ECC: no commits today; modified yarn.lock.
- Installed Hermes: no commits today, clean. Its local origin/main ancestry differs from the installed release; no upstream freshness conclusion drawn.
- Other remotes not refreshed; unrelated changes not committed.
- Same-day default state.db query by session/message timestamps found wiki regeneration and current audit only. Completed wiki transcript confirms work; no other feature delivery established in this scope.
- Historical action-plan initial-push/nightly-scheduling checkboxes are stale relative to verified automation.
- GitHub REST issues query for marketingaipros/hermes returned []; zero open issues at query time. Other repository issue trackers not checked. gh CLI unavailable; direct HTTPS API succeeded.
- Audit commit/push follows collection; exact remote verification reported in briefing.

## Notion

- Hosted connector: CONNECTION_EXPIRED. Existing authorized environment credential used for direct read-only API fallback; no authorization changes.
- Fully paginated search: 2,134 distinct visible objects; none edited since December 29 06:00 UTC.
- Fully paginated database search: 11 databases. Database titles read from top-level title, not schema properties.
- Task List: 2 rows; (untitled) To Do and Take Fig on a walk In progress, edited October 27, 2023.
- Projects Database: 8 rows; Sales Team Agents and YouTube Upload Automation In Progress, edited March 24, 2026 (API UTC date).
- Old labels do not establish current priorities. No Notion writes. Priority/ownership decisions belong with main_agent.
- Sanitized collection evidence: /root/.hermes/cache/scratch/daily-2026-12-29-evidence.json (temporary, not a durable source).

## Follow-up and limitations

Open: dashboard backend, approved update assessment, dirty repositories, inventory alignment, retention review, voice-note testing, stale roadmap/status records, connector reauthorization. Earlier skill proposal approval states not refreshed. Today's reusable audit reference staged as 3cb75c00 under enabled skill-write approval, not installed. execute_code unavailable under cron policy; permitted normal tools completed collection without changing policy. No operational security assessment or production fixes performed.
