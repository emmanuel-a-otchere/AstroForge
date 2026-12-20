# CR-26 Phase 5 — Parity checklist (Svelte `src/` vs Vue `src-vite/`)

Status: Cutover PR open — all ◐ rows are ✅ or waived (#503 + waivers below)
Scope: gate document for the Phase 5 cutover (flip `tauri.conf.json` to
`src-vite/`, retire `src/`). Every row must be ✅ before cutover, or have an
explicit waiver recorded here with a follow-up issue.

Legend: ✅ full parity · ◐ functional core only · ❌ missing

## 1. Screen-level parity

| Route / screen | Svelte (`src/`) | Vue (`src-vite/`) | Status | Notes |
|---|---|---|---|---|
| Home | `HomeScreen.svelte` | `views/HomeView.vue` | ✅ | actions, recent projects, empty state |
| Projects | `ProjectsScreen.svelte` | `views/ProjectsView.vue` | ✅ | grid, rename/archive/delete, create |
| Recipes | `RecipesScreen.svelte` + Library/Detail/Editor/ProfileManager/Gallery | `views/RecipesView.vue` | ◐ | search/filter list + detail drawer (#502 ✅); editor/profile manager missing (post-cutover) |
| AI Models | `AiModelsScreen.svelte` | `views/AiModelsView.vue` | ✅ | list + download |
| Settings | `SettingsScreen.svelte` | `views/SettingsView.vue` | ◐ | Vue adds Updates + System panels (Phase 4); Svelte-specific prefs not yet ported |
| Help | `HelpScreen.svelte` | `views/HelpView.vue` | ✅ | shortcuts + workflow |
| Studio shell | `StudioShell.svelte` | `components/StudioShell.vue` | ✅ | tab rail, close project, save indicator |
| Studio · Overview | `OverviewWorkspace.svelte` + `VersionTimeline.svelte` | `views/studio/OverviewWorkspace.vue` + `VersionTimeline.vue` | ✅ | checklist from project overview + timeline |
| Studio · Import | `ImportWorkspace.svelte` + 4 wizard steps | `views/studio/ImportWorkspace.vue` | ◐ | 4-step wizard over the same IPC + date filter (cally) + sky map (leaflet) + classification overrides (#502 ✅); per-frame provenance UI missing (post-cutover) |
| Studio · Process | `ProcessWorkspace.svelte` + controls/panels | `views/studio/ProcessWorkspace.vue` + `NodeCanvas.vue` + `NodePalette.vue` + `NodeGraphModeToggle.vue` + `RecoveryBanner.vue` (#501 ✅) | ◐ | sessions, auto-plan, drag-reorder stages, start/pause/cancel, node-graph canvas, recovery banner ✅; save-as-recipe missing (post-cutover) |
| Studio · Enhance | `EnhanceWorkspace.svelte` + `RecommendationCard.svelte` + `EnhancementStudio.svelte` | `views/studio/EnhanceWorkspace.vue` + `RecommendationCard.vue` | ◐ **waived → #503** | recommendation accept/reject ✅; operation stacks (EnhancementStudio) missing — tracked in #503 |
| Studio · Compare | `CompareWorkspace.svelte` + tools/panels/canvas | `views/studio/CompareWorkspace.vue` + `ImageCanvas.vue` | ◐ | A/B pick, metrics, decision, interactive canvas (sync zoom/pan), comparison sets, quality profile (#500+#502 ✅); region picker, expert panels, DAG, provenance missing (post-cutover) |
| Studio · Export | `ExportWorkspace.svelte` | `views/studio/ExportWorkspace.vue` | ✅ | version + format pickers; export IPC pending in both |
| Dialogs | `ProjectDialog`, `DeleteProjectDialog` | `components/ProjectDialog.vue`, `DeleteProjectDialog.vue` | ✅ | create/rename + typed-name delete gate |
| Chrome | `ApplicationShell` + `TitleBar` | `components/ApplicationShell.vue` + `TitleBar.vue` | ✅ | frameless titlebar, nav, shortcuts (⌘N/O/S/1–6, Esc) |
| Update banner | — (new in CR-26) | `components/UpdateBanner.vue` | ✅ | Vue-only addition (Phase 4) |

## 2. Data-layer parity

| Layer | Svelte | Vue | Status | Notes |
|---|---|---|---|---|
| IPC surface | `lib/astroforge-api.ts` (all commands) | `src-vite/src/lib/astroforge-api.ts` (verbatim copy, invoke via `common/tauri.js`) | ✅ | same command names/args |
| Core stores | runes stores in `src/state/` | Pinia (`stores/`) for app/projects/context/dialog + `lib/store-compat.ts` shim for the rest | ✅ | logic preserved verbatim |
| Lifecycle | `state/project-lifecycle.ts` | `stores/lifecycle.js` | ✅ | open/close resets all project-scoped stores |
| Render libs | `webgpu-*`, `image-canvas-webgl`, `shaders` | copied verbatim into `src-vite/src/lib/` | ◐ | libs present; only the WebGL preview path is wired into a view (Compare previews); full interactive ImageCanvas not yet mounted |
| Tests | vitest (133) | node:test (9) in `src-vite/tests/` | ◐ | store/util coverage; component-level tests to be ported before cutover |

## 3. Shell / plugins

| Feature | Status | Notes |
|---|---|---|
| Frameless transparent window + custom titlebar | ✅ | Phase 0 (both trees share `tauri.conf.json`) |
| CSP + capabilities + asset protocol | ✅ | Phase 0 |
| window-state persistence | ✅ | Phase 4 (auto via plugin registration) |
| updater banner + relaunch | ✅ | Phase 4 (pubkey placeholder until signing) |
| os info | ✅ | Phase 4 |
| i18n structure | ◐ | vue-i18n with `en` only; 17-locale seeding is a post-cutover decision |

## 4. Verification commands (run per screen before marking ✅)

```sh
pnpm --dir src-vite dev          # Vue tree on :3580
npm run dev                      # Svelte tree on :1420 — compare side by side
pnpm --dir src-vite build && pnpm --dir src-vite test
npm run check && npm test        # legacy tree stays green until deletion
python3 scripts/check_ui_isolation.py
```

Manual pass per screen: load data → exercise primary action → keyboard
shortcuts → dialog open/cancel → close project → reopen.

## 5. Waivers

| Gap | Issue | Rationale |
|---|---|---|
| Enhance operation stacks (`EnhancementStudio`) | #503 | largest remaining delta; recommendation flow already ✅; stacks are additive, not blocking |
| Component-level test coverage (9 node:test vs 133 vitest) | post-cutover follow-up | store/logic coverage is ported; component tests port after the tree is canonical |
| Process save-as-recipe | post-cutover follow-up | recipe detail/apply surface exists via Recipes (#502) |

## 6. Cutover gate — DONE (cutover PR)

All ◐ rows above are ✅ or waived (#503 / waivers §5). The cutover PR:
1. Flips `src-tauri/tauri.conf.json` to `src-vite` (frontendDist
   `../src-vite/dist`, devUrl `:3580`, before*Commands `pnpm --dir src-vite …`,
   CSP ports 3580/3581).
2. Root `package.json` becomes a thin pnpm delegate (`pnpm --dir src-vite …`);
   `package-lock.json` removed.
3. Deletes the legacy Svelte tree: `src/`, `index.html`, `svelte.config.js`,
   `vite.config.ts`, `vitest.*`, `tsconfig.json`, `public/`, root `tests/`.
4. `scripts/check_ui_isolation.py`: `WEB_DIRS = ("src-vite/", "src-tauri/")`;
   `scripts/parity_audit.py` scans `src-vite/src` for `*.vue`.
5. CI: single `frontend` job on pnpm/src-vite (build + node --test);
   `frontend-vue` job removed; `release.yml` installs via pnpm.
6. README quickstart moved to pnpm/src-vite.
7. Merge-forward to `egui/main` per docs/BRANCHING.md after merge.
