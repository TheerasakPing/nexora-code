# Task Checklist Planner — 2026-12-03-panda-ui-redesign-phase1-audit

## A. Intake — Team Lead creates FIRST

- **Request / concrete output:** Redesign PandaCode-derived Nexora Code UI using Style A Minimal Premium, compact density, both Light/Dark themes and selective upstream strategy. Phase 1 is a repository/UI audit and implementation plan only; preserve all existing features and upstream compatibility.
- **Task ID / date:** PUI-001 / 2026-12-03.
- **Phase / priority:** Phase 1 — UI Audit / P0 foundation before implementation.
- **Repository:** `TheerasakPing/nexora-code`; upstream: `aicodeking/pandacode`.
- **Branch / base:** `feature/ui-redesign/minimal-premium`, created from `docs/20261026-upstream-sync-u1-u7` at base SHA `5a0faed1f076f328a9720668de8594697391cfb1`. Upstream source inspected at `main` with package version `0.3.171`.
- **Team Lead (real actor):** ChatGPT, serial execution.
- **Available worker agents (real IDs or NONE):** NONE available through the current GitHub tools; mark all tasks TEAM_LEAD_SERIAL. No independent reviewer claimed.
- **Security / resource / OS boundaries:** Read-only source audit plus this planner and audit report; no Rust IPC, SQLite schema, provider/runtime, secret, updater, release or user-data changes. No mock-as-production claims. Do not add telemetry/network dependencies or cloud/remote features.
- **Out of scope and required approvals:** No implementation of UI redesign in Phase 1; no merge to main, PR, release, installer, native app install or production release. Those require separate gates/approval.
- **Acceptance criteria:**
  1. Confirm actual writable fork and isolated branch; never push to upstream.
  2. Map UI architecture, shell/layout, CSS/design tokens, theme handling, component ownership and test coverage.
  3. Identify measurable causes of visual bulk and rank changes by impact/risk.
  4. Define compact UI target without removing feature entry points or changing core IPC/data contracts.
  5. Define selective-upstream policy and regression matrix for every retained feature.
  6. Deliver a phased implementation plan, test plan, compatibility gates and explicit unknowns.
- **Mandatory NC-TEAM-003:** Every subtask has Unit/Contract, E2E, Smoke and Team Lead Review gates; inapplicable gates require a reason. Source audit cannot claim native UI acceptance.
- **Dependencies and blockers:** Existing upstream sync U1 source-diff work is incomplete; current Nexora branch diverges from upstream. Selected UI files were compared directly with upstream `main`; full release-by-release source parity remains separate U1 work and is not claimed complete. Current connected GitHub account has read-only permission on upstream and admin/push on Nexora fork.

## B. Team Lead task decomposition and assignments

| ID | Deliverable / acceptance criteria | Real worker ID or TEAM_LEAD_SERIAL | Owned files / branch / worktree | Depends on | Status |
| --- | --- | --- | --- | --- | --- |
| PUI-01 | Repository lineage, writable branch and source baseline verification | TEAM_LEAD_SERIAL | GitHub metadata; branch `feature/ui-redesign/minimal-premium` | none | [x] |
| PUI-02 | Frontend shell, layout, styles, theme and component map | TEAM_LEAD_SERIAL | Read-only `src/**`, `docs/design.md`, `AGENTS.md` | PUI-01 | [x] |
| PUI-03 | Density/visual complexity audit and feature-preservation matrix | TEAM_LEAD_SERIAL | Audit report only | PUI-02 | [x] |
| PUI-04 | Upstream compatibility and selective-backport strategy | TEAM_LEAD_SERIAL | Audit report only; compare selected UI source files | PUI-01,PUI-02 | [x] |
| PUI-05 | Acceptance/test plan and Team Lead sign-off | TEAM_LEAD_SERIAL | Audit report and planner | PUI-03,PUI-04 | [x] |

## C. Evidence and acceptance checklist

- [x] Created this task planner before source implementation.
- [x] Confirmed upstream is read-only and Nexora fork is writable.
- [x] Created isolated redesign branch from the existing Nexora upstream-sync integration line.
- [x] Mapped primary shell and UI modules and actual CSS ownership (see audit report).
- [x] Audited Light/Dark, compact sizing, accessibility and responsive/narrow-window behavior.
- [x] Built existing-feature preservation matrix and UI navigation inventory.
- [x] Compared selected upstream UI source files; full release-by-release parity remains open in U1.
- [x] Defined implementation slices, candidate dimensions and regression baselines; actual before/after measurements remain pending implementation.
- [x] Team Lead inspected the audit report and recorded Phase 1 GO / implementation NO-GO.

## G. NC-TEAM-003 — Subtask Verification Matrix

