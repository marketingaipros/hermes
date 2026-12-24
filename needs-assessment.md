# Hermes Needs Assessment

Reviewed: December 24, 2026, approximately noon America/Chicago (18:00–18:05 UTC).
Scope: general Hermes host/default profile; no production changes or schedule changes. Protected operational content is excluded from findings.

## Changes since the previous check

Compared `eec7b7c:nightly-snapshot.md` (December 23, 14:00 UTC) with `5df56a7:nightly-snapshot.md` (December 24, 14:00 UTC), yesterday's audit, and live state.

- **No newly verified default-profile regression.** Dashboard backend port 9119 still refuses connections; gateway, wiki, Honcho and Workspace each returned HTTP 200.
- **Briefing recovery holds:** December 23 completed at 12:05:24 CST with `last_status=ok`, zero failure streak, and no recorded delivery error. This run cannot yet certify its own scheduler completion or Telegram receipt.
- **Maintenance succeeded again:** wiki rebuilt at 06:00 CST; nightly research sync committed `5df56a7` at 08:00 CST. Default active cron jobs report success and zero failure streaks.
- Version/model unchanged: `v0.22.3+22552.ga6d60ed`, `openai-codex / gpt-6.1-sol`. CLI advertises an update; no upgrade performed or upstream version independently established.
- Snapshot sessions/skills remain 415/172; snapshot available RAM moved 6.8Gi → 6.7Gi. Root remains 59% used with 39G available.
- Direct default database now has 363 sessions / 7,755 messages at collection, versus yesterday's 361 / 7,716. The current audit contributes to these counters; this is not evidence of additional completed user work.

## Current gaps and carry-forward work

### 1. Dashboard backend remains unavailable

Port 9119 refused today's HTTP probe. Other checked endpoints succeeded. No service restart, installation or configuration repair attempted.

### 2. Reporting inventories remain inconsistent

- Default database: 363 sessions / 7,755 messages at collection.
- Default skills tree: 178 `SKILL.md` files, unchanged.
- Nightly snapshot: 415 sessions / 172 skills, unchanged.
- Today's wiki regeneration: 222 sessions / 13,801 messages / 17 topics, unchanged.

Wiki output is freshly generated and nonempty, not proof of complete profile coverage. Align inventory definitions and generator source selection before comparing unlike totals. The snapshot cron section is not default-profile scoped; default health findings use `/root/.hermes/cron/jobs.json` instead. Protected cross-profile details are omitted.

### 3. Existing repository work is still uncommitted

No new commits today in `/root/hermes-workspace`, `/root/honcho`, `/root/ECC` or the installed Hermes repository before this audit.

- Workspace remains dirty and 18 commits behind its existing local origin/main tracking ref.
- Honcho retains a modified lockfile and untracked bootstrap/service/test/backup files.
- ECC retains a modified `yarn.lock`.

No unrelated work overwritten or committed; other remotes were not refreshed. These are carry-forward gaps, not new regressions.

### 4. Notion task statuses remain stale

Fully paginated authorized read-only API search returned 2,134 visible objects and no edits since December 24 00:00 CST (06:00 UTC). Direct database queries returned 8 project rows and 2 Task List rows:

- `Sales Team Agents` and `YouTube Upload Automation`: In Progress, last edited March 24, 2026 (API UTC date).
- Task List: `(untitled)` To Do; `Take Fig on a walk` In progress, both last edited October 27, 2023.

These old labels do not establish present-day priorities. No Notion records changed. Current company priorities and ownership belong with `main_agent`.

### 5. Maintenance backlog unchanged

- Founder-approved Hermes update assessment.
- Retention review: auto-prune is false; retention is configured for 90 days. No destructive cleanup.
- STT enabled with local provider; end-to-end voice-note testing still unverified.
- Email triage remains intentionally disabled, not an active failure today.
- Audit retrieval skill improvement submitted for approval (`8cce9f4b`); staged, not installed.

## Work and health verified today

- Wiki artifact: 26,525 bytes, modified December 24 at 12:00:31 UTC (06:00:31 CST).
- No additional completed conversations found in default and inspected non-protected profile session stores outside wiki regeneration and the current audit.
- Notion: no pages edited today. GitHub issues API: zero open issues returned for `marketingaipros/hermes`; other trackers not checked.
- Gateway and Tailscale active; zero failed systemd units; no warning-priority gateway journal entries since local midnight.
- Live RAM: 6,963 MiB available; swap: 441 MiB used. Point-in-time figures do not diagnose a leak.

Today's material change is another successful maintenance cycle and current metrics, not a new feature delivery or newly discovered outage.
