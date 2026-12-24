# System Audit

Captured: December 24, 2026, approximately 12:00–12:05 CST (18:00–18:05 UTC).
Method: live read-only host/config/database/cron checks, git history, non-protected transcripts, authorized Notion API queries, and GitHub issues API. Documentation-only repository edits; no production changes.

## Host and resources

- Host: `ai-hub-hermes`; Linux `6.8.12-41-pve`; 6 available processors.
- Uptime at 18:01 UTC: 2 days 23 hours 39 minutes.
- Load: 1.45 / 0.84 / 0.68.
- Root `/dev/loop2`: 99G total, 55G used, 39G available; 59% used (rounded `df -h`).
- RAM (`free -m`, 18:00 UTC): 11,963 MiB total, 4,999 MiB used, 6,963 MiB available.
- Swap: 8,191 MiB total; 441 MiB used.
- Failed systemd units: 0.
- Yesterday's available RAM was 6,978 MiB; disk and swap usage unchanged. These are point-in-time readings, not a memory-leak diagnosis.

## Hermes runtime/configuration

- Live `hermes --version`: `v0.22.3+22552.ga6d60ed (2026.9.24)`, stable, local `a6d60eda2aa6`.
- Install: `/usr/local/lib/hermes-agent`, clean detached HEAD; Python 3.14.9; OpenAI SDK 2.54.0, as reported by CLI.
- CLI reports update available; upstream version/backlog not independently established. No update performed.
- Default model/provider: `gpt-6.1-sol` / `openai-codex`.
- Memory provider: Honcho; user profile enabled.
- Sessions: auto-prune false, retention_days 90; no cleanup performed.
- STT enabled, local provider; no end-to-end voice-note test.
- No credentials copied to artifacts or logs.

## Services/endpoints

- Gateway active; `127.0.0.1:8642/health`: HTTP 200.
- Tailscale active.
- Wiki `9090/`: HTTP 200.
- Honcho `8000/health`: HTTP 200.
- Workspace `4000/`: HTTP 200 on first probe.
- Dashboard `9119/`: connection refused, persistent since previous check.
- Gateway warning-priority journal since December 24 06:00 UTC: no entries.
- No services restarted or settings changed. UI bridge health was not independently rechecked today.

## Counters and wiki artifact

- Default `/root/.hermes/state.db`, read-only at approximately 18:01 UTC: 363 sessions / 7,755 messages; current run may increase these afterward.
- Default `/root/.hermes/skills`: 178 `SKILL.md` files.
- Nightly snapshot: 415 sessions / 172 skills, both unchanged.
- Today's completed wiki transcript: 222 sessions / 13,801 messages / 17 topics, unchanged.
- `/root/hermes-wiki/site/index.html`: 26,525 bytes; mtime December 24 12:00:31 UTC (06:00:31 CST).
- Generation and nonempty output verified; coverage across all profiles remains unverified. These counters describe different inventories.

## Default-profile cron state

Read `/root/.hermes/cron/jobs.json` directly; do not use the mixed-profile nightly cron section for default health.

- Research sync `da88db09c058`: December 24 08:00:30 CST, ok, failure streak 0.
- Wiki regeneration `e441804c0f18`: December 24 06:00:43 CST, ok, failure streak 0.
- Wiki watchdog `c1df09012b9c`: December 24 12:00:17 CST, ok, failure streak 0.
- Briefing `77e7ff41d6d7`: previous completed run December 23 12:05:24 CST, ok, failure streak 0, last_error and last_delivery_error null. Today's run is in progress; actual delivery cannot be independently verified yet.
- Email triage `74cc581c0903`: disabled; retained error dates from May 25, not today's active service issue.
- No schedules created or changed.

## Nightly comparison

Compared `eec7b7c:nightly-snapshot.md` (December 23 14:00 UTC) with `5df56a7:nightly-snapshot.md` (December 24 14:00 UTC):

- Version, model, snapshot session/skill counts and disk unchanged.
- Snapshot available RAM: 6.8Gi → 6.7Gi.
- Cron section is cross-profile rather than default scoped. Operational content excluded from general findings; no protected follow-up performed.
- No newly verified default-profile regression; persistent dashboard and inventory/source gaps remain.

## Repositories, sessions and issues

Day boundary: December 24 00:00 CST = 06:00 UTC. Inspected meaningful general-purpose repositories under `/root`, checked `/opt` for additional non-protected repositories (none found), and checked installed Hermes. Dependency/cache repositories were not counted as project work. Protected operational contents excluded.

- `/root/hermes-research`: pre-audit commit `5df56a7`, nightly state at 08:00 CST. Main clean and aligned with existing origin/main before edits.
- `/root/hermes-workspace`: no commits today; dirty generated/UI/profile/test/backup work remains; 18 behind existing origin/main tracking ref.
- `/root/honcho`: no commits today; modified `uv.lock`, untracked bootstrap/service/test/backup files.
- `/root/ECC`: no commits today; modified `yarn.lock`.
- `/usr/local/lib/hermes-agent`: no commits today; clean detached HEAD.
- Other remotes not refreshed; no unrelated changes committed.
- Default plus inspected non-protected profile databases: no additional completed conversational work today beyond wiki regeneration and current audit. Executive/protected operational stores excluded.
- GitHub API `marketingaipros/hermes/issues?state=open&per_page=100`: HTTP 200, zero entries, no next page. Other trackers not checked.
- This audit's commit and push occur after collection; final hash and remote read-back verification are reported in briefing.

## Notion

- Hosted connector returned CONNECTION_REQUIRED. Existing environment credential enabled authorized direct read-only API access; no authorization changed.
- Fully paginated workspace search: 2,134 visible objects; zero edited since December 24 06:00 UTC. Results saved temporarily outside the repository.
- Direct Task List query: 2 rows, no further page. `(untitled)` To Do; `Take Fig on a walk` In progress. Last edited October 27, 2023.
- Direct Projects Database query: 8 rows, no further page. `Sales Team Agents` and `YouTube Upload Automation` In Progress, last edited March 24, 2026 (API UTC date).
- Old statuses are not proof of current priorities. No Notion records modified; priorities and ownership belong with `main_agent`.

## Limitations and follow-up

- Open: dashboard backend, update assessment, dirty repositories, inventory alignment, retention review and voice-note testing.
- Audit-retrieval skill patch staged for approval as `8cce9f4b`; not installed. No approval setting changed.
- No production fixes or protected Sentinel operational analysis performed.
- This report's own scheduler completion and Telegram receipt are checkable only after the run ends.
