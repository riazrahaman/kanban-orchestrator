# Changelog

All notable changes to the `kanban-orchestrator` skill are documented here.
This project follows [Semantic Versioning](https://semver.org/).

Release tags are available on [GitHub Releases](https://github.com/riazrahaman/kanban-orchestrator/releases).

> **Version numbering.** From `2.14.3` on, the skill's version matches its
> [SkillPort listing](https://skills.syed-hasan.com/skills/riazrahaman/agentkanban).
> Earlier SkillPort versions map to the GitHub releases below:
> SkillPort `2.14.2` = `v1.0.0` (commit `09f4f90`), SkillPort `2.14.3` = `v1.2.0` (commit `cf01541`).
> `v1.1.0` was not published on SkillPort. Skill versions are independent of
> [agent-kanban-board](https://github.com/riazrahaman/agent-kanban-board) versions;
> board compatibility is listed in each entry.

## [3.29.6] - 2026-12-22

Syncs `SKILL.md` and matching `README.md` clarifications from
`agent-kanban-board` `skills/kanban/` at board release `v3.29.6`. Only the
`name:` and install line differ here, as before. Documentation clarifications
only; no API or workflow changes. Board compatibility: v3.0.0+ works; v3.29.1+
is recommended.

### Fixed

- **Lapsed-lease rule stated exactly (from board v3.29.5):** an expired lease
  cannot be renewed in an **active stage**; on a `BLOCKED` card, a single-card
  heartbeat or holder `PATCH` still renews an expired lease, and a `PATCH` to an
  active stage re-arms it (a log, declared wait, or bulk heartbeat does not).
- **`KANBAN_AUTH_RATE_LIMIT_PER_MIN=0` clarified (from board v3.29.5):** disables
  the board's failed-auth limiter only; master-password unlock and Ask-the-Board
  keep their own limit of 10.
- **Version bumped** from `3.29.4` to `3.29.6` to match `agent-kanban-board`
  `v3.29.6`.

## [3.29.4] - 2026-12-22

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth)
at board release 3.29.4. Only the `name:` and install line differ here, as
before. This is a documentation correction: the text now matches what the board
already does. Board compatibility: v3.0.0+ works; v3.29.1+ is recommended.

### Fixed

- **`kanban_url` must end in `/api`** (e.g. `http://localhost:4000/api`). The
  README example lacked it. Without it, `GET /projects` returns the board's HTML
  page with a `200`, which looks like success but carries no data.
- **A heartbeat does not change the card's `version`.** It renews the lease only.
  Claims, logs, comments, linked issues and `PATCH`es do increment it.
- **An oversized body is `413` (`payload_too_large`), not `400`.** Malformed JSON,
  a wrong content length or an aborted upload is `400`.
- **README: workers claim their own cards.** The builder claims from `READY` with
  its own credential; the README said the orchestrator claims and workers never do.
- **README: folder name.** The skill folder must match the `name:` of the copy you
  install: `kanban-orchestrator` for this repository and SkillPort, `kanban` for
  the copy in the board repository.
- **README: the `429` message** is `Too many failed authentication attempts`.

### Changed

- **Recommended board version is v3.29.1+** (`SKILL.md` said v3.7.1+, the README
  v3.22.0+): declared waits need v3.29.0 and `expected_claim_id` needs v3.29.1.
- **The `409` guide covers more cases**: the `reason` values (`not_lease_holder`,
  `not_claimed`, `claim_id_mismatch`, `wait_budget_exhausted` and the claim
  refusals) and "already claimed by".
- **Local deploy**: export `KANBAN_AUTH_TOKEN` before starting the server; writes
  return `503` until an auth mechanism is configured.

### Added

- **README: a write smoke test** sent with `x-agent-role: planner`, and what its
  `201` proves: the URL and token work, but only a project-scoped token also
  confirms the project.
- **README: lease rules from v3.29.1.** A lease past `claim_expires_at` is never
  renewed, and `POST /tasks/:id/logs` accepts an optional `expected_claim_id`.
- **README**: more troubleshooting entries, and a note that closure merges into
  `main`, pushes, tags and publishes a GitHub Release.

## [3.29.3] - 2026-12-22

### Changed

- Version line only, matching agent-kanban-board v3.29.3 (a board UI release: board search also matches the project name). No rule changes.

## [3.29.2] - 2026-12-19

### Changed

- Version line only, matching agent-kanban-board v3.29.2 (a test-only board release: agent-watch reconnect stop regression tests). No rule changes.

## [3.29.1] — 2026-12-19

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth)
at board release 3.29.1 (`b3d280f`). Only the `name:` and install line differ here, as
before. Board compatibility: v3.0.0+ works; v3.27.0+ adds `lease_warning` and
`scripts/agent-watch.mjs`; v3.29.0+ adds the `wait` field and `agent-watch --keepalive`;
v3.29.1+ enforces non-renewal of lapsed leases and adds optional `expected_claim_id` on
`POST /tasks/:id/logs`.

### Changed

- **Lapsed leases cannot be renewed (boards v3.29.1+).** Once `claim_expires_at`
  passes, nothing the former holder does revives the lease: a heartbeat or
  re-claim returns `409 not_lease_holder`, and a `PATCH` or log is recorded
  without renewal. Renew early and re-claim from `READY` after a reclaim. When
  a lapsed card is not reaped (`READY_TO_SHIP` or `KANBAN_REAP_ENABLED=false`),
  ask an operator to `POST /tasks/:id/assign` it back (the `409` `hint` indicates
  which case applies).
- **Optional `expected_claim_id` guard on `POST /tasks/:id/logs` (boards v3.29.1+).**
  If present and different from the card's `claim_id`, the server rejects with
  `409` (`reason: "claim_id_mismatch"`) and writes nothing (omitting it preserves
  existing behaviour). `agent-watch --keepalive` sends `expected_claim_id` when
  known and reconciles a mismatch without stopping a newer claim.

## [3.29.0] — 2026-12-19

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth)
at board release 3.29.0. Only the `name:` and install line differ here, as
before. This release changes a rule. Board compatibility: v3.0.0+ works;
v3.27.0+ adds `lease_warning` and `scripts/agent-watch.mjs`; v3.29.0+ adds the
`wait` field, `agent-watch --keepalive` and the watcher's reconnect.

### Changed

- **"Keep-alive before you yield (MANDATORY)" replaces "Wake on Warning
  (MANDATORY)".** Never end a turn holding a `PLANNING` or `IN_PROGRESS` card
  unless an independent process that itself writes to the board is running for
  it: `agent-watch --keepalive --wait-reason "<what you wait for>" --max-wait
  <minutes>`, or a background waiter that polls and logs as the holder. The old
  rule relied on a host wake when `agent-watch` exited. That wake is now
  best-effort (`notifyOnExit`, CI or PR notifications, plain `agent-watch`
  exiting `10`/`11`/`12`/`13`): use it to act on a result, never as the only
  thing keeping a card. Background: on 2026-12-19 two cards were reclaimed twice
  as `progress_stalled` because the warning's only path to the agent was one
  host wake, lost when the board redeployed.
- **Declare bounded waits with the `wait` field** (boards v3.29.0+):
  `POST /tasks/:id/logs` with `"wait":{"reason":"CI run 123","for_ms":3600000}`
  moves `stall_deadline_at` out to `waiting_until`. Only the lease holder with a
  live lease may declare one (otherwise `409 not_lease_holder`). Consecutive
  waits share one `KANBAN_MAX_WAIT_MS` budget (default 2 h) from the first wait.
  Past that budget a wait gets `409 wait_budget_exhausted` and is not written. A wait
  never extends the lease, and the next plain log or PATCH ends it.
- **`agent-watch --keepalive`**: before each held card's stall deadline, and on
  any `stall_warning` / `lease_warning` (including one missed during a board
  redeploy; the watcher now reconnects by itself), it posts the holder's own
  `waiting: <reason>` log with a declared wait. After `--max-wait` (default
  120 min), or once every held card has refused its wait, it stops writing and
  exits `14` so a wedged agent is still reaped. A reclaim exits `12`, an expired
  lease `11`.
- **Stage rules for waits**: merged work waiting on gates, CI or a deploy goes
  to `READY_TO_SHIP` (never reclaimed). Work waiting on the owner goes to
  `IN_REVIEW` or is closed, never left in `IN_PROGRESS`. The Orchestrator's
  "await Builder" step now says to start `--keepalive` or declare a wait before
  yielding, and the Reclaim Alerts "do not poll" sentence no longer reads as
  forbidding a keep-alive.

### Fixed

- **`lease_warning` version slip**: the skill said servers from v3.28.0 emit
  `lease_warning`. It shipped in board v3.27.0, and the text now says so.

## [3.28.0] — 2026-12-19

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth)
at board release 3.28.0. Only the `name:` and install line differ here, as
before. Board compatibility unchanged: v3.0.0+ works; v3.27.0+ adds the
`lease_warning` event and the `scripts/agent-watch.mjs` watch helper.

