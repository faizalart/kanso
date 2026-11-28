# Tasks: KANSO Core Platform & Non-CBT Redesign

**Input**: Design documents from `specs/011-kanso-core-platform/` (`spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`)  
**Prerequisites**: `plan.md` (complete), `spec.md` (complete), `research.md` (complete), `data-model.md` (complete), `contracts/` (complete)

---

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., `[US1]`, `[US2]`, `[US3]`, `[US4]`, `[US5]`)
- Every task includes an exact file path and actionable instructions.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Brand identity configuration, metadata initialization, and asset synchronization.

- [x] T001 [P] Update Web App Manifest branding to KANSO in `manifest.webmanifest` (`"name": "KANSO", "short_name": "KANSO", "theme_color": "#faf9f5", "background_color": "#faf9f5"`)
- [x] T002 [P] Update application page titles and branding metadata in `index.html` (replace legacy header branding with "KANSO. Focus on what matters." and ensure viewport meta tag prevents unintentional scaling)
- [x] T003 Reconcile and establish the synchronized KANSO shell version string (`kanso-v1` / `ssw-pm-mock-test-shell-v43`) across `sw.js` (`CACHE_NAME`), asset query strings in `index.html` (`?v=kanso-v1`), and Service Worker registration in `app.js`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core CSS token baseline, shell container hierarchy, and event bus infrastructure that MUST be complete before ANY user story can proceed.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [x] T004 Establish the Zen White Design System CSS custom properties in `ZEN-APP-SHELL.css` verbatim from `data-model.md` (`--zen-bg: #faf9f5; --zen-surface: rgba(255, 255, 255, 0.86); --zen-ink: #171717; --zen-muted: #4a4a45; --zen-accent: #4a6720; --zen-danger: #9e2a2b; --zen-line: #dfdfd9;`)
- [x] T005 [P] Implement the responsive atmospheric background canvas and focal points in `ZEN-APP-SHELL.css` (`body:not(.exam-mode)::before` with `background-position: 32% 66%` desktop, `29% 68%` tablet, `27% 72%` mobile, and `body:not(.exam-mode)::after` radial mist)
- [x] T006 [P] Implement the Zone A CBT Kill-Switch in `ZEN-APP-SHELL.css` per `contracts/css-isolation.md` (`body.exam-mode::before, body.exam-mode::after { content: none !important; display: none !important; background: none !important; }` and hide all Zone B containers)
- [x] T007 Implement the central view router and event bus in `app.js` following `contracts/view-contract.md` (`kanso:navigate`, `kanso:profile-updated`, `kanso:lang-changed`, `kanso:resume-session`)
- [x] T008 [P] Define the static `TrackDescriptor` registry in `app.js` following `data-model.md` (§1.2) supporting `'ssw-pm'` (active, 70m, 40 questions, weighted-150) and `'jft-a2'` (upcoming, 60m, ~50 questions, raw-diagnostic)
- [x] T009 Implement candidate profile persistence functions in `app.js` reading and writing to IndexedDB store `meta` under key `'candidateProfile'` with fallback defaults (`{ name: 'Kandidat KANSO', targetTrack: 'ssw-pm', targetDate: null, language: 'id', updatedAt: Date.now() }`)

**Checkpoint**: Foundation ready — user story implementation can now begin.

---

## Phase 3: User Story 1 — Unified KANSO Application Shell & Zen Minimalist Interface (Priority: P1) 🎯 MVP

**Goal**: Deliver the distraction-free Japanese minimalist application shell branded "KANSO. Focus on what matters." across all non-CBT pages with desktop sidebar, mobile drawer, and topbar.

**Independent Test**: Load `index.html` at 1440px and 390px viewports; verify sidebar, topbar, responsive drawer toggle, zero horizontal overflow, and consistent Zen White visual styling.

- [x] T010 [P] [US1] Build the unified desktop navigation sidebar in `index.html` (`.app-sidebar` with 7 core routes: Beranda, Mulai Ujian, Bank Soal, Study List, Riwayat & Statistik, Profil & Pengaturan, Backup & Data)
- [x] T011 [P] [US1] Build the global topbar in `index.html` (`.app-topbar` with brand logo "KANSO.", candidate greeting, language switcher `id`/`ja`/`en`, and mobile hamburger button)
- [x] T012 [P] [US1] Build the off-canvas mobile navigation drawer in `index.html` and `ZEN-APP-SHELL.css` with 44×44px touch targets and smooth backdrop transitions
- [x] T013 [US1] Style the desktop sidebar (188px width, hairline right divider, subtle hover and active indicator) in `ZEN-APP-SHELL.css`
- [x] T014 [US1] Implement sidebar/drawer navigation click handlers and active state toggling in `app.js` using `kanso:navigate` dispatcher
- [x] T015 [US1] Implement global interface language switcher logic in `app.js` updating navigation labels and topbar metadata without page refresh
- [x] T016 [US1] Verify zero horizontal scroll (`document.documentElement.scrollWidth <= window.innerWidth`) and WCAG AA contrast on desktop and mobile in `ZEN-APP-SHELL.css`

