# KANSO — Foundation Audit

> **Product**: KANSO. Focus on what matters.  
> **Repository Context**: Evolving an SSW Food Manufacturing CBT Simulator into a unified Japanese learning & examination platform (JFT-Basic A2 + SSW Food Manufacturing).  
> **Auditor**: Senior Software Architect  
> **Date**: 2026-11-28  
> **Status**: Completed  

---

## Executive Summary

This foundation audit provides a rigorous, comprehensive assessment of the codebase, development environment, and architectural assets of the repository. Derived from the **SSW PM Mock Test by Faiz** (`特定技能1号・飲食料品製造業`), the application currently operates as a zero-dependency, client-side Progressive Web Application (PWA) powered by Vanilla ES Modules, IndexedDB v2, and modern CSS.

The audit confirms that while the application is heavily tailored to SSW Food Manufacturing CBT simulation, **the foundational substrate contains dormant architectural artifacts and highly robust patterns** that make evolving it into the unified **KANSO** platform (supporting both **JFT-Basic A2** and **SSW Food Manufacturing**) exceptionally viable—provided that strict isolation boundaries are maintained.

---

## 1. Development Environment & Governance Audit

### 1.1 Project Constitution (`.specify/memory/constitution.md`)
- **Version**: 1.1.0 (Ratified 2026-11-09).
- **Core Principles**:
  1. *Preserve Existing Functionality*: Protects active CBT exam simulation (`body.exam-mode`, `renderExam()`, absolute countdown timer, furigana toggle, font size sliders, question map grid) against unsolicited refactoring.
  2. *Data Integrity & Schema Preservation*: Mandates stable composite question IDs (`${setId}::${q.id}`), separation of universal mandatory fields vs contextual provenance fields, HTML `<ruby>` constraints, and prohibits destructive changes to IndexedDB stores.
  3. *Minimal Changes & Scoped Impact*: Requires surgical, isolated modifications.
  4. *UI Consistency & Zen White Design System*: Mandates strict adherence to `DESIGN.md` with anti-slop dials (`ENERGY 1`, `RHYTHM 1`, `MOTION 1`), 3-file CSS architectural separation (Zone A for CBT vs Zone B for Zen non-CBT pages), and WCAG AA contrast (with AAA stretch).
  5. *Mobile Responsiveness & Multi-Viewport Parity*: Requires responsive layout across desktop (1440px) and mobile (390px/360px) viewports with touch ergonomics.
  6. *Performance & Zero-Dependency PWA*: Strictly enforces native HTML5, modern CSS, vanilla ES2022+ JS, zero runtime npm packages, zero external CDNs, and offline capability.
  7. *Empirical Verification*: Requires headless Chromium CDP scripts and Node.js assertion suites.
  8. *Architectural Documentation*: Enforces `R-31` One-Line Decision Rationales.
- **Tiered Quality Gates**: 4 tiers (Tier 1: Docs -> Tier 2: Data -> Tier 3: UI/CSS -> Tier 4: CBT Engine & IndexedDB).

### 1.2 Spec Kit Workflows & Feature History
- **Location**: `.specify/` and `specs/`
- **Installed Integrations**: `agy` (Antigravity CLI integration with PowerShell script driver).
- **Completed Features** (10 sequential specs):
  - `001-fix-pwa-cache-cleanup`: Fixed Service Worker cache deletion bugs and protected foreign origin caches (specifically recognizing same-origin `jft-practice*` caches).
  - `002-bank-soal-lazy-pagination`: Replaced full-DOM rendering in question bank with windowed 50-item pagination.
  - `003-fix-exam-scroll-lock`: Prevented viewport bounce and sticky scroll conflicts during CBT sessions.
  - `004-global-swipe-tab-navigation`: Added swipe gesture detection across top-level tabs.
  - `005-bank-to-study-list`: Integrated question bookmarking into a dedicated `studyList` store.
  - `006-study-list-ux-refinement`: Added search, filtering, and dedicated study sessions for bookmarked questions.
  - `007-practice-mode-translations`: Introduced interactive Indonesian translations in untimed practice mode.
  - `008-practice-selective-translation-kotoba`: Implemented granular sentence-level translation toggles and vocabulary lookups.
  - `009-cbt-shortcuts-zoom-kotoba`: Integrated JMdict dictionary files, keyboard shortcuts (v2/US3 layouts), and question zoom.
  - `010-practice-review-retry-shortcuts-fullscreen`: Added Android fullscreen orientation locking, review navigation shortcuts, and retry-incorrect-answers workflow.

