# Hermes Needs Assessment

Reviewed: December 29, 2026, noon America/Chicago (18:00 UTC onward).
Scope: default-profile/general-host audit; documentation-only changes. Protected operational content excluded. No production, schedule, or Notion changes.

## Changes since previous check

Compared December 28 assessment and `6765a23:nightly-snapshot.md` (December 28 14:00 UTC) against `e6e8883:nightly-snapshot.md` (December 29 14:00 UTC), plus live general-runtime checks.

- No newly verified general-runtime regression or feature delivery. Snapshot version, model/provider, configuration, inventory and disk unchanged. Snapshot cache decreased from 949 MiB to 923 MiB; this alone is not a health improvement.
- Wiki regenerated at 06:00 CST: transcript confirms 222 sessions / 13,801 messages / 17 topics; nonempty 26,525-byte index verified. Nightly research snapshot committed at 08:00 CST.
- Gateway, wiki, Honcho and Workspace returned HTTP 200. Dashboard port 9119 still refuses connections. Zero failed systemd units; gateway warning-priority journal since local midnight empty.
- Disk remains 59% used / 39G available. RAM available sampled at 6,874 MiB versus yesterday's 6,899 MiB; swap unchanged at 440 MiB. Point-in-time samples do not establish a trend.
- Default database at initial collection: 373 sessions / 7,984 messages versus yesterday's 371 / 7,941. Audit activity contributes; counters are not completed-work evidence.
- Fully paginated Notion search: 2,134 visible objects, none edited today. Hosted connector still expired; existing authorized API credential supports read-only fallback.
- Research repository GitHub issues endpoint returned an empty array: no open issues at query time. Other repository issue trackers not checked.

## Open gaps

### Dashboard unavailable

Port 9119 remains connection-refused despite the UI bridge service running. No restart or repair attempted; running service state is not proof of endpoint health.

### Inventory/source mismatch

- Default state.db initial collection: 373 sessions / 7,984 messages.
- Default skills tree: 178 SKILL.md files.
- Nightly snapshot: 415 sessions / 172 skills.
- Today's wiki: 222 sessions / 13,801 messages / 17 topics, unchanged.

Fresh wiki generation does not establish complete profile coverage. Align inventory definitions and generator sources. Mixed-profile snapshot cron material is not default-profile health evidence.

### Uncommitted repository work

No commits today in Workspace, Honcho, ECC or installed Hermes before this audit. Workspace remains dirty and 18 commits behind its existing local origin/main tracking ref (not refreshed). Honcho retains modified uv.lock and untracked bootstrap/service/test/backup files; ECC retains modified yarn.lock. Installed Hermes clean. Unrelated changes not committed.

### Notion integration and stale task statuses

Hosted connector returned CONNECTION_EXPIRED. Existing authorized environment credential used for direct read-only API fallback; no authorization changes. Fully paginated search found 2,134 objects and 11 databases. Queries returned 2 Task List rows and 8 project rows:

- Sales Team Agents and YouTube Upload Automation: In Progress, last edited March 24, 2026 (API UTC date).
- Task List: (untitled) To Do; Take Fig on a walk In progress; both last edited October 27, 2023.

These stale labels do not establish current priorities. No Notion writes. Priority/ownership decisions belong with main_agent.

### Maintenance backlog

- Founder-approved Hermes update assessment; installed snapshot remains v0.22.3+22552.ga6d60ed. CLI advertisement does not establish upstream latest; no update performed.
- Retention review: snapshot auto-prune false, retention 90 days; no cleanup.
- Local STT end-to-end voice-note testing remains unverified.
- Email triage intentionally disabled, not today's active failure.
- Historical action-plan initial-push/nightly-scheduling checkboxes conflict with verified automation; not current pending tasks.
- Skill proposals are not installed merely because staged. Today's reusable audit reference staged as pending 3cb75c00 under skill-write approval.

## Coverage and outcome

Same-day timestamp query of default state.db found today's completed wiki regeneration and current audit only. Five general-purpose repositories checked; only research had a same-day pre-audit commit. No other conversational/product delivery established within this scope. Other profiles and protected operational work excluded.

All enabled default-profile jobs report last_status=ok and null last_error/last_delivery_error at collection. Previous briefing completed December 28 at 12:04:09 CST; this run cannot certify its own completion or Telegram receipt. Outcome: refreshed evidence, successful routine maintenance, persistent known gaps; no newly verified general-runtime regression.
