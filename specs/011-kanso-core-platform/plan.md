# Implementation Plan: KANSO Core Platform & Non-CBT Redesign

**Branch**: `011-kanso-core-platform` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/011-kanso-core-platform/spec.md`

---

## Summary

Transform the existing SSW PM Mock Test application into **KANSO. Focus on what matters.** — a unified Japanese learning and examination platform. This plan covers the complete redesign of all non-CBT interfaces (landing page, dashboard, navigation shell, question bank, study list, history, profile, settings, backup) in the **Zen White Digital Library** design system, the establishment of the independent multi-track module architecture (SSW PM active; JFT-Basic A2 structural slot), and the enforcement of absolute SSW PM CBT protection boundaries.

The implementation approach is **surgical additive refactoring**: new CSS files and JS modules extend the existing Vanilla JS/IndexedDB/PWA stack without touching any CBT code, existing question bundles, or current IndexedDB schema version. No external dependencies are introduced.

---

## Technical Context

**Language/Version**: Vanilla JavaScript ES2022+ Native ES Modules; HTML5; CSS3

**Primary Dependencies**: None (zero external runtime dependencies per Constitution §VI)

**Storage**: IndexedDB (`ssw-pm-mock-test-db`, current v2 — this feature does NOT upgrade to v3; track field addition deferred to JFT engine spec). localStorage for UI preferences. In-memory Map fallback.

**Testing**: Standalone Node.js assertion scripts + Headless Chromium CDP (`--headless=new --remote-debugging-pipe`). Screenshot captures to artifact directory. No Jest/Cypress/Playwright.

**Target Platform**: Browser SPA — Progressive Web Application. Desktop 1440px + Mobile 390px verified.

**Project Type**: Web application (single-page, client-side, offline-capable PWA)

**Performance Goals**: 60 FPS scrolling with 2,000+ question records. Question Bank lazy pagination 50 items/page. Shell load with zero additional network round-trips (all assets pre-cached via Service Worker).

**Constraints**: Zero external npm runtime packages or CDN scripts. Offline-capable via `sw.js`. Zero data loss for existing SSW PM users. WCAG AA contrast (≥ 4.5:1 body text). Zone A CBT selectors 100% untouched. Mobile-first responsive.

**Scale/Scope**: ~8,282-line monolith `app.js`; 7 IndexedDB stores; ~2,139 questions across 6 JSON bundles; 8+ application views.

---

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

> Constitution v1.1.0 — `.specify/memory/constitution.md`

| Principle | Check | Status |
|-----------|-------|--------|
| **I. Preserve Existing Functionality** | SSW PM CBT (`renderExam()`, timer, map grid, scoring, keyboard shortcuts) are protected. All non-CBT navigation and data retrieval maintained. New features strictly additive. | ✅ PASS |
| **II. Data Integrity & Schema Preservation** | No IndexedDB schema change in this feature. Existing question bundles untouched. `questionText` stays plain text. Ruby annotation scope preserved. | ✅ PASS |
| **III. Minimal Changes & Scoped Impact** | Only new CSS files, new JS modules/view templates, and scoped modifications to routing/nav in `app.js`. No wide-scale refactoring of unaffected functions. | ✅ PASS |
| **IV. UI Consistency & Zen White Design System** | All new non-CBT pages use defined design tokens (`--zen-bg`, `--zen-ink`, `--zen-accent`, `--zen-muted`, `--zen-line`, `--zen-surface`). WCAG AA required. Zone A (`body.exam-mode`) completely isolated via `body.exam-mode::before, body.exam-mode::after { content: none !important; }` kill-switch. | ✅ PASS |
| **V. Mobile Responsiveness** | All new views verified at 1440px and 390px. Sidebar collapses to drawer. Touch targets ≥ 44×44px. Zero horizontal overflow. | ✅ PASS |
| **VI. Performance & Zero-Dependency PWA** | Zero external packages introduced. SW cache governance must be updated when shell version increments. Asset query versions must be synchronized. | ✅ PASS — **CONSTRAINT**: Cache version synchronization (SW CACHE_NAME + asset `?v=` hashes) is a mandatory Gate 4 check at task completion. |
| **VII. Testing & Empirical Verification** | Visual modifications → Gate 3 (Headless Chromium CDP screenshots at 1440px + 390px). No invented testing frameworks. | ✅ PASS |
| **VIII. Architectural Documentation** | DESIGN.md, docs/KANSO-*.md will be updated to reflect KANSO Core state. Spec Kit artifacts reference this Constitution. | ✅ PASS |

**Applicable Quality Gate Tier**: **Tier 3 — UI, CSS & Layout Modifications** (new CSS files, new view templates, navigation routing in `app.js`).

Required Gates: **Gate 1** (zero-dependency check) + **Gate 3** (multi-viewport browser parity, screenshots) + **Gate 4** (SW & cache synchronization when shell version increments).

**Post-Design Constitution Re-check**: See data-model.md §4 and quickstart.md §3 for verification protocol.

---

## Project Structure

### Documentation (this feature)

```text
specs/011-kanso-core-platform/
├── plan.md              # This file (/speckit-plan output)
├── research.md          # Phase 0 output — resolved decisions & patterns
├── data-model.md        # Phase 1 output — entities, IndexedDB contracts, CSS tokens
├── quickstart.md        # Phase 1 output — validation scenarios & runnable checks
├── contracts/
│   ├── view-contract.md         # App view routing & state contract
│   ├── css-isolation.md         # Zone A/B CSS boundary contract
│   └── track-module-contract.md # Exam track module interface
└── tasks.md             # Phase 2 output (/speckit-tasks — NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
# Existing files — NO changes permitted to Zone A files
index.html                        # Modified: add KANSO meta, shell markup updates, SW version sync
app.js                            # Modified: routing, shell nav, dashboard, profile, track config
db.js                             # Read-only: v2 schema preserved as-is
sw.js                             # Modified: cache name + asset version synchronized
utils.js                          # Read-only (unless minor additive utilities needed)
seed-data.js                      # Read-only
archive.js                        # Read-only

