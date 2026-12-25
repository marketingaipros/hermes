# Hermes Needs Assessment

Reviewed: December 25, 2026, approximately noon America/Chicago (18:00–18:06 UTC).
Scope: general Hermes host/default profile. Documentation-only changes; no production changes or schedule changes. Protected operational content is excluded.

## Changes since the previous check

Compared `5df56a7:nightly-snapshot.md` (December 24, 14:00 UTC) with `c96705d:nightly-snapshot.md` (December 25, 14:00 UTC), yesterday's audit, and live state.

- **No newly verified default-profile regression.** Dashboard backend port 9119 still refuses connections. Gateway, wiki, Honcho and Workspace returned HTTP 200.
- **Maintenance succeeded again:** wiki rebuilt at 06:00 CST; research sync committed `c96705d` at 08:00 CST. Enabled default cron jobs have last_status=ok and zero failure streaks.
- **Briefing remains recovered:** December 24 completed at 12:03:53 CST with no recorded delivery error. This run cannot yet certify its own scheduler completion or Telegram receipt.
- Version/model unchanged: `v0.22.3+22552.ga6d60ed`, `openai-codex / gpt-6.1-sol`. CLI advertises an update; no upgrade performed or upstream release independently established.
- Snapshot sessions/skills remain 415/172; snapshot available RAM remains 6.7Gi. Root remains 59% used with 39G available.
- Direct default database at initial collection: 365 sessions / 7,800 messages, versus yesterday's 363 / 7,755. The current audit contributes to these counters; increases do not establish additional completed user work.

## Current gaps and carry-forward work

### Dashboard backend remains unavailable

Port 9119 refused today's probe. Other checked endpoints succeeded. No repair or restart attempted.

### Reporting inventories remain inconsistent

- Default database: 365 sessions / 7,800 messages at initial collection.
- Default skills tree: 178 `SKILL.md` files.
- Nightly snapshot: 415 sessions / 172 skills.
- Today's wiki generation: 222 sessions / 13,801 messages / 17 topics.

Wiki output is freshly generated and nonempty, not proof of complete profile coverage. Align inventory definitions and generator sources before comparing unlike totals. Mixed-profile snapshot cron content is not used for default-profile health.

### Existing repository work remains uncommitted

No commits today in Workspace, Honcho, ECC or installed Hermes before this audit.

- Workspace remains dirty and 18 commits behind its existing local origin/main tracking ref.
- Honcho retains a modified lockfile and untracked bootstrap/service/test/backup files.
- ECC retains a modified `yarn.lock`.

No unrelated work overwritten or committed; other remotes were not refreshed. These are carry-forward gaps, not new regressions.

### Notion task statuses remain stale

Hosted connector reports CONNECTION_EXPIRED; existing authorized direct read-only API access still works. Fully paginated search returned 2,134 visible objects with no edits since December 25 00:00 CST (06:00 UTC). Database queries returned 8 project rows and 2 Task List rows:

- `Sales Team Agents` and `YouTube Upload Automation`: In Progress, last edited March 24, 2026 (API UTC date).
- Task List: `(untitled)` To Do; `Take Fig on a walk` In progress, both last edited October 27, 2023.

These old labels do not establish current priorities. No Notion records or authorization changed. Priority and ownership decisions belong with `main_agent`.

### Maintenance backlog unchanged

- Founder-approved Hermes update assessment.
- Retention review: auto-prune false; retention configured for 90 days. No cleanup performed.
- Local STT end-to-end voice-note testing remains unverified.
- Email triage intentionally disabled, not an active failure today.
- Earlier audit-retrieval skill patch `8cce9f4b` remains an unverified carry-forward approval item. Today's evidence-boundary/Notion-title patch was staged as `4a5e421b`, not installed.

## Work and health verified today

- Wiki artifact: 26,525 bytes; modified December 25 at 12:00:27 UTC (06:00:27 CST).
- Today's default-profile sessions contain only completed wiki regeneration and this in-progress audit; no additional completed conversational work found there. Other profiles were not reviewed today.
- GitHub issues API returned zero open entries for `marketingaipros/hermes`; other trackers not checked.
- Gateway and Tailscale active; zero failed systemd units; no warning-priority gateway journal entries since local midnight.
- Live RAM: 6,927 MiB available; swap: 440 MiB used. These are point-in-time measurements, not a leak diagnosis.

Today's material change is another successful maintenance cycle and refreshed metrics, not a new feature delivery or newly discovered default-profile outage.