**Checkpoint**: User Story 1 (MVP Shell) is fully testable and responsive.

---

## Phase 4: User Story 2 — Shared Candidate Profile, Unified Dashboard & Multi-Track Overview (Priority: P1)

**Goal**: Create a centralized candidate dashboard tracking goals, active exam session resumption, and multi-track catalog (SSW PM active; JFT-Basic A2 upcoming structural slot).

**Independent Test**: Visit Dashboard, edit Profile in settings, verify updated name and target track on Dashboard, verify active session resume banner appears when an incomplete exam exists, and verify JFT-Basic card displays accurate status with zero broken exam buttons.

- [x] T017 [P] [US2] Build the Dashboard layout container (`#page-home`) in `index.html` with sections for Welcome Hero, Active Session Resume Banner, Track Catalog, and Study Overview
- [x] T018 [P] [US2] Build the Candidate Profile & Settings view container (`#page-profile`) in `index.html` with fields: `name` (1-50 chars), `targetTrack` (`ssw-pm` | `jft-a2`), `targetDate` (date picker), and `language`
- [x] T019 [US2] Implement Dashboard and Resume Banner rendering logic in `app.js` detecting in-progress sessions in IndexedDB `sessions` store and presenting direct resume action
- [x] T020 [US2] Implement Multi-Track catalog cards in `app.js` rendering active SSW Food Manufacturing launch card and upcoming JFT-Basic A2 informational card (zero fake buttons per FR-010)
- [x] T021 [US2] Implement Profile edit form binding, input validation, and IndexedDB saving/loading in `app.js`
- [x] T022 [US2] Style Dashboard hero, track cards, resume banner, and profile form in `HOME-DASHBOARD.css` adhering strictly to Zen White hairlines and generous whitespace

**Checkpoint**: Candidate Profile and Unified Dashboard are functional and resilient across reloads.

---

## Phase 5: User Story 3 — Independent Module Architecture & Strict SSW PM CBT Protection (Priority: P1)

**Goal**: Protect the existing Prometric SSW Food Manufacturing CBT simulation screen from any visual or functional leakage from KANSO shell while establishing the decoupled exam launch architecture.

**Independent Test**: Launch an SSW Food Manufacturing Mock Test (70 min, 40 questions) from KANSO; verify Zone A isolation (shell hidden, background removed, Prometric UI identical), verify timer, navigation, furigana, font sliders, keyboard shortcuts, and 150-point scoring work exactly as before.

- [ ] T023 [US3] Verify that `styles.css`, `QUESTION-EDITOR-UPDATES.css`, `RICH-HTML-STYLES.css`, and `CSV-IMPORT-STYLES.css` remain 100% read-only and unrenamed per Constitution §I & §IV
- [ ] T024 [US3] Implement the decoupled exam launch adapter in `app.js` routing `'ssw-pm'` launches to existing `renderExam()` while ensuring `document.body.classList.add('exam-mode', 'ssw-exam')`
- [ ] T025 [US3] Enforce strict Zone A isolation in `app.js` ensuring that upon exam entry, all KANSO shell elements (`.app-sidebar`, `.app-topbar`, `.mobile-drawer`) are detached or hidden and restored only upon exam exit
- [ ] T026 [US3] Verify CBT countdown timer, question map grid, answer choices, furigana toggle, font size sliders, and keyboard shortcuts in `app.js` execute without interference from shell event listeners
- [ ] T027 [US3] Implement clean post-exam submission transition in `app.js` calculating the 150-point SSW PM score and routing back into the redesigned KANSO Result Review view

**Checkpoint**: SSW PM CBT operates with 100% fidelity to pre-KANSO baseline and zero styling regression.

---

## Phase 6: User Story 4 — Redesigned Non-CBT Learning, Question Bank, History & Data Interfaces (Priority: P2)

**Goal**: Redesign Question Bank, Study List, History & Statistics, Result Review, and Backup & Data pages into the Zen White design system while preserving all existing capabilities.

**Independent Test**: Exercise search and lazy 50-item pagination in Question Bank; add/remove items in Study List; view past attempts in History; review question cards in Result Review; export/import a JSON/ZIP archive in Backup & Data.

- [ ] T028 [P] [US4] Restyle the Question Bank interface (`#page-bank`) in `ZEN-PAGES.css` with clean Zen table formatting, search bar, package filters, and 50-item lazy pagination controls
- [ ] T029 [P] [US4] Restyle the Study List interface (`#page-studylist`) in `ZEN-PAGES.css` with bookmarked card layouts, Kotoba vocabulary review mode, and selective translation toggles
- [ ] T030 [P] [US4] Restyle the History & Statistics interface (`#page-history`) in `ZEN-PAGES.css` with attempt summary cards, pass/fail badges, and date filters
- [ ] T031 [P] [US4] Restyle the Result Review interface (`#page-result`) in `ZEN-PAGES.css` with question review cards, filter buttons (All, Correct, Incorrect, Flagged), and "Retry Incorrect" action
- [ ] T032 [P] [US4] Restyle the Backup & Data interface (`#page-backup`) in `ZEN-PAGES.css` with JSON/ZIP backup export and restore actions
- [ ] T033 [US4] Wire all redesigned view templates in `app.js` ensuring 100% functional parity with existing question editing, bookmarking, and data export/import routines

