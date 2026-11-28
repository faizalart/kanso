# KANSO — Migration & Implementation Strategy

> **Target**: Evolving the SSW Food Manufacturing application into the unified **KANSO** platform.  
> **Key Architectural Mandates**:  
> 1. Zero regression on the active SSW Food Manufacturing CBT simulator.  
> 2. Zero-dependency Vanilla JS architecture (ES Modules, HTML5, CSS3).  
> 3. Zero data loss for existing candidate examination histories and Study Lists.  

---

## 1. Migration Roadmap Overview

The migration is structured into **5 disciplined phases**, adhering strictly to the Tiered Quality Gates of the project Constitution:

```
[ Phase 0: Baseline & Guardrails ]
               ↓
[ Phase 1: Core Modularization & Decoupling ]
               ↓
[ Phase 2: KANSO Shell & Unified Dashboard ]
               ↓
[ Phase 3: JFT-Basic A2 Engine & Audio Pipeline ]
               ↓
[ Phase 4: Integration, Verification & Release ]
```

---

## 2. Phase-by-Phase Execution Plan

### Phase 0: Baseline & Guardrails
- **Objective**: Freeze baseline behavior and establish automated headless regression tests for all existing features.
- **Actions**:
  1. Capture automated baseline CDP screenshots (Desktop 1440px and Mobile 390px) for:
     - SSW PM Exam screen (`body.exam-mode`)
     - Home Dashboard & Resume Banner
     - Bank Soal (Lazy Pagination & Filters)
     - Study List & Kotoba Details
     - Riwayat Hasil & Review Cards
  2. Run the full suite of existing tests in `tests/`:
     - `tests/test-19-paket-integration.mjs`
     - `tests/test-exam-scroll-lock.mjs`
     - `tests/test-feature-009-shortcuts.mjs`
     - `tests/test-feature-010-keyboard-shortcuts.mjs`
     - `tests/test-study-list-ux-refinement.mjs`
  3. Verify all baseline tests pass with zero warnings.

---

### Phase 1: Core Modularization & Decoupling
- **Objective**: Break the 8,282-line `app.js` monolith into cohesive ES Modules without altering runtime DOM output or logic.
- **Module Decomposition Map**:

```
kanso/
├── js/
│   ├── app.js                          # Main bootstrapping & routing entry point (~300 lines)
│   ├── core/
│   │   ├── state.js                    # Reactive global state container
│   │   ├── db.js                       # IndexedDB v3 wrapper (upgraded from db.js)
│   │   ├── i18n.js                     # Internationalization dictionaries (ID, EN, JA)
│   │   ├── shortcuts.js                # Keyboard shortcut normalization & binding
│   │   ├── gestures.js                 # Mobile swipe navigation handlers
│   │   └── media.js                    # Blob URL cache & image/audio resolvers
│   ├── cbt/
│   │   ├── BaseExamDriver.js           # Abstract exam engine lifecycle
│   │   ├── SswPmExamDriver.js          # Frozen Zone A CBT simulator (extracted from renderExam)
│   │   └── JftExamDriver.js            # JFT-Basic 4-section simulator with audio/passage support
│   ├── modules/
│   │   ├── ssw/
│   │   │   ├── ssw-config.js           # SSW package definitions, 3.75 pt weighting
│   │   │   └── ssw-loader.js           # Additive loader for 16 exam keys & latsol sets
│   │   └── jft/
│   │       ├── jft-config.js           # JFT-Basic 4-section rules, raw metrics & diagnostic bands
│   │       ├── jft-loader.js           # JFT package bundles (~50 Qs), passages, audio bundles
│   │       └── jft-audio.js            # HTML5 Audio playback manager & play limits (max 2)
│   └── ui/
│       ├── shell.js                    # KANSO sidebar, topbar, track switcher
│       ├── dashboard.js                # Unified candidate dashboard & resume banner
│       ├── bank.js                     # Question bank view with track tabs & pagination
│       ├── study.js                    # Cross-track Study List view & session launcher
│       ├── history.js                  # Riwayat hasil & session review cards
│       ├── backup.js                   # JSON/ZIP backup & restore UI
│       └── modals.js                   # Modal dialog, confirmation, and toast manager
```