### 1.3 Anti-Slop Skills & Behavioral Filters
- **Location**: `.agents/skills/` (and `.gemini/skills/`)
- **Installed Skills**:
  - `antislop`: Core filter enforcing purpose tests, craftsman standards (C-1 to C-4), and anti-slop dials. Global preference resolved to `during`.
  - `antislop-ui`: Visual design guidelines against gratuitous decorations, gradients, or AI-generic cards.
  - `antislop-copywriting`: Editorial voice, calm concise Japanese-learning copy, eliminating AI boilerplate.
  - `antislop-human`: Accessibility enforcement, contrast validation scripts (`contrast-check.py`), keyboard focus.
  - `antislop-layoutmobile`: Mobile reflow, tap target standards (min 44×44px), scroll lock prevention.
  - `antislop-code`: Comment hygiene, keeping explanations technical and concise.
  - `speckit-*`: 9 Spec Kit lifecycle skills (`speckit-specify`, `speckit-plan`, `speckit-tasks`, `speckit-implement`, etc.).

---

## 2. Technical Codebase Audit

### 2.1 Codebase File Topology & Volume
| File | Size | Role | Lines / Details |
|---|---|---|---|
| `app.js` | 370 KB | Monolithic State Machine & UI View Controller | 8,282 lines (Monolith) |
| `db.js` | 6 KB | IndexedDB Wrapper with in-memory Map fallback | 171 lines |
| `utils.js` | 15 KB | Helper routines, sanitizers, formatting, scoring | 458 lines |
| `archive.js` | 8.5 KB | ZIP backup generation & hydration using fflate | 196 lines |
| `seed-data.js` | 222 KB | Hardcoded baseline questions (Ujian 1 + Tipe 2) | Static seed objects |
| `sw.js` | 5.3 KB | Service Worker (PWA offline caching) | 181 lines (`shell-v42`) |
| `index.html` | 10 KB | Single-Page Application DOM Skeleton | 258 lines |
| `styles.css` | 77 KB | Base styles & Zone A CBT Exam stylesheets | 406 compressed blocks |
| `ZEN-APP-SHELL.css`| 37 KB | Zone B Global shell, Zen atmosphere, sidebar | Clean CSS tokens |
| `HOME-DASHBOARD.css`| 11.6 KB| Zone B Home catalog & active session resume | Scoped to `.home-dashboard`|
| `ZEN-PAGES.css` | 60 KB | Zone B Non-CBT pages (Bank, History, Study) | Scoped to `.zen-page` |
| `QUESTION-EDITOR-UPDATES.css` | 41.5 KB | Modal question editor & preview overrides | Scoped to editor modal |

### 2.2 Application Architecture: The Monolith Analysis
The entire application logic currently resides inside a single 8,282-line file: `app.js`.
- **Global State (`state`)**:
  - A single in-memory reactive state object managing: `page`, `lang`, `questions`, `sessions`, `activeSession`, `settings`, `examPrefs`, `examShortcuts`, `studyList`, `bankFilter`, `setup`, `bankPage`.
  - Exposed globally to `window.state` for DevTools inspection and testing.
- **Routing & View Switching**:
  - Hashless single-page state switching driven by `go(page)` and `render()`.
  - Supported pages: `home`, `setup`, `bank`, `history`, `study`, `backup`, `exam`, `result`, `review`.
  - When switching to `exam`, `document.body` receives `.exam-mode`, which hides the sidebar and topbar, rendering `.exam-shell`.
- **Event Handling**:
  - Global event delegation pattern in `handleAction(action, el)` responding to `data-action="..."` click and keydown attributes.
  - Specialized touch swipe handler (`initSwipeNavigation()`) for tab switching.

### 2.3 CBT Examination Engine
- **Primary Function**: `renderExam()` (lines 4524–4924 in `app.js`).
- **Layout & Visual Model**:
  - Matches the official Prometric / JPF Computer-Based Testing interface.
  - Three-tier layout:
    1. *Exam Header*: Exam/Section Title, Center-Aligned Absolute Countdown Timer (`fmtDurationHMS`), Finish Exam button.
    2. *Exam Meta Strip*: Test name, candidate name.
    3. *Main Workspace*: Left navigation rail with question map grid (`1..40`), central question card (instruction, prompt with ruby, optional image diagram, answer choices A, B, C or D), bottom tool bar (⚙ settings, ▦ toggle question map, ⛶ fullscreen, `+`/`✓` study list, F furigana toggle, practice translation & reveal buttons), and navigation bar (⚑ Flag, ‹ Back, Next ›).
- **Timer Mechanics**:
  - Driven by `startExamTicker()` with 1000ms intervals.
  - Based on absolute deadline epoch timestamp (`deadline = startedAt + durationMinutes * 60000`). If user refreshes or reopens the browser, the time remaining remains exact.
