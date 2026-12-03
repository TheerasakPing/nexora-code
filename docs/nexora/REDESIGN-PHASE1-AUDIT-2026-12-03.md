# PandaCode / Nexora Code — UI Redesign Phase 1 Audit
**Date:** 2026-12-03  
**Task:** PUI-001  
**Branch:** `feature/ui-redesign/minimal-premium`  
**Base:** `docs/20261026-upstream-sync-u1-u7` @ `5a0faed1f076f328a9720668de8594697391cfb1`  
**Audit scope:** Read-only frontend/UI architecture and selected upstream source comparison. No runtime code changed.

## 1. Executive result

**Phase 1 source audit: READY FOR DESIGN-SYSTEM PLANNING.**  
**Implementation / merge / native acceptance: NOT YET APPROVED.**

The current integration line already contains useful compact-navigation work and a mature local theme/accessibility model. A wholesale UI rewrite would create unnecessary regression and upstream merge risk. The recommended path is a dedicated, CSS-first presentation layer, with stable DOM/IPC contracts and a small number of deliberate layout adjustments.

Style target: **Minimal Premium / compact** — neutral surfaces, restrained borders, compact rows and controls, clear typography, low visual noise, both Light and Dark themes. No feature removal and no replacement frontend framework.

## 2. Repository and branch facts

| Item | Observed state |
|---|---|
| Upstream | `aicodeking/pandacode`, default branch `main`, package version `0.3.171` |
| Upstream permission | Connected GitHub identity has `pull=true`, `push=false`; do not create branches or push there |
| Writable fork | `TheerasakPing/nexora-code`, admin/maintain/push permission confirmed |
| Fork default branch | `main`; its package version is `0.3.19` |
| Selected Nexora integration line | `docs/20261026-upstream-sync-u1-u7`; package identity `nexora-code`, product version `0.1.0` |
| Selected line vs fork main | Diverged: 251 commits ahead, 6 behind; 300 changed files reported by GitHub compare |
| Redesign branch | `feature/ui-redesign/minimal-premium`, created from selected integration line |
| Redesign branch delta | 1 commit ahead of base after adding this task planner; no source-code changes |

**Branching caution:** The fork's default `main` is not the same line as the Nexora integration branch. Do not retarget or merge this redesign branch to `main` until the project owner confirms the canonical integration target and the branch-governance plan.

## 3. Architecture map

- Desktop shell: Tauri 2 and native OS WebView.
- Native/backend: Rust in `src-tauri/`; local persistence and native commands remain outside this UI-only scope.
- Frontend: plain TypeScript / DOM rendering; no React runtime or embedded Chromium requirement.
- Main UI composition and state: `src/main.ts` (large central module; contains shell markup, application state, render orchestration, inspector/composer behavior and event wiring).
- Main visual stylesheet: `src/styles.css` (86,370 characters on the selected Nexora line).
- Sidebar-specific overrides: `src/sidebar-tree.css` (10,428 characters); imported by `main.ts`.
- Sidebar tree model: `src/sidebar-tree.ts`; pure grouping/expansion logic.
- Sidebar and inspector resizing: `src/sidebar-resize.ts`; persisted widths and keyboard-accessible separators.
- Theme state: `src/theme.ts`; explicit Light/Dark choice stored locally under `pandacode.theme`.
- Accent and imported theme handling: `src/palette.ts`, `src/theme-settings.ts`, `src/palette-core.ts`; supports wallpaper/classic/custom accent and VS Code themes.
- Native appearance/accessibility: `src/appearance.ts`; reduced transparency, increased contrast, native material synchronization.
- Motion: `src/motion.ts` and `src/motion.css`; must preserve reduced-motion paths and immediate interaction.
- UI tests: Node tests include `tests/sidebar-tree.test.mjs`; project verification also defines TypeScript/build, Node, Rust and Playwright Chrome/WebKit suites. The exact complete browser-test inventory was not established in this focused audit and must be enumerated before implementation.

