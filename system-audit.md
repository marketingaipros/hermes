# System Audit

Captured: December 25, 2026, approximately 12:00–12:06 CST (18:00–18:06 UTC).
Method: live read-only host/database/cron checks, git history, default-profile transcripts, authorized Notion API queries, GitHub issues API. Documentation-only repository edits; no production changes. Protected operational content excluded.

## Host and resources

- Host: `ai-hub-hermes`; Linux `6.8.12-41-pve`.
- Uptime at 18:01 UTC: 3 days 23 hours 39 minutes.
- Load: 1.21 / 0.82 / 0.75.
- Root `/dev/loop2`: 99G total, 55G used, 39G available; 59% used (rounded `df -h`).
- RAM (`free -m`, 18:01 UTC): 11,963 MiB total, 5,035 MiB used, 6,927 MiB available.
- Swap: 8,191 MiB total; 440 MiB used.
- Failed systemd units: 0.
- Yesterday: 6,963 MiB available RAM, 441 MiB swap used; disk unchanged. These are point-in-time readings.

## Hermes runtime

- Live `hermes --version`: `v0.22.3+22552.ga6d60ed (2026.9.24)`, stable, local `a6d60eda2aa6`.
- Install: `/usr/local/lib/hermes-agent`, clean detached HEAD. CLI reports Python 3.14.9 and OpenAI SDK 2.54.0.
- CLI advertises an update; latest upstream version was not independently established. No update performed.
- General snapshot configuration unchanged: default `gpt-6.1-sol` / `openai-codex`; memory Honcho; session auto-prune false, retention 90 days; local STT enabled. No end-to-end voice-note test.
- No credentials copied into artifacts or logs.

## Services/endpoints

- Gateway active; `127.0.0.1:8642/health`: HTTP 200.
- Tailscale active.
- Wiki `9090/`: HTTP 200.
- Honcho `8000/health`: HTTP 200.
- Workspace `4000/`: HTTP 200.
- Dashboard `9119/`: connection refused, persistent since previous check.
- Gateway warning-priority journal since December 25 06:00 UTC: no entries.
- No services restarted or settings changed. UI bridge not independently tested.

## Counters and wiki artifact

- Read-only default state.db at initial collection: 365 sessions / 7,800 messages; current run may increase these afterward.
- Default skills tree: 178 `SKILL.md` files.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Today's completed wiki transcript: 222 sessions / 13,801 messages / 17 topics, unchanged.
- `/root/hermes-wiki/site/index.html`: 26,525 bytes; mtime December 25 12:00:27 UTC (06:00:27 CST).
- Fresh generation and nonempty output verified. Complete cross-profile coverage remains unverified; these counters describe different inventories.

## Default-profile cron state

Source: `/root/.hermes/cron/jobs.json`; mixed-profile nightly cron content excluded from default health.

- Research sync `da88db09c058`: December 25 08:00:30 CST, ok, failure streak 0.
- Wiki regeneration `e441804c0f18`: December 25 06:00:39 CST, ok, failure streak 0.
- Wiki watchdog `c1df09012b9c`: December 25 12:00:18 CST, ok, failure streak 0.
- Briefing `77e7ff41d6d7`: previous completed run December 24 12:03:53 CST, ok, failure streak 0; last_error and last_delivery_error null. This run is in progress.
- Email triage `74cc581c0903`: disabled; retained error dates from May 25, not today's active service issue.
- No schedules created or changed.

## Nightly comparison

Compared `5df56a7:nightly-snapshot.md` (December 24 14:00 UTC) with `c96705d:nightly-snapshot.md` (December 25 14:00 UTC):

- General configuration, version, model, snapshot session/skill counts and disk unchanged.
- Rounded snapshot available RAM remains 6.7Gi; used RAM 4.9Gi → 5.0Gi.
- No newly verified default-profile regression. Persistent dashboard and inventory/source gaps remain.

## Repositories, sessions and issues

Day boundary: December 25 00:00 CST = 06:00 UTC. Checked general-purpose project repositories found under `/root` and installed Hermes; additional `/opt` discovery found only an excluded operational repository. Dependency/cache repositories excluded from project work.

- Research: pre-audit commit `c96705d`, nightly state at 08:00 CST. Main clean and aligned with existing origin/main before edits.
- Workspace: no commits today; dirty generated/UI/profile/test/backup work remains; 18 behind existing origin/main tracking ref.
- Honcho: no commits today; modified `uv.lock`, untracked bootstrap/service/test/backup files.
- ECC: no commits today; modified `yarn.lock`.
- Installed Hermes: no commits today; clean detached HEAD.
- Other remotes not refreshed; unrelated changes not committed. Protected operational repositories not inspected.
- Default database's sessions started/active today: completed wiki regeneration and this in-progress audit only. Wiki transcript verified real generator execution and artifact verification. Other profiles not reviewed today; no company-wide completion claim.
- GitHub API `marketingaipros/hermes/issues?state=open&per_page=100`: HTTP 200, zero entries, no pagination link. Other trackers not checked.
- Audit commit/push occur after collection; final hash and remote verification reported in briefing.

## Notion

- Hosted connector returned CONNECTION_EXPIRED. Existing environment credential enabled authorized direct read-only API access; no authorization changed.
- Fully paginated search: 2,134 visible objects; zero edited since December 25 06:00 UTC.
- Fully paginated Task List: 2 rows. `(untitled)` To Do; `Take Fig on a walk` In progress; last edited October 27, 2023.
- Fully paginated Projects Database: 8 rows. `Sales Team Agents` and `YouTube Upload Automation` In Progress, last edited March 24, 2026 (API UTC date).
- Old statuses are not proof of current priorities. No records modified. Priority/ownership decisions belong with `main_agent`.

## Follow-up and limitations

- Open: dashboard backend, approved update assessment, dirty repositories, inventory alignment, retention review and voice-note testing.
- Earlier skill proposal `8cce9f4b` carried forward without fresh approval-state verification. Today's audit evidence/Notion-title skill patch staged as `4a5e421b`, not installed; approval setting unchanged.
- No production fixes or protected operational analysis performed.
- This report's own scheduler completion and Telegram receipt can be checked only after the run ends.