**Checkpoint**: All secondary learning and data pages conform to KANSO aesthetics with zero lost functionality.

---

## Phase 7: User Story 5 — Offline Resilience & Zero-Data-Loss Continuity (Priority: P2)

**Goal**: Ensure 100% preservation of all existing user questions, sessions, and bookmarks in IndexedDB, and verify reliable offline PWA operation.

**Independent Test**: Simulate offline mode in Chrome DevTools; verify that shell, static question bundles, images, and user records load seamlessly from Service Worker and IndexedDB without network requests.

- [ ] T034 [US5] Verify that existing IndexedDB schema version remains at v2 in `db.js` with zero destructive modifications to `questions`, `sessions`, `meta`, or `studyList` stores
- [ ] T035 [US5] Update Service Worker asset caching list in `sw.js` to precache all KANSO shell files (`index.html`, `app.js`, `db.js`, `utils.js`, `ZEN-APP-SHELL.css`, `HOME-DASHBOARD.css`, `ZEN-PAGES.css`, `assets/zen-warrior-bg.png`, `manifest.webmanifest`)
- [ ] T036 [US5] Validate backward-compatible question loading in `app.js` ensuring questions from legacy packs (such as `ssw-pm-tipe2-nguyen1.json`) and custom user sets load without schema errors
- [ ] T037 [US5] Execute offline verification test simulating complete network disconnection and asserting that an SSW PM Mock Test launches and records answers offline

**Checkpoint**: Offline capability and existing user data continuity verified.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Multi-viewport automated assertions, cache governance sign-off, and documentation synchronization.

- [ ] T038 [P] Execute Tier 1 Scope & Dependency Check asserting zero external npm packages or remote CDN dependencies exist in repository (Gate 1)
- [ ] T039 Execute existing integration tests (`node test-feature-010-keyboard-shortcuts.mjs` and `node test-soal-ujian-14-16-integration.mjs`) to verify zero CBT regression
- [ ] T040 Execute Service Worker cache governance validation script (`node verify-cache-governance.js`) ensuring all asset query hashes strictly match the active shell version (Gate 4)
- [ ] T041 Capture high-resolution verification screenshots across desktop (1440px) and mobile (390px) viewports for Dashboard, Setup, Question Bank, Study List, and CBT mode, saving to artifact directory (Gate 3)
- [ ] T042 [P] Update `DESIGN.md` and `docs/KANSO-ARCHITECTURE.md` to reflect the completed KANSO Core Platform state

---

## Dependencies & Execution Order

### Phase Dependencies
```
Phase 1: Setup ──► Phase 2: Foundational ──┬──► Phase 3: US1 (Shell) ──► Phase 4: US2 (Dashboard)
                                            ├──► Phase 5: US3 (CBT Protection)
                                            ├──► Phase 6: US4 (Non-CBT Pages)
                                            └──► Phase 7: US5 (Offline & Data)
                                                               │
                                                               ▼
                                                    Phase 8: Polish & Quality Gates
```

### User Story Dependencies
- **US1 (P1 - Shell)**: Can start immediately after Phase 2 (Foundational). Serves as visual container for all other views.
- **US2 (P1 - Dashboard & Profile)**: Depends on Phase 2 & US1 navigation.
- **US3 (P1 - CBT Protection)**: Depends on Phase 2. Can be implemented and verified in parallel with US2.
- **US4 (P2 - Non-CBT Pages)**: Depends on US1 shell styling tokens.
- **US5 (P2 - Offline Resilience)**: Depends on all views being populated for precache list in `sw.js`.

### Parallel Opportunities [P]
- **T001, T002, T003** in Setup can run in parallel.
- **T005, T006, T008** in Foundational can run in parallel.
- **T010, T011, T012** in US1 can run in parallel.
- **T017, T018** in US2 can run in parallel.
- **T028, T029, T030, T031, T032** in US4 can run in parallel.
- **T038, T042** in Polish can run in parallel.

---

## Implementation Strategy

### MVP First (Phases 1, 2, 3)
1. Complete Setup and Foundational prerequisites.
2. Complete User Story 1 (Shell & Zen Minimalist Navigation).
3. **STOP and VALIDATE**: Test navigation, drawer toggle, and responsive layout across 1440px and 390px.

### Incremental Delivery (Phases 4 through 7)
4. Add User Story 2 (Dashboard, Profile, Track Catalog).
5. Add User Story 3 (CBT Protection & decoupled exam launch).
6. Add User Story 4 (Question Bank, Study List, History, Backup redesign).
7. Add User Story 5 (Offline precache & data preservation).
8. Run Phase 8 Quality Gates (automated test scripts + screenshot capture).