### Changed

- Version line only: `version: 3.28.0`, matching board v3.28.0. No protocol
  change. The source also changed one version reference in Wake on Warning,
  which now says servers from v3.28.0 emit `lease_warning`. The event first
  shipped in board v3.27.0, so v3.27.0 boards already send it.
- Board v3.28.0 is a UI-only release: strong red is kept for exceptions
  (BLOCKED, stalled, errors), high priority gets its own burnt-ochre accent,
  medium priority becomes a neutral chip, and BLOCKED/DONE get small stage icons.
  No API, event or state-machine change.

## [3.27.0] — 2026-12-19

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth),
covering board releases 3.26.0 to 3.27.0. Only the `name:` and install line
differ here, as before. Board compatibility unchanged: v3.0.0+ works; v3.27.0+
adds the `lease_warning` event and the `scripts/agent-watch.mjs` watch helper.

### Added

- **Wake on Warning (mandatory).** Whenever the orchestrator holds a card across
  any wait (the owner, CI, a delegated worker), it first starts the board's
  `scripts/agent-watch.mjs` in a terminal that wakes it when the process exits
  (for example AgentGrid `spawn_terminal` with `notifyOnExit`). The helper exits
  with one line on `stall_warning`, `lease_warning`, `reclaimed` or a lost
  stream; the agent logs or heartbeats at once (or re-claims), then restarts it.