- **Scoring Engine (`rawStats()` in `utils.js`)**:
  - Computes `correct`, `wrong`, `unanswered`, `percent`, `weightedScore`, and `maxWeightedScore`.
  - Default weight: `3.75` points per question (40 questions = 150 points max for SSW Food Manufacturing).
  - Practice mode supports instant answer checking and selective sentence translation.

### 2.4 IndexedDB & Storage Layer (`db.js`)
- **Database Name**: `ssw-pm-mock-test-db`
- **Version**: 2
- **Object Stores**:
  - `questions` (keyPath: `id`): Question library.
  - `themes` (keyPath: `id`): **Dormant store** (present in schema, unused by SSW PM).
  - `passages` (keyPath: `id`): **Dormant store** (present in schema, unused by SSW PM).
  - `sessions` (keyPath: `id`): Test sessions (in-progress, completed, interrupted).
  - `meta` (keyPath: `key`): App settings, seed tracking flags.
  - `audioGroups` (keyPath: `id`): **Dormant store** (present in schema, unused by SSW PM).
  - `studyList` (keyPath: `id`): Bookmarked question references.
- **Fail-Safe Mechanism**: Includes an automatic `memoryFallback` using in-memory `Map` instances if IndexedDB is blocked or unsupported (e.g. private browsing mode).

### 2.5 PWA & Service Worker (`sw.js`)
- **Cache Name**: `ssw-pm-mock-test-shell-v42`
- **Cache Strategy**:
  - Network-first for mutable assets (`/assets/questions/`, `.json`, `app.js`, `sw.js`).
  - Cache-first with offline fallback for static shell assets.
  - Dedicated cache clean-up routine in `activate` event evicts obsolete `ssw-pm-mock-test-shell-*` caches while strictly preserving third-party or foreign same-origin caches.
- **Manifest**: `manifest.webmanifest` defining standalone PWA display, orientations, and icons.

### 2.6 Question Bank & Data Import Pipelines
- **Pre-packaged Data**:
  - `data/` contains 25+ JSON packages: 16 official exam keys (`ssw-pm-kunci-ujian-1.json` through `16.json`), 10 Nguyen practice packs (`latsol-nguyen-01.json` through `10.json`), 10 OTAFF practice packs (`latsol-otaff-pm51-01` to `10`), bonus sets, calculation sets, and specialized labs (Bacteria Lab, Temperature Lab, HACCP, Allergens).
- **Import Methods**:
  - Automated additive loader (`ensureAllBuiltinSetsLoaded()`): Fetches static JSON bundles and calls `importAdditiveQuestionSet()`.
  - Custom JSON backup import (`importBackupFile()`).
  - CSV Delimited Importer (`openCSVImport()`, `parseCSVText()`, `makeCSVQuestion()`) supporting auto-detection of comma/semicolon/tab and mapping to question schema.
- **Vocabulary Sidecars**:
  - `sharedKotobaDictionary.json` (1,673 Japanese-Indonesian vocabulary terms with definitions, part of speech, kanji readings).
  - `kotobaMapping.json` (associates question/option spans to dictionary entries).
  - `kotoba-dan-kategori-tambahan.json` (specialized industry terminology additions).

### 2.7 Media Rendering: Audio & Image Analysis
- **Image Pipeline**:
  - Question diagram images (`assets/questions/*.png`) referenced via `q.questionImage` or `q.media[]`.
  - Processed and converted to Blob URLs via `mediaURL()` with an internal `objectURLs` cache to prevent memory leaks.
  - Image frame sizing classes (`.image-size-medium`, `.image-size-large`, `.image-ratio-auto`).
- **Audio Pipeline Status**:
  - **Currently Dormant in SSW PM**: SSW Food Manufacturing exams do not contain listening comprehension.
  - *However*, `styles.css` already contains `.audio-player-panel`, `.audio-player-panel audio`, `.audio-limit-note`, and `.audio-empty` rules.
  - Furthermore, `db.js` already provisions the `audioGroups` store!
  - *Architectural Finding*: Audio playback infrastructure was planned in the ancestral project but never connected to the active UI state machine in `app.js`.

### 2.8 User Progress & Session History
- **Session Records**: Stored in `sessions` store with timestamps, duration, question array, answers map, flags, and score metadata.
- **Session Recovery**: Interrupted sessions can be resumed directly from the home dashboard resume banner.
- **Retry Feature**: Slices incorrectly answered questions from a finished session and launches a new sub-session linked via `originSessionId` and `originExamTitle`.
- **Study List**: Independent bookmarking store linking questions across exams with personal study progress.

---

## 3. Findings & Architectural Debt Analysis