- **Safety Invariant**:
  - Functions exported to `window` during the transition phase to guarantee that inline `onclick` attributes and existing test scripts continue functioning without disruption.

---

### Phase 2: KANSO Shell & Unified Dashboard
- **Objective**: Introduce KANSO brand identity and cross-track dashboard while preserving SSW PM accessibility.
- **Actions**:
  1. **Shell Evolution**:
     - Sidebar branding evolves to **KANSO** (`KANSO. Focus on what matters.`).
     - Introduce **Track Switcher** toggle:
       - `[ SSW Pengolahan Makanan ]`
       - `[ JFT-Basic A2 ]`
       - `[ Semua Modul / Ikhtisar ]`
  2. **Candidate Profile**:
     - Store candidate name, target examination, and examination date in `meta.candidateProfile`.
  3. **Dashboard Unification**:
     - Display dual readiness cards:
       - SSW PM Mock Test Readiness (Target: 65% / 97.5 pts).
       - JFT-Basic A2 Readiness (Target: 200/250 scaled score).
     - Active session resume banner supporting sessions from either track.
  4. **Question Bank & Study List**:
     - Add Track filter tab to Question Bank and Study List.
     - Preserved backward compatibility for all existing SSW PM bookmarks.

---

### Phase 3: JFT-Basic A2 Engine & Audio Pipeline
- **Objective**: Implement the dedicated JFT-Basic A2 examination module, audio playback controller, passage viewer, and empirical raw scoring / unofficial diagnostic framework.
- **Actions**:
  1. **Audio Player Controller (`js/modules/jft/jft-audio.js`)**:
     - HTML5 `<audio>` wrapper with strict play count restriction (maximum of 2 plays per question).
     - Visual playback count indicator (e.g. "Putar: 1/2") and scrub-locking during official mock testing.
     - Graceful pause/release on question navigation to prevent memory leaks and background sound overlap.
  2. **Passage Viewer (`PassageViewController`)**:
     - Responsive reading surface for reading comprehension (`読解`).
     - Synchronized display of common passage text beside active questions.
  3. **Section Flow & Irreversible Navigation (`JftSectionManager`)**:
     - Manages the 60-minute total exam duration (with **no individual section time limit**).
     - Allows free review and answer changes **within the current active section**.
     - Enforces **irreversible section transitions**: candidates cannot return to a previous section once advanced.
     - Enforces listening navigation restrictions: candidates cannot navigate back and forth to re-listen after advancing past listening items.
  4. **Empirical Raw Scoring & Diagnostic Service (`js/modules/jft/jft-config.js`)**:
     - Tallies **Raw Practice Scores**: raw correct answers out of approximately 50 questions (~12 questions per section), overall percentage, and sub-totals for each of the 4 sections:
       * Section 1: 文字と語彙 (~12 Qs)
       * Section 2: 会話と表現 (~12 Qs)
       * Section 3: 聴解 (~12 Qs)
       * Section 4: 読解 (~12 Qs)
     - **Equating Compliance**: Strictly prohibits inventing a scoring formula or multiplier to simulate official scaled scores ($10\text{--}250$).
     - Maps performance to **Unofficial Diagnostic Estimation Bands** (A1: 145–174, A2.1: 175–199, A2.2: 200–250, Below 145: unrated), with a mandatory disclaimer that official scores are computed exclusively by the Japan Foundation via statistical equating.
  5. **Data Bundles**:
     - Package official sample test questions (~50 questions, approximately 12 questions per section) and audio files into `data/jft-basic-a2-sample-bundle.json`.

---

### Phase 4: Integration, Verification & Release
- **Objective**: End-to-end empirical verification across desktop and mobile devices.
- **Verification Gates**:
  1. **Gate 1 (Scope & Zero Dependencies)**: Assert 0 external npm runtime dependencies or CDN scripts.
  2. **Gate 2 (Data Integrity)**: Assert 100% preservation of all existing SSW PM question records, session histories, and study items.
  3. **Gate 3 (Multi-Viewport Parity)**: Execute headless Chromium CDP verification across 1440px and 390px viewports. Assert zero scroll anomalies, clean audio controls, and responsive layout.
  4. **Gate 4 (Service Worker Synchronization)**: Increment shell cache to `kanso-shell-v1`, verify smooth cache migration and 100% offline functionality.

---

