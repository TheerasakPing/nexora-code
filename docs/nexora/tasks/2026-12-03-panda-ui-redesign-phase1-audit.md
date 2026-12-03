# Task Checklist Planner — 2026-12-03-panda-ui-redesign-phase1-audit

## A. Intake — Team Lead creates FIRST

- **Request / concrete output:** Redesign PandaCode-derived Nexora Code UI using Style A Minimal Premium, compact density, both Light/Dark themes and selective upstream strategy. Phase 1 is a repository/UI audit and implementation plan only; preserve all existing features and upstream compatibility.
- **Task ID / date:** PUI-001 / 2026-12-03.
- **Phase / priority:** Phase 1 — UI Audit / P0 foundation before implementation.
- **Repository:** `TheerasakPing/nexora-code`; upstream: `aicodeking/pandacode`.
- **Branch / base:** `feature/ui-redesign/minimal-premium`, created from `docs/20261026-upstream-sync-u1-u7`. Upstream source inspected at `main` with package version `0.3.171`.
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
- **Dependencies and blockers:** Existing upstream sync U1 source-diff work is incomplete; current Nexora branch diverges from upstream. Need exact source commit comparison before selecting any backport. Current connected GitHub account has read-only permission on upstream and admin/push on Nexora fork.

## B. Team Lead task decomposition and assignments

| ID | Deliverable / acceptance criteria | Real worker ID or TEAM_LEAD_SERIAL | Owned files / branch / worktree | Depends on | Status |
| --- | --- | --- | --- | --- | --- |
| PUI-01 | Repository lineage, writable branch and source baseline verification | TEAM_LEAD_SERIAL | GitHub metadata; branch `feature/ui-redesign/minimal-premium` | none | [x] |
| PUI-02 | Frontend shell, layout, styles, theme and component map | TEAM_LEAD_SERIAL | Read-only `src/**`, `docs/design.md`, `AGENTS.md` | PUI-01 | [ ] |
| PUI-03 | Density/visual complexity audit and feature-preservation matrix | TEAM_LEAD_SERIAL | Audit report only | PUI-02 | [ ] |
| PUI-04 | Upstream compatibility and selective-backport strategy | TEAM_LEAD_SERIAL | Audit report only; compare upstream/fork history | PUI-01,PUI-02 | [ ] |
| PUI-05 | Acceptance/test plan and Team Lead sign-off | TEAM_LEAD_SERIAL | Audit report and planner | PUI-03,PUI-04 | [ ] |

## C. Evidence and acceptance checklist

- [x] Created this task planner before source implementation.
- [x] Confirmed upstream is read-only and Nexora fork is writable.
- [x] Created isolated redesign branch from the existing Nexora upstream-sync integration line.
- [ ] Mapped all primary shell and UI modules and actual CSS ownership.
- [ ] Audited Light/Dark, compact sizing, accessibility and responsive/narrow-window behavior.
- [ ] Built existing-feature preservation matrix and UI navigation inventory.
- [ ] Completed exact upstream source comparison for UI candidates.
- [ ] Defined implementation slices and measurable visual/performance baselines.
- [ ] Team Lead inspected the final audit and recorded GO/NO-GO.

## G. NC-TEAM-003 — Subtask Verification Matrix

| Subtask ID | Worker | Unit/Contract | E2E | Smoke | Team Lead Review | Evidence / N/A reason |
| --- | --- | --- | --- | --- | --- | --- |
| PUI-01 | TEAM_LEAD_SERIAL | N/A: repository metadata and branch operations only | N/A: no UI behavior changed | PASS: GitHub confirms branch exists | PASS: metadata reviewed | Upstream `aicodeking/pandacode` has pull-only permission; Nexora fork has admin/push. Branch created from `docs/20261026-upstream-sync-u1-u7`. |
| PUI-02 | TEAM_LEAD_SERIAL | PENDING | PENDING | PENDING | PENDING | Static source map; tests to be identified. |
| PUI-03 | TEAM_LEAD_SERIAL | PENDING | PENDING | PENDING | PENDING | Feature-preservation and density matrix pending. |
| PUI-04 | TEAM_LEAD_SERIAL | PENDING | PENDING | PENDING | PENDING | Exact source/contract comparison pending. |
| PUI-05 | TEAM_LEAD_SERIAL | PENDING | PENDING | PENDING | PENDING | Lead review pending. |

## D. Worker handoff ledger

| Task ID | Worker ID | Commit / patch | Tests / evidence | Risk / incomplete | Team Lead review |
| --- | --- | --- | --- | --- | --- |
| PUI-01 | TEAM_LEAD_SERIAL | branch created; planner file in progress | GitHub repository metadata and branch search | branch base must be confirmed against intended Nexora integration state | PASS |
| PUI-02–PUI-05 | TEAM_LEAD_SERIAL | pending | pending | no independent reviewer available | PENDING |

## E. Final Team Lead review / handoff

- **Deliverables complete?** PENDING — audit in progress.
- **Actual reviewer and scope of diff inspected:** ChatGPT / Team Lead; no independent reviewer available.
- **Security / quality / compatibility findings:** PENDING.
- **Commands, OS and test results verified:** GitHub metadata only; no code tests run.
- **CI / native three-OS status:** NOT RUN — no source changes in this phase.
- **Owner approval for side effects/main/release:** No such side effects requested or performed.
- **Final GO / NO-GO:** PENDING.
- **Team Lead / review date:** ChatGPT / 2026-12-03.
- **Commit / PR / file links:** Branch `feature/ui-redesign/minimal-premium`.
- **Blockers and next tasks:** Complete source map and exact upstream diff before implementation.

## F. Mandatory remaining-work report — NC-TEAM-002

- **Snapshot date/time / source reference:** 2026-12-03; GitHub repository metadata and files on the branch above.
- **What changed this task (commit/PR/tests/OS):** isolated branch created; planner added; no runtime/source code changed; no tests run.
- **Engineering acceptance:** UNVERIFIED / 24; not recomputed in Phase 1.
- **Brand epics:** UNVERIFIED / 7; not recomputed in Phase 1.
- **R0–R8 detailed acceptance checks:** UNVERIFIED; not recomputed in Phase 1.
- **Open GitHub PRs / issues:** not enumerated in this audit.
- **P0 blockers / real owner / unblock condition:** exact upstream source baseline and UI contract mapping; Team Lead can continue read-only.
- **Next 1–3 highest-priority tasks / dependencies:** PUI-02 UI map → PUI-03 feature/density matrix → PUI-04 upstream diff.
- **Evidence freshness and discrepancies:** repository metadata checked 2026-12-03; older Nexora planning docs captured 2026-10-26 and must not be treated as current acceptance evidence.
- **Team Lead delivery decision:** PENDING.
- **Protected merge decision:** NO-GO / not requested.
- **Native acceptance decision:** PENDING.
- **Production release decision:** NO-GO / out of scope.