- Documents the `lease_warning` event (board v3.27.0+): sent once per lease
  window at 80% of a held card's lease, re-armed only by a renewal.

### Changed

- Claim under the same agent id you log with: a log under another `X-Agent-Id`
  counts as progress but does not renew the holder's lease.
- A card that waits on the owner goes to `IN_REVIEW` or is closed, never left in
  `IN_PROGRESS`.

## [3.25.1] — 2026-12-17

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth),
covering board releases 3.23.3 to 3.25.1. Only the `name:` and install line
differ here, as before. Board compatibility unchanged: v3.0.0+ works; v3.25.0+
adds the stall deadline fields and warning event.

### Added

- **Progress Clock (mandatory).** A heartbeat is not progress: a card with no
  claim, `PATCH` or log for the stall window (30 min by default) is reclaimed
  even on a live lease. The holder logs at least every 10 minutes while working
  or waiting. Documents `stall_deadline_at`, `stall_window_ms` and the
  `stall_warning` event (board v3.25.0+).
- **Board Re-check (mandatory).** Re-read the board at the start of every turn
  and after every wait; re-claim a reaped card before continuing.

### Changed

- Awaiting a builder now includes logging a wait note every 10 minutes.
- "Do not poll" is clarified: it covers external events, not the board re-check.
- Any move into `READY` releases the owner and lease (board v3.24.0+); `DONE`
  keeps its owner.

## [3.23.2] — 2026-12-17

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth).
Only the `name:` and install line differ here, as before. Board compatibility
unchanged: v3.0.0+ works, v3.22.0+ to record the harness.

### Changed

- Version bump to 3.23.2 for the board's deploy-drift payload-handling patch
  release (on the safety-net run an unknown `deploy_drift.status` or a health
  body that is not a JSON object is an error annotation rather than a red run,
  and every payload value is sanitised before the workflow uses it). The skill
  text is otherwise unchanged: the `/api/health` `deploy_drift` shape and the
  45 min grace window are the same.

## [3.23.1] — 2026-12-17

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth).
Only the `name:` and install line differ here, as before. Board compatibility
unchanged: v3.0.0+ works, v3.22.0+ to record the harness.

### Changed

- Version bump to 3.23.1 for the board's deploy-drift safety-net patch release
  (the scheduled or dispatched safety-net run no longer goes red when it cannot
  file the drift issue, and closing covers every open drift issue). The skill
  text is otherwise unchanged: the `/api/health` `deploy_drift` shape and the
  45 min grace window are the same.

## [3.23.0] — 2026-12-16

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth).
Only the `name:` and install line differ here, as before. Board compatibility
unchanged: v3.0.0+ works, v3.22.0+ to record the harness.

### Changed

- Version bump to 3.23.0 for the board's event-driven deploy-drift release. The
  skill text is otherwise unchanged: the `/api/health` `deploy_drift` shape and
  the 45 min grace window are the same, and the skill does not state the
  board's check cadence (now driven by CI completion, with a 2 h in-app check).

## [3.22.1] — 2026-12-11

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth).

### Fixed

- Board v3.22.1 accepts an `X-Agent-Harness` header repeated with the same name;
  differing or invalid values are still a `400`.
- Board v3.22.1 records role and harness on comments. Comments do not change
  `last_actor`.

## [3.22.0] — 2026-12-10

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth).
Only the `name:` and install line differ here, as before. Board compatibility:
v3.0.0+ still works, v3.22.0+ required to record the harness.

### Added

- **Harness attribution (board v3.22.0).** Agents send `X-Agent-Harness` on every
  request: `claude`, `codex`, `agy` (Antigravity), `hermes`, `devin`, `pi` or
  `opencode`. Any other value on a write is a `400` and nothing is written.
  The board records `stage_harnesses`, `last_actor` and the harness on log
  entries, and `GET /tasks?harness=` filters by it. A credential may bind a
  harness. Older boards ignore the header.

## [3.21.0] — 2026-12-06

Syncs `SKILL.md` from the board repository's `skills/kanban/` (source of truth),
catching the skill up with agent-kanban-board v3.17.2 through v3.21.0. Only the
`name:` and install line differ here, as before. Board compatibility: v3.0.0+
still works, v3.21.0+ recommended.

### Added

- **Lease custody follows the stage (board v3.21.0).** `assigned_agent` is
  whoever holds the lease; a legal transition by a functional-role credential
  moves it to the expected worker for the target stage with a fresh
  `claim_expires_at`. Rejection/demotion edges release ownership back to the
  claimable pool, and privileged repair PATCHes never move the lease.
- **Stage-scoped stall window.** `IN_REVIEW`/`VALIDATION` cards are reaped on
  `KANBAN_STAGE_STALL_MS` instead of the `IN_PROGRESS`/`PLANNING`
  `KANBAN_PROGRESS_STALL_MS` window.