## 3. Database Evolution & Migration Path (IndexedDB v2 → v3)

```javascript
// db.js - Database Upgrade Implementation
const DB_NAME = 'ssw-pm-mock-test-db'; // Maintain DB name to prevent data loss!
const DB_VERSION = 3;

req.onupgradeneeded = (event) => {
  const db = req.result;
  const oldVersion = event.oldVersion;

  // Ensure all existing stores exist
  for (const s of ['questions', 'themes', 'passages', 'sessions', 'meta', 'audioGroups', 'studyList']) {
    if (!db.objectStoreNames.contains(s)) {
      db.createObjectStore(s, { keyPath: s === 'meta' ? 'key' : 'id' });
    }
  }

  // Version 3 Upgrade: Add track index for multi-module querying
  const tx = req.transaction;
  const qStore = tx.objectStore('questions');
  if (!qStore.indexNames.contains('track')) {
    qStore.createIndex('track', 'track', { unique: false });
  }

  const sStore = tx.objectStore('sessions');
  if (!sStore.indexNames.contains('track')) {
    sStore.createIndex('track', 'track', { unique: false });
  }

  // Seamless data backfill: Existing questions without track attribute default to 'ssw-pm'
  // Handled transparently in get() and all() normalization wrappers!
};
```

---

## 4. Reusable Code vs Obsolete PM-Specific Elements

| Component / Layer | Current Status in SSW PM | Action in KANSO Migration |
|---|---|---|
| **IndexedDB Wrapper (`db.js`)** | Clean promise-based DB with memory fallback | **Reuse directly**; upgrade to v3 with `track` index. |
| **ZIP/JSON Archive (`archive.js`)** | fflate-based backup serializer | **Reuse directly**; add multi-track backup metadata. |
| **Furigana Engine (`richHTML`)** | `<ruby>` HTML parser and sanitizer | **Reuse directly** across all Japanese text in JFT & SSW. |
| **Kotoba Dictionary Engine** | Sidecar dictionaries + JMdict lookup | **Reuse directly**; share 1,673+ vocabulary definitions. |
| **Lazy Table Pagination** | 50-item windowed renderer for bank soal | **Reuse directly**; add track filter tab. |
| **Zen White CSS Tokens** | Editorial hairlines, generous whitespace | **Reuse directly** as the primary KANSO design system. |
| **Hardcoded Sidebar Copy** | "SSW PM MOCK TEST BY FAIZ" | **Replace** with dynamic KANSO shell & track selector. |
| **Hardcoded Topbar Chip** | "特定技能1号・飲食料品製造業" | **Replace** with active module indicator chip. |
| **Scoring Formula in `utils.js`** | Hardcoded `3.75` point calculation | **Decouple** into module-specific strategies: SSW PM uses 150-pt weighting; JFT-Basic uses raw practice tallying & diagnostic band estimation, strictly prohibiting invented equating formulas. |
| **Exam Timing Engine** | 70-minute single countdown | **Isolate** in `SswPmExamDriver`; implement 60-minute multi-section timer without individual section limits for JFT. |

---

## 5. Architectural Risks & Mitigation Strategies

| Risk | Impact | Likelihood | Mitigation Strategy |
|---|---|---|---|
| **Monolith Decoupling Regression** | Breaking existing SSW PM CBT navigation, timer, or answers. | Medium | **Zone A Protection Boundary**: Encapsulate existing `renderExam()` into `SswPmExamDriver` without changing internal DOM generation; verify with CDP screenshot diffing. |
| **Audio Autoplay & Resource Leaks** | Mobile Safari / Chrome blocking audio playback; audio elements consuming memory. | High | **User-Gesture Audio Unlock**: Standardize playback on explicit candidate click; implement strict single-instance audio controller with `audio.pause(); audio.src = ''` on question transition. |
| **IndexedDB Quota Limits on Mobile** | Large audio files causing storage quota exceptions in private browsing. | Low | Store audio files in Service Worker CacheStorage rather than IndexedDB blobs; keep IndexedDB strictly for metadata and question text. |
| **Service Worker Cache Desync** | Stale question bundles or broken offline mode during version transitions. | Medium | Use atomic cache naming (`kanso-shell-v1`) and verify cache lifecycle via automated `tests/test-cache-cleanup-scenarios.js`. |