## 4. Current shell and density observations

### Workspace geometry

Observed from `src/styles.css` and `src/sidebar-resize.ts`:

| Region | Current selected-line values | Audit interpretation |
|---|---:|---|
| Sidebar default | 235px | Can reduce modestly, but preserve readable project/task context |
| Conversation minimum | 420px | Keep minimum responsive; do not squeeze transcript/composer |
| Inspector default | 302px | Largest easy layout-density opportunity |
| Sidebar resize bounds | 190–440px | User-resized width is persisted; do not break |
| Inspector resize minimum | 270px | Existing width contract; adjust only with regression evidence |
| Header row | 55px | Can be visually quieter without changing native titlebar geometry |
| Compact breakpoint | 650px | Sidebar becomes a 58px icon rail |
| Narrow breakpoint | 920px | Inspector becomes an overlay |
| Intermediate breakpoint | 1100px | Widths reduce to sidebar 205px / conversation min 365px / inspector 270px |

### Sidebar

Already compact:
- Sidebar action row token is 30px in the selected branch.
- Folder headings are 30px; group headings are 26px.
- Navigation uses 8px horizontal inset and 1px list gaps.
- Task rows no longer enforce the legacy 61px minimum height.
- A 650px breakpoint switches to an icon rail.

Still visually dense:
- Some task entries carry multiple metadata lines (checkout/context, title, branch/PR/agent).
- Task rows retain 7–8px vertical padding, which can add up in long lists.
- Legacy base rules remain in `styles.css`; sidebar overrides must be treated as an intentional cascade, not rewritten in isolation.
- The selected branch does not have the newer upstream sidebar search and related tokenized refinements in the current `sidebar-tree.css`.

### Conversation and composer

Observed:
- Composer textarea minimum height is 76px, with 16px vertical and 17px horizontal padding.
- Composer area has 30px horizontal padding and 17px bottom padding (reduced to 20px horizontal at 1100px).
- Composer controls and model/permission/team/token-saver actions share one toolbar.

Candidate changes (not implemented):
- Reduce idle textarea minimum height toward 56–60px and padding toward 10–12px.
- Keep auto-growth, attachments, queued messages, steering, approval controls, team/model/effort selectors and keyboard behavior unchanged.
- Do not move actions into hidden menus unless each remains discoverable and keyboard-accessible.

### Inspector

Observed:
- Inspector has Changes, Files, Browser, optional PR, Simulators and VM tabs.
- Tabs are allowed to wrap; track min-height is 32px, buttons min-height 26px with 10px horizontal padding.
- Heading uses 10px vertical padding and 19px left padding.
- Inspector content owns the diff/file/browser/simulator/VM views; selected tab and per-task panel state are managed by `main.ts`.

Candidate changes:
- Tighten tab and heading spacing; use compact icon/label treatment without removing or merging feature access.
- Consider moving secondary tabs into an accessible overflow affordance only if the full tab inventory and keyboard E2E prove parity.
- Preserve inspector resizing, open/closed state, per-thread restore, file selection and active diff state.

### Surface and motion

The selected branch still uses gradients, blur, shadows and separate surface treatments in the header, sidebar, inspector and composer. These effects are not all individually expensive, but together create visual weight and inconsistent hierarchy. Prefer one neutral surface hierarchy, hairline borders, restrained shadow, and no unnecessary backdrop effects. Preserve platform-native material behavior and accessibility fallbacks.

## 5. Theme and accessibility contracts to preserve

- Both Light and Dark modes already exist; theme selection must not be replaced.
- Accent, wallpaper accent and imported VS Code theme support must continue working.
- Native appearance synchronization must continue responding to reduced transparency and increased contrast.
- Keep `:focus-visible`, keyboard navigation, resize separator semantics, ARIA labels/states and forced/high-contrast behavior.
- Respect `prefers-reduced-motion`; all interactions must retain an immediate path.
- Do not hardcode new theme-specific colors where existing semantic tokens can be used.
- Do not rename localStorage keys or change persisted preferences as part of a visual-only task.