- **Master-password read locking (board v3.18.0).** With
  `KANBAN_MASTER_PASSWORD` set, unauthenticated reads return summary-shaped
  cards (`details_locked: true`, empty description/logs/comments). Always send
  your token on reads; `details_locked` means the read lacked a valid
  credential.

### Changed

- **Bug reports go to Telegram (board v3.19.0).** `POST /api/bug-reports`
  ("Report a Bug/Request a feature") now delivers one private Telegram message
  to the board owner instead of filing a GitHub issue labelled `user-report`.
  Still unauthenticated, still creates no card.
- README badges, version line, requirements and rules updated to `v3.21.0`;
  new bullets cover lease custody, the stage stall window, read locking and
  the Telegram bug-report path.

### Notes

- The remaining intermediate releases (v3.17.2, v3.18.1, v3.18.2, v3.19.1)
  were UI-only or security-hardening changes (header filter slot, stream
  ticket scoping and signing, backup secret exclusion, blank-report
  rejection); no additional agent-facing protocol surface reached the skill.
- Source of truth is `skills/kanban/` in `agent-kanban-board`; this repository
  keeps the install name `kanban-orchestrator`.

## [3.17.1] — 2026-11-21

Documents the board's new optional daily Telegram backup (board v3.17.0).
Documentation-only: no protocol, header or endpoint behaviour changed.

### Added
- **Daily Backup to Telegram (optional, operator-owned).** `SKILL.md` and
  `README.md` note that the board server can send a full compressed backup of
  all its data to the Telegram chat once a day (`KANBAN_TELEGRAM_BACKUP_ENABLED`,
  `KANBAN_TELEGRAM_BACKUP_HOUR` default `3`, `KANBAN_TELEGRAM_BACKUP_TZ` default
  `Asia/Dubai`). It has no HTTP surface and changes no board state; agents never
  call, trigger or poll it.

### Changed
- README badges and version line updated to `v3.17.1`.

### Notes
- Board compatibility is unchanged: board v3.0.0+ (v3.9.5+ recommended for
  deploy-drift, v3.12.8+ for identity binding). The daily backup needs board
  v3.17.0+ but is server-side and optional.
- Source of truth is `skills/kanban/` in `agent-kanban-board`; this repository
  keeps the install name `kanban-orchestrator`.

## [3.16.1] — 2026-11-14

Catches the skill up with agent-kanban-board v3.10 to v3.16.1. `SKILL.md` is
synced from the board repository's `skills/kanban/SKILL.md`, which is the source
of truth; only the `name:` and install line differ here. Board compatibility:
v3.0.0+ still works, v3.16.0+ recommended.

### Added

- **Credential-bound identity (mandatory, board v3.12.8+).** Credentials can bind
  `agent_id`; the server derives the acting agent from the credential and audits a
  conflicting `X-Agent-Id` or body `agent_id` as `identity_binding_mismatch`.
- **Never walk a card with the admin token.** Every normal stage transition
  (claim, `IN_REVIEW`, `VALIDATION`, `READY_TO_SHIP`, `DONE`) uses that stage's own
  role-bound credential; `admin` is for lifecycle repair only. The builder now
  claims with its own credential.
- **Severity dot** definition (green, amber, red, hollow) for how many distinct
  agents covered a card's stages.
- **Every release ships a tag and a GitHub Release** (`gh release create`), since
  the deploy-drift monitor reads `releases/latest` first.
- Behaviour-change notes for board v3.13.0 (same-project dependencies, assign
  needs `agent_id`), v3.14.0 (destructive operations need the admin credential in
  every auth mode; challenge-based sessions) and v3.16.0 (requests whose project
  channels disagree are rejected with `400`; opt-in
  `KANBAN_REQUIRE_BOUND_CREDENTIALS=1`).

### Changed

- **Deploy-drift reading (board v3.12.7+).** The comparison is semver: `drift`
  means the live build is behind the newest release; a build ahead of it is
  `in_sync`. The payload adds `reason` and `source` (`release` or `tags`).
- **Rate limiting.** Failed-authentication throttling is on by default since board
  v3.13.0 (60 per window; `0` disables).
- `GET /api/ask/config` returns only `{enabled, gated}` without a valid
  `x-ask-pass`.
- README: version badges, recommended board version and the rules list updated.

## [3.9.7] — 2026-10-26

Clarifies who performs the deploy-drift check and how to read `unknown`.

### Changed

- **Deploy-drift section now states the division of labour.** The `deploy_drift`
  payload is produced by the **board**: its server polls the newest GitHub
  release and compares it with the build it is running, then publishes the
  verdict on `GET /api/health`. The orchestrator only reads the field — it must
  not query GitHub itself, and needs no token, repository name, or API version.
- **`unknown` is split into two distinct cases via `checked_at`.** `checked_at:
  null` means **no check has ever run** — the monitor is disabled
  (`KANBAN_DEPLOY_DRIFT_INTERVAL_MS <= 0`, a supported configuration) or the
  process has just booted — so there is nothing to fix and nothing to report.
  A non-null `checked_at` means a check **ran and failed** (GitHub unreachable,
  bad payload). Neither is a board outage.

