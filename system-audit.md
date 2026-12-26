# System Audit

Captured: December 26, 2026, approximately 12:00–12:06 CST (18:00–18:06 UTC).
Method: live read-only host/database/cron checks, git history, default-profile transcripts, authorized Notion API and GitHub issues API. Documentation-only repository edits; no production changes. Protected operational content excluded from conclusions.

## Host and resources

- Host: ai-hub-hermes; Linux 6.8.12-41-pve.
- Uptime at 18:01 UTC: 4 days 23 hours 39 minutes.
- Load: 1.97 / 1.35 / 1.09.
- Root /dev/loop2: 99G total, 55G used, 39G available; 59% used (rounded df -h).
- RAM: 11,963 MiB total, 5,051 MiB used, 6,911 MiB available.
- Swap: 8,191 MiB total; 440 MiB used.
- Failed systemd units: 0.
- Yesterday: 6,927 MiB available RAM, 440 MiB swap used; disk unchanged. Point-in-time measurements only.

## Hermes runtime

- Live hermes --version: v0.22.3+22552.ga6d60ed (2026.9.24), stable, local a6d60eda2aa6.
- Install: /usr/local/lib/hermes-agent, clean detached HEAD. Python 3.14.9; OpenAI SDK 2.54.0.
- CLI advertises an update; upstream latest version not independently established. No update performed.
- Snapshot configuration unchanged: gpt-6.1-sol / openai-codex; Honcho memory; auto-prune false, retention 90 days; local STT enabled. No end-to-end voice-note test.
- No credential values copied into new audit artifacts.

## Services/endpoints

- Gateway active; 127.0.0.1:8642/health HTTP 200.
- Tailscale active.
- Wiki 9090/ HTTP 200.
- Honcho 8000/health HTTP 200.
- Workspace 4000/ HTTP 200.
- Dashboard 9119/ connection refused, persistent since previous check.
- Gateway warning-priority journal since December 26 06:00 UTC: no entries.
- No services restarted or settings changed. UI bridge not independently tested.

## Inventories and wiki

- Read-only default state.db initial collection: 367 sessions / 7,846 messages; current run may increase counters afterward.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Completed wiki transcript: 222 sessions / 13,801 messages / 17 topics, unchanged.
- /root/hermes-wiki/site/index.html: 26,525 bytes; modified December 26 12:00:27 UTC (06:00:27 CST).
- Generation exit 0 and nonempty artifact verified. Cross-profile completeness not established; counters describe different inventories.

## Default-profile cron

Source: /root/.hermes/cron/jobs.json. Mixed-profile nightly cron content not used for default health.

- Research sync da88db09c058: December 26 08:00:32 CST, ok, failure streak 0.
- Wiki regeneration e441804c0f18: December 26 06:00:39 CST, ok, failure streak 0.
- Wiki watchdog c1df09012b9c: December 26 12:00:17 CST, ok, failure streak 0.
- Briefing 77e7ff41d6d7: previous completed run December 25 12:04:14 CST, ok, failure streak 0; last_error and last_delivery_error null. Current run in progress.
- Email triage 74cc581c0903: disabled; retained May 25 error is not today's active failure.
- No schedules created or changed.

## Nightly comparison

Compared c96705d:nightly-snapshot.md (December 25 14:00 UTC) with 54ea7ba:nightly-snapshot.md (December 26 14:00 UTC).

- General configuration, version, model, snapshot session/skill counts and disk unchanged.
- Snapshot RAM: 5.0Gi used and 6.7Gi available both days; free 5.8Gi to 5.7Gi, cache 912Mi to 1.0Gi.
- No newly verified default-profile regression; dashboard and inventory/source gaps persist.

## Repositories, sessions and issues

Day boundary: December 26 00:00 CST = 06:00 UTC. General-purpose repositories under /root and installed Hermes checked. Dependency/cache repositories excluded from project conclusions. Protected operational repository contents/transcripts not inspected; an initial broad git discovery did list its path and empty daily log, which provides no operational assessment.

- Research pre-audit commit: 54ea7ba, snapshot at 08:00 CST. Main initially clean.
- Workspace: no commits today; existing dirty generated/UI/profile/test/backup work; 18 behind existing origin/main tracking ref.
- Honcho: no commits today; modified uv.lock and untracked bootstrap/service/test/backup files.
- ECC: no commits today; modified yarn.lock.
- Installed Hermes: no commits today; clean detached HEAD.
- Other remotes not refreshed; unrelated changes not committed.
- Default sessions started/active today: completed wiki regeneration and this in-progress audit only. Wiki tool transcript verifies actual execution and artifact check. Other profiles not reviewed; no company-wide completion claim.
- GitHub marketingaipros/hermes/issues?state=open&per_page=100: HTTP 200, zero entries, no pagination link. Other issue trackers not checked.
- Audit commit/push occur after collection; exact remote verification reported in briefing.

## Notion

- Hosted connector CONNECTION_EXPIRED. Existing environment credential used for authorized read-only API access; authorization unchanged.
- Fully paginated search: 2,134 visible objects; zero edited since December 26 06:00 UTC.
- Database search: 11 databases, has_more false.
- Fully paginated Task List: 2 rows. (untitled) To Do; Take Fig on a walk In progress. Both last edited October 27, 2023.
- Fully paginated Projects Database: 8 rows. Sales Team Agents and YouTube Upload Automation In Progress, last edited March 24, 2026 (API UTC date).
- Stale status labels do not establish current priorities. No Notion records modified. Priority/ownership decisions belong with main_agent.

## Follow-up and limitations

- Open: dashboard backend, approved update assessment, dirty repositories, inventory alignment, retention review and voice-note testing.
- Prior skill proposals 8cce9f4b and 4a5e421b carried forward without fresh approval-state verification. Today's audit evidence/Notion-title patch staged as cfa0848a, not installed; approval setting unchanged.
- No production fixes or protected operational analysis performed.
- This run's scheduler completion and Telegram receipt can be checked only after it ends.