| Area | Observation | Architectural Risk / Debt |
|---|---|---|
| **Monolithic `app.js`** | 8,282 lines in a single file combining UI templates, routing, DB operations, CSV parsing, CBT exam rendering, and swipe gestures. | High regression risk during updates; difficult to test modularly; JFT logic would inflate this to >15,000 lines if not decoupled. |
| **Domain Coupling** | Food manufacturing terminology (`食品`, `特定技能1号・飲食料品製造業`) is hardcoded directly into the app shell, sidebar, and exam progress rail. | JFT candidates would see irrelevant SSW PM branding and industry-specific indicators. |
| **Scoring Hardcoding & Equating Mandate** | Scoring calculation in `utils.js:381` defaults question points to `3.75` (SSW PM specific formula: 40 × 3.75 = 150). | Incompatible with JFT-Basic. Official JFT-Basic scores (10–250) use **statistical equating** across forms (evaluating A1: 145–174, A2.1: 175–199, A2.2: 200–250 since August 2026), with no minimum passing score for any individual section (assessment is comprehensive across all four sections). KANSO must **never invent a scoring formula or multiplier** to simulate official scaled scores or impose sectional fail hurdles; raw practice metrics (correct/total, %) must be kept strictly distinct from unofficial diagnostic estimates. |
| **Dormant Assets** | `themes`, `passages`, and `audioGroups` stores exist in `db.js` and `styles.css`, but lack driver logic in `app.js`. | Confuses developers if undocumented; however, it represents a major head-start for JFT implementation. |
| **Service Worker Version Drift** | `index.html` loads `app.js?v=ssw41`, `sw.js` uses `shell-v42`, and `app.js:8270` registers `sw.js?v=ssw39`. | Minor version mismatch can cause stale asset caching or redundant downloads during offline updates. |

---

## 4. Reusability Matrix for KANSO

| Module / Component | Current Implementation | Reusability for KANSO | Action for Unified Platform |
|---|---|---|---|
| **Database Wrapper (`db.js`)** | IndexedDB with in-memory Map fallback | **100% Reusable** | Keep intact; upgrade schema version from 2 to 3 to add exam track metadata index. |
| **Archive & Backup (`archive.js`)** | fflate-based ZIP & JSON backup | **100% Reusable** | Reusable for unified multi-track candidate data exports. |
| **Furigana & Ruby Sanitizer** | `richHTML()`, `<ruby>` parser | **100% Reusable** | Shared Japanese rendering across both JFT and SSW PM. |
| **Kotoba & JMdict Pipeline** | `resolveKotobaEntries()`, sidecar dictionaries | **100% Reusable** | Shared vocabulary system across both tracks. |
| **Zen White UI Tokens** | `ZEN-APP-SHELL.css`, `ZEN-PAGES.css` | **95% Reusable** | Serves as the core visual foundation for KANSO platform shell. |
| **SSW PM CBT Engine** | `renderExam()`, Zone A stylesheets | **100% Preserved** | Isolate inside `SswPmExamDriver` under Zone A protection boundaries. |
| **Question Bank Pagination** | 50-item windowed lazy pagination | **90% Reusable** | Generalize filter dropdowns to support track filtering (`track: 'ssw-pm' \| 'jft-a2'`). |
| **Study List Architecture** | `studyList` store, quick-add buttons | **95% Reusable** | Shared cross-track bookmark repository. |
| **Audio Infrastructure** | Dormant CSS & DB store | **Foundation Ready** | Implement modern Audio Controller for JFT Listening section. |
| **Sidebar & Topbar UI** | Hardcoded SSW PM branding | **Needs Refactoring** | Replace hardcoded text with dynamic KANSO shell track switcher. |

---

## 5. Conclusion & Architectural Verdict

The existing repository is exceptionally well-engineered in its visual discipline, offline reliability, and CBT fidelity. Its zero-dependency Vanilla JS architecture makes it lightning fast and immune to framework deprecation.

Rather than a destructive rewrite, the platform evolution must follow a **Strangler-and-Shield pattern**:
1. **Shield Zone A**: Freeze and encapsulate the existing SSW PM CBT engine.
2. **Abstract the Platform Shell**: Generalize the navigation, dashboard, and settings into the unified **KANSO** design.
3. **Pluggable Exam Drivers**: Establish an `ExamDriver` interface allowing SSW PM and JFT-Basic to operate under distinct examination rules, timers, and scoring models (150-pt weighted formula for SSW PM vs 60-minute multi-section progression with no individual section limits, max 2 audio plays, irreversible section advancement, empirical raw metrics, and unofficial diagnostic level bands for JFT-Basic) while sharing underlying database, vocabulary, and rendering infrastructure.