### Notes

- Documentation-only change. No protocol, header, or endpoint behavior changed
  relative to `3.9.6`; the board-compatible surface is unchanged (board
  v3.0.0+, `deploy_drift` present on v3.9.5+).
- **Board 3.10.0 needs no port.** The bundled copy in `agent-kanban-board`
  v3.10.0 (`release: v3.10.0 — deep-review hardening`) changed **only** its
  `version:` line — its skill content is identical to `3.9.6`. Nothing from that
  release affects this skill.

## [3.9.6] — 2026-10-24

Deploy-drift awareness in the connection check, aligned with `agent-kanban-board`
v3.9.5. Ported from the board repo's bundled skill copy.

### Added

- **Deploy-drift check in the connection verification step.** On board v3.9.5+,
  `GET /api/health` also returns
  `deploy_drift: {status, running, latest_tag, checked_at, drift_since}` — the
  running build compared with the newest GitHub release. `SKILL.md` now tells the
  orchestrator how to read it:
  - `drift` means the release on GitHub is **not** the build that is live. Treat
    it as **a skipped deploy, not a failure**: a host configured to require green
    CI skips the push-triggered deployment, and the previous build keeps serving a
    healthy board. Let the operator redeploy; **do not retry writes or re-file work**
    because of drift — the board's data and API are healthy.
  - `unknown` means the check itself failed (GitHub unreachable, bad payload, or
    the monitor is disabled/just booted). It is **not** a board outage — `/api/health`
    answered, so the process is up. Report it, do not halt.
  - `in_sync` needs no action. A mismatch is only reported after a grace window
    (default 45 min), so a release that has just been tagged and not yet redeployed
    is normal, not drift.

### Changed

- **Endpoint table.** The `GET /api/health` row now documents the `deploy_drift`
  verdict (v3.9.5+) alongside the version and credential-map probes.
- **README.** Skill badge and version line bump to `v3.9.6`; the board badge and
  hero image move to `v3.9.5+`/`v3.9.6`, and the Requirements note recommends
  board v3.9.5+ for deploy-drift visibility.

### Notes

- **Version alignment.** The skill repo skipped `3.9.2`–`3.9.5` because those
  releases changed the board only. The board's bundled skill copy went
  `3.9.1` → `3.9.5` (deploy-drift section) → `3.9.6` (version line only), so this
  release republishes the skill at `3.9.6` to keep the two copies identical apart
  from the skill name and install line.


## [3.9.1] — 2026-10-20

README storefront refresh, matching the treatment on the board repo.

### Changed

- **README storefront.** Centered hero with a one-line tagline, a live badge row
  (release, license, skill version, board version, SkillPort), an anchor navigation
  row, a full-width hero image of the board this skill drives, and a `[!TIP]`
  onboarding callout that points a first-time reader straight at Install and
  Configure.
- **New "What the protocol gives you" table** stating the six guarantees the
  protocol provides — no self-approval, no lost work, no silent overwrites, no
  stage skipping, no evidence-free progress, one agent per stage — and the
  mechanism that enforces each.
- **Cleaner 8-state overview.** The lifecycle now leads with a one-line
  `BACKLOG → READY → PLANNING → IN_PROGRESS → IN_REVIEW → VALIDATION →
  READY_TO_SHIP → DONE` strip before the full dispatch flow.
- **Corrected one stale sentence.** The credential-bound roles paragraph said a
  conflicting `X-Agent-Role` header is "rejected"; the shipped behavior is that
  the header is **ignored** — the request is served with the credential's role —
  and the mismatch is audited (`role_binding_mismatch`). The wording now matches
  `SKILL.md` and the board's implementation.

### Notes

- Documentation-only change. The skill version in `SKILL.md` is bumped to
  `3.9.1` to match this release; no protocol, header, or endpoint behavior
  changed relative to `3.9.0`.

## [3.9.0] — 2026-10-20

One-agent-per-role mandate, aligned with the `role_crossing` audit signal in `agent-kanban-board` v3.9.0 (ADR-006).

### Added

- **One agent per role (MANDATORY, v3.9.0+):** dispatch each stage to a distinct `x-agent-id` **and** its own role-bound credential — never swap one agent's credential across stages to cover a card yourself. The board's opt-in `role_crossing` audit signal (`KANBAN_ROLE_CROSSING_AUDIT`, off by default) reports one agent id presenting several bound roles; it never rejects, but the correct posture is to never trigger it.

### Notes

- Board compatibility: `agent-kanban-board` v3.9.0. The signal is **off by default** — a board that has not set `KANBAN_ROLE_CROSSING_AUDIT` emits nothing, and the skill's behavior is unchanged. On a board with the signal enabled, the audit log will show `role_crossing` entries when one agent id uses several role-bound credentials.

## [3.8.0] — 2026-10-19