| Subtask ID | Worker | Unit/Contract | E2E | Smoke | Team Lead Review | Evidence / N/A reason |
| --- | --- | --- | --- | --- | --- | --- |
| PUI-01 | TEAM_LEAD_SERIAL | N/A: repository metadata and branch operations only | N/A: no UI behavior changed | PASS: GitHub confirms branch exists | PASS: metadata reviewed | Upstream `aicodeking/pandacode` has pull-only permission; Nexora fork has admin/push. Branch created from `docs/20261026-upstream-sync-u1-u7`. |
| PUI-02 | TEAM_LEAD_SERIAL | N/A: read-only source inventory | N/A: no UI behavior changed | PASS: required source files retrieved and cross-checked | PASS: source ownership reviewed | `src/main.ts`, `styles.css`, `sidebar-tree.css`, `sidebar-tree.ts`, `sidebar-resize.ts`, `theme.ts`, `palette.ts`, `theme-settings.ts`, `appearance.ts`, `motion.css`. |
| PUI-03 | TEAM_LEAD_SERIAL | N/A: audit/documentation only | N/A: no UI behavior changed | PASS: audit report re-read | PASS: density and feature matrix reviewed | `docs/nexora/REDESIGN-PHASE1-AUDIT-2026-12-03.md`; runtime tests intentionally not run. |
| PUI-04 | TEAM_LEAD_SERIAL | N/A: source comparison only | N/A: no UI behavior changed | PASS: selected source files fetched from upstream and fork | PASS: divergence and selective strategy reviewed | Compared `styles.css`, `main.ts`, `sidebar-tree.css`, `theme.ts`, `theme-settings.ts`, `motion.css`, `AGENTS.md`, `package.json`; full upstream inventory remains open. |
| PUI-05 | TEAM_LEAD_SERIAL | N/A: plan and report only | N/A: implementation not started | PASS: planner and audit report committed | PASS: Team Lead self-review; no independent reviewer | Phase 1 GO only; Phase 2 requires its own new planner. |

## D. Worker handoff ledger

| Task ID | Worker ID | Commit / patch | Tests / evidence | Risk / incomplete | Team Lead review |
| --- | --- | --- | --- | --- | --- |
| PUI-01 | TEAM_LEAD_SERIAL | `b734344cdd0f30b47ed50ea5041104da3f1d55da` planner commit | GitHub metadata, branch search and compare endpoint | canonical integration merge target still needs owner confirmation | PASS |
| PUI-02–PUI-05 | TEAM_LEAD_SERIAL | `df8953aca166892d2c02dbb577ea03e242afba14` audit report commit | Source files and upstream/fork comparisons reviewed; no runtime tests run | Full source parity and independent reviewer remain pending | PASS for Phase 1 audit only |

## E. Final Team Lead review / handoff

- **Deliverables complete?** YES — Phase 1 source audit and implementation plan documented.
- **Actual reviewer and scope of diff inspected:** ChatGPT / Team Lead; no independent reviewer available.
- **Security / quality / compatibility findings:** No runtime/native files changed; CSS-first strategy preserves IPC/data contracts; branch divergence and merge-target risk documented.
- **Commands, OS and test results verified:** GitHub source retrieval/compare only; no code tests, CI, browser E2E or native tests run.
- **CI / native three-OS status:** NOT RUN — no source changes in this phase.
- **Owner approval for side effects/main/release:** No such side effects requested or performed.
- **Final GO / NO-GO:** GO for Phase 1 audit completion and Phase 2 design-token planning; NO-GO for implementation acceptance until new Phase 2 planner and tests.
- **Team Lead / review date:** ChatGPT / 2026-12-03.
- **Commit / PR / file links:** Branch `feature/ui-redesign/minimal-premium`; audit `docs/nexora/REDESIGN-PHASE1-AUDIT-2026-12-03.md`; audit report commit `df8953aca166892d2c02dbb577ea03e242afba14`.
- **Blockers and next tasks:** Confirm canonical Nexora merge target; enumerate full UI browser tests; create Phase 2 planner; complete broader U1 source parity before selecting upstream backports.

## F. Mandatory remaining-work report — NC-TEAM-002

- **Snapshot date/time / source reference:** 2026-12-03; GitHub repository metadata and files on the branch above.
- **What changed this task (commit/PR/tests/OS):** isolated branch created; planner and audit report committed; no runtime/source code changed; no tests run on any OS.
- **Engineering acceptance:** UNVERIFIED / 24; not recomputed in Phase 1.
- **Brand epics:** UNVERIFIED / 7; not recomputed in Phase 1.
- **R0–R8 detailed acceptance checks:** UNVERIFIED; not recomputed in Phase 1.
- **Open GitHub PRs / issues:** not enumerated in this audit.
- **P0 blockers / real owner / unblock condition:** canonical merge target and complete UI E2E inventory; Project Owner confirms target, Team Lead continues source/test audit.
- **Next 1–3 highest-priority tasks / dependencies:** Phase 2 token specification → Phase 2 visual baseline/screenshots → confirm UI test inventory and upstream candidates.
- **Evidence freshness and discrepancies:** repository metadata checked 2026-12-03; older Nexora planning docs captured 2026-10-26 and must not be treated as current acceptance evidence.
- **Team Lead delivery decision:** GO — Phase 1 audit package only.
- **Protected merge decision:** NO-GO / not requested.
- **Native acceptance decision:** PENDING.
- **Production release decision:** NO-GO / out of scope.