## 6. Existing feature-preservation inventory

The redesign must keep all current feature routes and controls, including:

1. Projects, task/session navigation, project filtering, pinned/folder task groups, archive and task reordering.
2. New task, task search/command palette, conversation history, transcript paging and drafts.
3. Provider/harness selection, model discovery/picker, reasoning effort and approval modes.
4. Streaming responses, turn cards, tool activity/traces, errors, retry/stop and approval requests.
5. Composer attachments, file mentions, slash commands, queued follow-ups, steering and team controls.
6. Task Board and its Pending/In progress/Review/Settled lifecycle.
7. Git status, diffs, stage/unstage/commit, branch/worktree controls and linked pull requests.
8. Inspector Changes, Files, Browser, PR, Simulators and VM panels (where platform-supported).
9. Terminal, project runner, browser preview, file preview and attachment viewers.
10. Agent teams, workers/subagents, MCP tools/servers, skills/rules, schedules and token-saving controls.
11. Bots and supported channels, usage/diagnostics, GitHub view/integrations and optional remote capabilities already present in the fork.
12. Settings, Light/Dark, accent/VS Code themes, wallpapers, accessibility preferences, updater and quick overlay/native integrations.

The audit does not authorize deleting or disabling any of the approved local features. The established local-first scope takes precedence: do not reintroduce PandaCode Connect, Cloud Relay, remote login or cloud-agent dependencies through upstream sync. Existing external integrations remain subject to their current opt-in and permission gates; no new network behavior is authorized.

## 7. Upstream comparison and selective-backport assessment

The current upstream `main` is materially ahead and has changed its UI foundations. Direct file comparison on 2026-12-03:

| File | Upstream chars | Nexora integration-line chars | Result |
|---|---:|---:|---|
| `src/styles.css` | 120,582 | 86,370 | Not identical; upstream imports token/type foundations |
| `src/main.ts` | 788,669 | 273,442 | Major divergence; avoid wholesale replacement |
| `src/sidebar-tree.css` | 28,067 | 10,428 | Upstream has more tokenized compact-navigation rules |
| `src/theme.ts` | 1,452 | 1,024 | Similar role, not identical |
| `src/theme-settings.ts` | 9,614 | 8,809 | Similar role, not identical |
| `src/motion.css` | 21,934 | 15,507 | Material/motion contracts diverged |
| `AGENTS.md` | 21,411 | 26,435 | Nexora adds mandatory governance and fork-specific rules |
| `package.json` | `0.3.171` PandaCode | `0.1.0` Nexora Code | Separate product versioning/identity |

Upstream has introduced a token foundation (`src/tokens.css`, `src/type-base.css`), a shared design system (`src/design-system.css`) and inset shell geometry (`src/inset-shell.css`). The newer token layer defines spacing, type, radii, icon sizes, rows, controls and semantic surfaces. The upstream sidebar stylesheet also uses these tokens and adds search refinements.

**Recommended selective approach:**
- Audit/adapt the token model and a small subset of primitives; do not copy the entire upstream design system as a single patch.
- Do not replace Nexora `src/main.ts`, Rust commands, IPC payloads, database, providers, agent runtime or native shell.
- Keep Nexora branding and product behavior; preserve PandaCode license/attribution.
- For each upstream UI candidate, record source tag/commit, changed paths, API/DOM dependencies, local equivalent, conflict risk, tests and decision: ADAPT / BACKPORT / ALREADY PRESENT / DEFER / EXCLUDE.
- Keep upstream-only remote/mobile/cloud features out of the redesign unless separately approved.
- Re-run the same UI contract and cross-platform tests after each selected backport.

The prior U1–U7 inventory is a release-note triage, not a source-level proof of parity. The current source comparison confirms that a new source-diff pass is needed before importing specific UI features.

## 8. Proposed implementation plan after Phase 1