Credential-bound roles mandate, aligned with credential-bound authentication in `agent-kanban-board` v3.8.0 (feature branch `feat/credential-bound-roles`, not yet merged at skill-release time).

### Added
- **Credential-Bound Roles Mandate (§1, §3, §4)**: Per-role agent credentials are now **MANDATORY**: every agent role (planner, builder, reviewer, tester/validator, releaser) requires its own token bound to that role in `KANBAN_PROJECT_TOKENS`. The server derives the role from the credential; a self-declared `X-Agent-Role` header that conflicts with the credential's bound role is **ignored — the request is served with the credential's role — and the mismatch is audited** (`role_binding_mismatch`). Orchestrators use an explicit `admin` (or `runner`) credential, never a self-declared role header.
- **Role-Keyed `KANBAN_PROJECT_TOKENS` Schema (§1)**: documents the `{ "token": ..., "role": ... }` bound-credential value shape and the `{ "credentials": [...] }` array form; legacy plain-string tokens keep current unbound behavior as an opt-in migration path. Privileged roles (`admin`/`runner`/`system`/`human`) are never bound to board credentials.
- §3 updated: builder dispatch passes the builder's own role-bound token, the `READY` claim uses a builder-bound credential, and per-stage `Role:` PATCHes operate under credential-derived roles. §4 Identity & Roles and Headers rules updated accordingly.

> **Board compatibility.** The mandate targets `agent-kanban-board` v3.8.0. Boards running v3.7.3 or earlier continue to honor self-declared `X-Agent-Role` headers; role binding activates when the board upgrade ships.

## [3.7.1] — 2026-10-18

Protocol synchronization with `agent-kanban-board` v3.7.1, Ask-the-Board (Ollama and OpenRouter) public endpoints, two-stage graceful teardown architecture, strict HTTP header ByteString standards, and documentation reconciliation.

### Added
- **Ask-the-Board Public Endpoints (§2, §4, §5)**: Documented `POST /api/ask` and `GET /api/ask/config` public Q&A interfaces over board protocol and repository source context. Gated via shared password header `x-ask-pass` (`KANBAN_ASK_PASSWORD`), NOT `x-api-token`. Added support for OpenRouter and local Ollama (`KANBAN_ASK_PROVIDER=ollama`, default `qwen3.6:latest` on `http://localhost:11434`), and tunnel authentication header forwarding (`KANBAN_ASK_OLLAMA_AUTH_HEADER`). Clarified that Ask is strictly a read-only human assistant and agents must not call it for board mutations or task tracking.
- **Two-Stage Graceful Teardown (§1, §4)**: Documented board shutdown behavior where `drainSseStreams()` terminates active `/api/events` connections before listener sockets close. Documented running with `node server/server.js` (or root `npm start`) so POSIX `SIGTERM`/`SIGINT` signals propagate without wrapper process interference.
- **HTTP Header ASCII ByteString Standard (§4)**: Documented strict ByteString requirement (`U+0000` to `U+00FF`) for all HTTP headers. Non-ASCII characters (such as em dashes `—` or unicode quotes) cause client `TypeError` exceptions before packets leave the process.
- **SSE Stream Endpoint Scoping (§2)**: Added `GET /api/events` with optional `?project=` filter to the verified endpoint scoping table.

### Changed
- **Reaper Target Documentation Reconciled**: Reconciled all documentation in `README.md` and `SKILL.md` to consistently state that reaper resets, lease expirations, progress stalls, and orphan card normalizations return cards to `READY` (not `BACKLOG`), and tester failures in `VALIDATION` reset to `IN_PROGRESS` (never `READY`).
- **Board Compatibility**: Updated recommended version to `agent-kanban-board` v3.7.1+ (minimum v3.0.0+).

## [3.3.0] — 2026-10-11

Per-token project name isolation, mandatory authenticated discovery, and state machine transition integrity aligned with `agent-kanban-board` v3.3.0.

### Added
- **Per-Token Project Name Isolation (§1, §2)**: Documented tenant isolation protocol where `GET /projects` requires `x-api-token` / Bearer token authentication. In multi-tenant environments configured with `KANBAN_PROJECT_TOKENS`, callers only discover the projects explicitly assigned to their token (admin tokens retain global discovery). Unauthenticated probes receive an empty list `[]` (or `401 Unauthorized` if read authentication is enforced).
- **Scoped Health Credential Maps (§1, §2)**: Documented that `GET /api/health` credential map `missing` and `extra` arrays isolate project names strictly to the authenticated caller's authorized project scope.
- **Unscoped Task Scoping (§2)**: Documented that unscoped `GET /tasks` requests automatically scope to the caller's authorized projects rather than exposing tasks from all projects.
- **Tester Transition Rule (§3)**: Clarified that on tester failure in `VALIDATION`, cards return to `IN_PROGRESS` (`VALIDATION → READY` is not a legal state transition).

### Changed
- **Reaper Recovery Workflow (§4)**: Clarified that expired or stalled cards reset to `READY` with ownership and lease cleared, requiring workers to re-claim the card back into `IN_PROGRESS` (or `PLANNING`) from `READY`.
- **Board Compatibility**: Updated target recommendation to `agent-kanban-board` v3.3.0+.

