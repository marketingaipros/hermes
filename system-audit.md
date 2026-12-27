# System Audit

Captured: December 27, 2026, noon CST; collection began 18:00 UTC.
Method: live read-only host/database/cron checks, git history, default-profile transcripts, authorized Notion API and GitHub issues API. Documentation-only repository edits; no production changes. Protected operational content excluded from conclusions.

## Host and resources

- Linux 6.8.12-41-pve; uptime 5 days 23 hours 39 minutes at initial collection.
- Load: 1.04 / 0.87 / 0.93.
- Root /dev/loop2: 99G total, 55G used, 39G available; 59% used (rounded df -h).
- RAM: 11,963 MiB total, 5,057 MiB used, 6,906 MiB available.
- Swap: 8,191 MiB total, 440 MiB used.
- Failed systemd units: 0.
- Yesterday: 6,911 MiB available RAM, 440 MiB swap; disk unchanged. Point-in-time samples only.

## Hermes runtime

- Live version: v0.22.3+22552.ga6d60ed (2026.9.24), stable, local a6d60eda2aa6.
- Install /usr/local/lib/hermes-agent: clean detached HEAD; Python 3.14.9; OpenAI SDK 2.54.0.
- CLI advertises update; upstream latest not independently established. No update performed.
- Snapshot model/provider unchanged: gpt-6.1-sol / openai-codex. Snapshot memory Honcho, retention 90 days, auto-prune false, local STT enabled. No end-to-end voice-note test.
- No credential values copied to new audit artifacts.

## Services/endpoints

- Gateway active; 127.0.0.1:8642/health HTTP 200.
- Tailscale active.
- Wiki 9090/ HTTP 200; Honcho 8000/health HTTP 200; Workspace 4000/ HTTP 200.
- Dashboard 9119/ connection refused, persistent from yesterday.
- Gateway warning-priority journal since December 27 06:00 UTC: no entries.
- No services restarted or settings changed; UI bridge not independently tested.

## Inventories and wiki

- Read-only default state.db initial collection: 369 sessions / 7,888 messages; active audit increases counters afterward.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Completed wiki transcript: 222 sessions / 13,801 messages / 17 topics, unchanged.
- /root/hermes-wiki/site/index.html: 26,525 bytes, modified December 27 12:00:28 UTC.
- Generator exit 0 and nonempty artifact verified. Cross-profile completeness not established; counters describe different inventories.

## Default-profile cron

Source: /root/.hermes/cron/jobs.json; mixed-profile snapshot cron content excluded from default health.

- Research sync da88db09c058: December 27 08:00:33 CST, ok.
- Wiki regeneration e441804c0f18: December 27 06:00:43 CST, ok.
- Wiki watchdog c1df09012b9c: December 27 12:00:17 CST, ok.
- Briefing 77e7ff41d6d7: previous completion December 26 12:04:25 CST, ok; last_error and last_delivery_error null. Current run in progress.
- All enabled jobs had null last_error/last_delivery_error at collection.
- Email triage 74cc581c0903 disabled; retained May 25 provider error is not today's active failure.
- No schedules created or changed.

## Nightly comparison

Compared general configuration/resource sections of 54ea7ba:nightly-snapshot.md (December 26 14:00 UTC) and a7bec1d:nightly-snapshot.md (December 27 14:00 UTC).

- Configuration, version, model, snapshot session/skill counts and disk unchanged.
- Snapshot RAM used 5.0Gi and available 6.7Gi both days; free 5.7Gi to 5.8Gi, cache 1.0Gi to 937Mi.
- No newly verified default-profile regression. Dashboard and inventory/source gaps persist.

## Repositories, sessions and issues

Day boundary: December 27 00:00 CST = 06:00 UTC. General-purpose repositories under /root and installed Hermes checked. Cache/dependency repositories excluded from project conclusions. Protected operational repositories/transcripts not analyzed; broad git discovery returned a path and empty daily log, not an operational assessment.

- Research pre-audit: a7bec1d snapshot at 08:00 CST; main initially clean.
- Workspace: no commits today; existing dirty UI/profile/generated/test/backup work; 18 behind existing origin/main tracking ref.
- Honcho: no commits today; modified uv.lock and untracked bootstrap/service/test/backup files.
- ECC: no commits today; modified yarn.lock.
- Installed Hermes: no commits today, clean detached HEAD.
- Other remotes not refreshed; unrelated changes not committed.
- Same-day state.db query found wiki regeneration and this audit only; wiki transcript confirms execution and artifact verification. No company-wide completion claim.
- Session-search browse ignores time bounds in its returned recent list; explicit state.db timestamp filtering used for same-day coverage.
- GitHub marketingaipros/hermes issues API: HTTP 200, zero open entries, no pagination link.
- Historical action-plan.md checkboxes for initial push and nightly scheduling conflict with verified existing automation; not current pending tasks.
- Audit commit/push follow collection; remote verification is reported in briefing.

## Notion

- Hosted connector CONNECTION_EXPIRED; authorized existing environment credential used for read-only API fallback. No authorization changes.
- Fully paginated search: 2,134 visible objects, zero edited since December 27 06:00 UTC.
- Separate database search: 11 databases, fully paginated. Emoji-prefixed project database title handled explicitly.
- Task List: 2 rows; (untitled) To Do and Take Fig on a walk In progress; both edited October 27, 2023.
- Projects Database: 8 rows; Sales Team Agents and YouTube Upload Automation In Progress, edited March 24, 2026 (API UTC date).
- Old status labels do not establish current priorities. No Notion records modified; priority/ownership decisions belong with main_agent.

## Follow-up and limitations

- Open: dashboard backend, approved update assessment, dirty repositories, inventory alignment, retention review, voice-note testing, stale roadmap/status records and connector reauthorization.
- Prior skill proposals 8cce9f4b, 4a5e421b, cfa0848a carried forward without fresh approval check. Daily-briefing evidence patch staged as 378947d6, not installed; approval setting unchanged.
- No production fixes or protected operational analysis performed.
- Current scheduler completion and Telegram receipt can only be checked after this run ends.