| Phase | Work | Files / boundaries | Acceptance |
|---|---|---|---|
| 2 — Design tokens | Define compact spacing/type/radius/surface tokens compatible with existing palette and both themes | New isolated Nexora UI stylesheet/token layer; avoid native/core changes | Contrast, theme, accessibility and cascade tests pass |
| 3 — Shell and navigation | Compact sidebar hierarchy, calmer header, predictable surface hierarchy | CSS-first; preserve DOM IDs, classes, data-actions and resize contracts | Sidebar/task navigation E2E and 650/920/1100px viewport checks |
| 4 — Conversation and inspector | Compact composer, quieter turn/tool cards, tighter inspector header/tabs/content | Keep composer event flow, attachments, queue/steer, tab routing and panel state unchanged | Composer/streaming/approval/inspector E2E; keyboard and focus checks |
| 5 — Regression and performance | Compare before/after screenshots, interaction latency, layout shifts and resource behavior | No new framework, webview or polling | TypeScript/build, Node, Rust, Chrome and WebKit; native smoke separately |
| 6 — Selective upstream sync | Backport only compatible design primitives and relevant UI fixes | One feature per patch; preserve Nexora local contracts | Source diff, tests and lead review for each patch |

### Suggested initial design values (targets, not approved implementation)

- Sidebar default: evaluate 210–220px; keep user resize preference and 190px minimum until viewport tests justify otherwise.
- Inspector default: evaluate 280px; keep existing 270px minimum initially.
- Composer idle textarea: evaluate 56–60px minimum with 10–12px vertical padding.
- Header and inspector chrome: remove decorative gradients; reduce padding; retain native titlebar alignment.
- Task rows: aim for a compact one-line primary title plus one quiet metadata line where content allows; never drop project, branch, PR or running/approval state.
- Motion: retain short, non-blocking motion and immediate reduced-motion paths.

These values must be validated against actual screenshots, small windows, long project names, non-English/Thai text, accessibility settings and all themes before being locked.

## 9. Verification plan

Required before implementation acceptance:
- `npx tsc --noEmit`
- `npm run build`
- `npm test`
- `npm run test:release`
- `npm run test:rust`
- Relevant Playwright UI suite in Chrome and WebKit.
- Theme matrix: Light, Dark, custom accent, wallpaper accent, imported VS Code theme.
- Accessibility matrix: keyboard-only, focus restore, reduced motion, reduced transparency, increased contrast and forced colors.
- Responsive matrix: wide desktop, 1100px, 920px, 650px and narrow-height windows.
- Feature matrix: new task, switch project/task, running stream, stop/retry/approval, attachment, queued follow-up, inspector tabs, Git diff, terminal and Board.
- Native macOS/Windows smoke is a separate gate; browser preview and mock data do not prove native acceptance.

No test command was run in this Phase 1 remote source audit. All runtime, browser, CI and native acceptance results remain **PENDING**.

## 10. Risks and decisions

| Risk | Level | Mitigation |
|---|---|---|
| Nexora integration branch diverges from upstream UI foundation | High | CSS-first redesign; selective token adaptation; per-feature source diff |
| Fork default `main` differs from selected integration line | High | Confirm canonical merge target before PR/merge |
| Main UI module is very large and contains behavior with layout | High | Avoid DOM/state refactor; preserve selectors and data-action contracts |
| CSS cascade has legacy rules plus compact overrides | Medium | Add isolated override layer and test computed styles/screenshots |
| Composer/inspector compaction hides actions or truncates localization | Medium | Keep actions discoverable; test Thai/long labels and keyboard |
| Theme/contrast regressions | High | Reuse semantic palette and run full theme/accessibility matrix |

**Phase 1 recommendation:** GO to Phase 2 design-token proposal and screenshot baseline planning.  
**Code implementation:** PENDING separate Phase 2 task approval / new planner.  
**Merge to main / production release:** NO-GO; not requested and not part of this audit.