# CSS — Zone A (READ-ONLY, FROZEN)
styles.css                        # READ-ONLY: Zone A CBT styles — zero changes
QUESTION-EDITOR-UPDATES.css       # READ-ONLY: Zone A scoped — zero changes
RICH-HTML-STYLES.css              # READ-ONLY: Zone A scoped — zero changes
CSV-IMPORT-STYLES.css             # READ-ONLY: Zone A scoped — zero changes

# CSS — Zone B (New / Modified Non-CBT Shell)
ZEN-APP-SHELL.css                 # Modified: rebrand to KANSO identity, track nav
HOME-DASHBOARD.css                # Modified: unified dashboard, track catalog, resume banner
ZEN-PAGES.css                     # Modified: question bank, study list, history, profile, backup

# Assets
assets/zen-warrior-bg.png         # READ-ONLY: preserved atmospheric background
assets/icon.svg                   # Modified: rebrand to KANSO monogram
manifest.webmanifest              # Modified: KANSO app name, identity
```

**Structure Decision**: Single-project SPA architecture. No new subdirectories for source code — this is a flat-file, zero-build-tool project. All new CSS added to existing Zone B files. New JS view templates and routing logic added in `app.js` via additive module pattern.

---

## Complexity Tracking

> No Constitution violations requiring justification. All design decisions are within established bounds.

---

## Phases

### Phase 0: Research → `research.md`

Resolved all technical unknowns before design. See [`research.md`](research.md).

### Phase 1: Design & Contracts

- **Data model**: [`data-model.md`](data-model.md) — entities, IndexedDB v2 preserved schema, CSS token contract, track config shape.
- **Interface contracts**: [`contracts/view-contract.md`](contracts/view-contract.md), [`contracts/css-isolation.md`](contracts/css-isolation.md), [`contracts/track-module-contract.md`](contracts/track-module-contract.md).
- **Quickstart validation guide**: [`quickstart.md`](quickstart.md) — runnable verification scenarios.