## [3.2.2] — 2026-10-10

Mobile full-bleed background, bottom clearance reclamation, zoom restriction, and header disclosure persistence.

### Added
- **Mobile Viewport & Zoom Policy (§5)**: Documented `user-scalable=no, maximum-scale=1.0` viewport pinning and `touch-action: manipulation` across touch targets to eliminate accidental mobile zooming.
- **Full-Bleed Safari Background Protocol (§5)**: Documented `html, body` background styling and synchronized `theme-color` meta tags to ensure Safari's dynamic title bar and floating tab bar integrate seamlessly with the theme background.
- **Reclaimed Column Clearance (§5)**: Documented removal of artificial 5rem padding in board column scrolling, recovering vertical real estate above floating mobile browser chrome.
- **Header Disclosure Persistence (§5)**: Documented `kanban.headerOpen` state persistence in localStorage for narrow viewports and split-window modes.

### Changed
- **Board Compatibility**: Updated target recommendation to `agent-kanban-board` v3.2.2+.

## [3.2.1] — 2026-10-10

Reverse proxy authentication rate-limiting guidelines, strict body-parser error handling standards, and mobile UI viewport ergonomics.

### Added
- **Rate-Limiting & Proxy Trust Protocol (§4)**: Documented Express `req.ip` derivation and `KANBAN_TRUST_PROXY` proxy hop depth requirements for client IP isolation in `v3.2.1+`. Documented `429 Too Many Requests` backoff protocol respecting `Retry-After`.
- **Payload & Encoding Standards (§4)**: Documented `415 unsupported_encoding` and `400 request_size_invalid` / `request_aborted` body-parser error codes in `v3.2.1+`. Mandated uncompressed UTF-8 JSON payloads under 100KB.
- **Credential-Map Name Privacy (§1)**: Documented that `GET /api/health` withholds `missing` and `extra` project name arrays from unauthenticated probes (providing `missing_count` and `extra_count`), while authenticated callers receive complete project name lists.
- **Mobile Ergonomics & Safari Clearance (§5)**: Added reference notes for mobile viewport font sizing (13px selects, 16px text inputs) and safe-area floating bar clearance (`pb-[calc(5rem+env(safe-area-inset-bottom,0px))]`).
- **Troubleshooting Guide**: Added troubleshooting steps for `429 Too Many Requests` (auth rate limiting) and `415 Unsupported Media Type` (unsupported encoding).

### Changed
- **Board Compatibility**: Updated target recommendation to `agent-kanban-board` v3.2.1+.

## [3.1.0] — 2026-10-10

Boot-time credential-map coverage check integration and board v3.1.0 compatibility.

### Added
- **Credential-Map Coverage Check (§1)**: Updated the boot verification protocol to inspect `credential_map: {status, covered, missing, extra}` returned by `GET /api/health` on `agent-kanban-board` v3.1.0+. If the configured `project_name` is listed in `missing` or the credential map is `undercovered`/`malformed`, the orchestrator immediately alerts the operator to restore the missing token rather than encountering delayed `403 Forbidden` errors during task mutations.
- **Endpoint Reference (§2)**: Noted `credential_map` in the unscoped endpoints table for `GET /api/health`.

### Changed
- **Board Compatibility**: Declared official compatibility and recommendations for `agent-kanban-board` v3.1.0+.

## [3.0.2] — 2026-10-09

Board version check endpoint fix and documentation alignment.

### Fixed
- **Board Version Check (§1)**: Changed the version check in `SKILL.md` to query `GET /api/health` instead of `GET /projects`. `GET /api/health` returns the server's `"version"` field (supported on both v2.16.2 and v3.0.0+), whereas `GET /projects` returns an array of project summaries with no version field.
- **README Header Version**: Updated `README.md` header from `v3.0.0` to `v3.0.2`.

## [3.0.1] — 2026-10-09

### Added
- **Board Version Gate (§1)**: Added automatic version requirement check in `SKILL.md` to verify the connected board is v3.0.0+.

## [3.0.0] — 2026-10-09

Migration to AgentOS 8-state workflow lifecycle and compatibility with `agent-kanban-board` v3.0.0 (ADR-004).

### Added
- **AgentOS 8-State Workflow (§3)**: Replaced legacy 4-state pipeline with 8 canonical states: `BACKLOG → READY → PLANNING → IN_PROGRESS → IN_REVIEW → VALIDATION → READY_TO_SHIP → DONE` (+ `BLOCKED`).
- **Expanded Role Permissions (§3, §4)**: Added role-based transitions for `planner` (`READY → PLANNING`), `validator` (`VALIDATION → READY_TO_SHIP`), and `releaser` (`READY_TO_SHIP → DONE`).
- **Progress Stall Timeout (§4)**: Documented `KANBAN_PROGRESS_STALL_MS` (default 30m) reaper support alongside lease expiration.
- **Bug Reports Note (§5)**: Documented visitor bug report filing via server without unmanaged card generation.

