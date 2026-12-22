# System Audit

Captured: 2026-12-22, approximately 12:00–12:05 CST (18:00–18:05 UTC).
Method: live read-only host checks, default config/database/cron inspection, git history, session transcripts, and Notion API reads. This report updates documentation only.

## Host and resources

- Hostname: `ai-hub-hermes` (not the historical `app-coolify`).
- Kernel: Linux `6.8.12-41-pve`; `nproc`: 6 available processors.
- Uptime at 18:01 UTC: 23 hours 39 minutes.
- Load averages: 1.04 / 0.96 / 0.89.
- Root filesystem `/dev/loop2`: 99G total, 55G used, 39G available, 59% utilization (`df -h`; rounded values).
- RAM (`free -m`): 11,963 MiB total; 4,624 MiB used; 7,338 MiB available.
- Swap: 8,191 MiB total; 449 MiB used.
- Failed systemd units: 0.

## Hermes runtime and configuration

- CLI: `hermes --version`.
- Version: `v0.22.3+22552.ga6d60ed (2026.9.24)`, stable, local `a6d60eda2aa6`.
- Install directory: `/usr/local/lib/hermes-agent`; git install.
- CLI-reported Python: 3.14.9; OpenAI SDK: 2.54.0.
- CLI reports an update available; exact upstream lag not measured. No update performed.
- Current process `HERMES_HOME`: `/root/.hermes`; `HERMES_PROFILE` unset; cron session records identify default profile.
- Default model: `gpt-6.1-sol`; provider: `openai-codex`.
- Memory provider: Honcho; user profile enabled.
- Display: tool progress `all`; background notifications `concise`.
- Session auto-prune: false; configured retention: 90 days.
- STT: enabled, local `base`; end-to-end test not performed.
- No credentials copied into this report.

## Service and HTTP checks

- `hermes-gateway`: active; `http://127.0.0.1:8642/health` HTTP 200.
- `tailscaled`: active.
- Wiki: port 9090 HTTP 200.
- Honcho: port 8000 `/health` HTTP 200; server and deriver services running.
- Workspace: service running and port 4000 listening. First HTTP probe timed out after 8 seconds; retry returned HTTP 200 in 0.064143 seconds.
- Dashboard: port 9119 connection refused and no listener observed. Bridge service running and 19119 listening; backend availability remains unresolved.
- Gateway warning-priority journal query since 2026-12-22 06:00 UTC: no entries.
- No service restart or production configuration changes made.

## Counter definitions and wiki artifact

- Direct default `/root/.hermes/state.db`: 359 session rows and 7,655 message rows at collection, read-only query. The active run can add rows afterward.
- Direct default skills filesystem: 178 `SKILL.md` files under `/root/.hermes/skills`.
- Nightly snapshot source: 415 sessions / 172 skills; prior snapshot: 413 / 172. Scope is not yet reconciled with direct counts.
- Wiki generation transcript today: 222 sessions / 13,801 messages / 17 topics.
- Independently checked wiki output: `/root/hermes-wiki/site/index.html`, 26,525 bytes, modified 2026-12-22 12:00:30 UTC (06:00:30 CST).
- Different counters must not be treated as equivalent inventories.

## Default-profile schedules (read directly, not from mixed-profile snapshot)

- Nightly research sync `da88db09c058`: last run today 08:00 CST, `ok`, failure streak 0.
- Wiki regeneration `e441804c0f18`: last run today 06:00 CST, `ok`, failure streak 0; prior recorded authentication failure was yesterday.
- Wiki watchdog `c1df09012b9c`: last run today noon CST, `ok`, failure streak 0. A historical timeout is still retained in metadata and is not the latest status.
- Daily briefing `77e7ff41d6d7`: current run in progress; previous completed run December 21 12:31 CST failed with `HTTP 401: User not found`; recorded failure streak 69. Current terminal status and automated delivery remain unverified until this run finishes.
- Email triage `74cc581c0903`: paused since May 25; not counted as an active failed job today.
- No schedules created or changed.

## Snapshot comparison

Compared current nightly commit `76af0c5` against predecessor `6ba95a2`:

- Model migrated from `gpt-5.5` scalar to explicit `gpt-6.1-sol` / `openai-codex` mapping.
- Version unchanged; snapshot sessions 413 → 415, skills unchanged at 172.
- Disk stayed 59%; rounded available RAM went from 9.0Gi to 7.1Gi.
- Cron section switched profile label from default to main_agent. Therefore snapshot cron lists cannot be used as an unqualified default-profile trend.
- Both needs-assessment and system-audit had been stale since July 12; this audit replaces outdated host/version/resource assertions.

## Repositories and today's work

Day boundary: 2026-12-22 00:00 CST = 06:00 UTC. Git discovery checked repositories under `/root`, excluding dependency/cache internals from the meaningful work inventory; it does not establish activity on other machines.

- `/root/hermes-research`: today's pre-audit commit `76af0c5`, `nightly: state snapshot 2026-12-22 14:00 UTC`; main tracking origin/main was clean before this audit.
- `/root/hermes-workspace`: no commits today; dirty operations-chat/profile/test/generated/backup work; 18 behind local origin/main tracking ref, not freshly fetched.
- `/root/honcho`: no commits today; dirty lockfile and untracked bootstrap/service/test/backups.
- `/root/ECC`: no commits today; modified `yarn.lock`.
- No additional task commits found in the other discovered repositories. Protected SentinelTech operational contents were not inspected.
- Default and non-Sentinel profile session databases were checked for messages today. Default transcript confirms wiki regeneration; no other completed conversational tasks found today outside this briefing. Today's audit is the other current activity.
- The documentation commit for this audit is created after these checks; its final hash and push verification are reported in the briefing.

## Notion

- Direct API authenticated successfully using an existing local credential; hosted connector setup was not available and was not changed.
- Fully paginated search: 2,134 visible objects; no visible page edited today.
- Direct Projects Database query: 8 rows; `Sales Team Agents` and `YouTube Upload Automation` marked In Progress, last edited March 24, 2026.
- Direct Task List query: 2 rows; `(untitled)` To Do and `Take Fig on a walk` In progress, last edited October 27, 2023.
- Search exposed some legacy objects absent from direct Task List query; direct database results determine the task list reported here.
- Stale statuses are not evidence that these projects are currently being worked on. No Notion writes made.

## Remaining checks / limitations

- Current cron completion/delivery cannot be verified before the response is finalized.
- Dashboard backend unavailable; workspace transient timeout recovered on retry.
- Update available, retention automation disabled, STT end-to-end untested, dirty repositories unresolved.
- Active business-task truth needs reconciliation with `main_agent`; no old brainstorming items asserted as newly active.
- No protected operational analysis, purchases, external messages, or production changes performed.