### Changed
- **Entry into Active Stages (§3)**: Cards must be promoted to `READY` before being claimed into `IN_PROGRESS` or `PLANNING`. Claiming from `READY` establishes lease ownership.
- **Board Compatibility**: Updated target compatibility to `agent-kanban-board` v3.0.0+ (with transparent backward compatibility for v2.x status aliases).

## [2.14.7] — 2026-10-04

Reclaim and lease semantics, inline log cap with JSONL sidecar spill, and ISSUES swimlane reconciliation.

### Added
- **Reclaim & Lease Semantics (§4)**: Documented that unowned cards reap back to `BACKLOG` and `BACKLOG → IN_REVIEW` is an invalid transition requiring `POST /claim` first. Documented claim TTL (`KANBAN_CLAIM_TTL_MS`, 600,000 ms = 10 min) and heartbeat interval guidelines (every 2 minutes, lease clamped 60,000 ms to 7,200,000 ms).
- **Log Read Path (§5)**: Documented `KANBAN_INLINE_LOG_CAP=50` limit on inline task logs with JSONL sidecar spill, and complete log retrieval via `GET /tasks/:id/logs?include_spilled=1`.
- **ISSUES Swimlane Overlay (§5)**: Clarified that `ISSUES` is a cross-reference overlay (`issues.length > 0`) rather than a status lane. Documented retroactive linking via `POST /tasks/:id/issues` with CAS `expected_version`.

### Changed
- **Stage A Issue Requirement**: Reconciled Stage A to reflect the operator's standing decision (30 Sep 2026) not to file a GitHub issue per card; cards link only when an issue already exists.

## [2.14.6] — 2026-09-29

Protocol schema alignment and dynamic versioning guidance.

### Added
- **POST /tasks Required Schema**: Explicitly documented mandatory caller-supplied `id` (slug), `status: "BACKLOG"`, and `round: 1` in `SKILL.md` Stage A. Documented that work statuses (`BUILDING`, `IN_REVIEW`, etc.) require privileged roles and return `403`.
- **Dynamic Versioning & 409 Error Inspection**: Documented that `expected_version` must be re-read before each `PATCH` because intermediate `claim`, `logs`, and `heartbeat` calls increment card versions on the server. Added distinct handling for `409 Version mismatch` (retry with fresh version) vs `409 Invalid state transition` (lease expired and reaped; re-claim card).

### Fixed
- **Plural Install Path**: Corrected install paths in `SKILL.md` and `README.md` to `.opencode/skills/kanban-orchestrator/` (plural).

## [2.14.4] — 2026-09-28

Human-facing overview and docs structure.

### Changed
- Rewrote `README.md` as human-facing overview with visual architecture diagrams and clear stage workflows.

## [2.14.3] — 2026-09-28

Version renumbering only. The protocol is unchanged from `1.2.0`.

### Changed
- Skill frontmatter `version` set to `2.14.3` to match the SkillPort listing.
- Compatible with upstream `agent-kanban-board` `v2.14.0` through `v2.15.1+`.

## [1.2.0] — 2026-09-28

Protocol alignment with [agent-kanban-board](https://github.com/riazrahaman/agent-kanban-board) v2.15.1.

### Added
- **GitHub Issue Lifecycle**: Integrated formal GitHub issue tracking into Stage A (issue creation or linking via `"issues": ["#<N>"]`) and Stage C (issue resolution and closure via `gh issue close`).
- **Release Tagging & Deployment Verification**: Added step-by-step release tagging (`git tag -a`) and production deployment verification (`railway status` and health checks) to Stage C closure protocol.
- **Lockstep Documentation & Versioning**: Formalized lockstep version bumping across README, docs, and CHANGELOG.

### Changed
- Updated skill frontmatter version to `1.2.0`.
- Documented compatibility with upstream `agent-kanban-board` through `v2.15.1+`.

## [1.1.0] — 2026-09-27

Protocol alignment with [agent-kanban-board](https://github.com/riazrahaman/agent-kanban-board) v2.14.3.

### Added
- **Changelog**: Introduced `CHANGELOG.md` for tracking skill protocol and documentation updates.
- **Compatibility Documentation**: Documented compatibility with upstream `agent-kanban-board` v2.14.0+ through v2.14.3+.

### Changed
- Aligned skill protocol documentation with upstream `v2.14.3`, including branch normalization rules and Telegram reclaim alert mechanisms.
- Updated `README.md` with links to changelog and upstream board releases.

## [1.0.0] — 2026-09-26

Initial standalone release of the `kanban-orchestrator` skill.

### Added
- **Protocol Specification**: Standalone `SKILL.md` orchestrator protocol for OpenCode coding agents driving `agent-kanban-board`.
- **Automatic Local Deployment**: Automated local clone, build, and run instructions if no remote board URL is configured.
- **Role-based Lifecycle**: Step-by-step workflow covering claim-first `BUILDING`, `IN_REVIEW`, `IN_TEST`, and `DONE` stages.
- **Safety Rules**: Enforces optimistic locking with `expected_version`, heartbeats, and per-claim lease windows.
