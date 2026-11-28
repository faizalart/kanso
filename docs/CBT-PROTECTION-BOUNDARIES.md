# CBT Protection Boundaries & Isolation Specification

> **Purpose**: Establish immutable engineering boundaries to protect the active **SSW Food Manufacturing CBT Simulation Screen (Zone A)** while enabling the development of **JFT-Basic A2 (Zone C)** and the **KANSO Application Shell (Zone B)**.  
> **Authority**: Mandated by Principle I (*Preserve Existing Functionality*) and Principle IV (*UI Consistency & Zen White Design System*) of the project Constitution.  

---

## 1. Architectural Zones & Boundary Topology

KANSO enforces a strict **Three-Zone Architectural Separation**:

```
+--------------------------------------------------------------------------------+
| ZONE B: KANSO Application Shell & Non-CBT Pages                                |
| (Home Dashboard, Bank Soal, Riwayat, Study List, Backup & Data, Profile)       |
| Stylesheets: ZEN-APP-SHELL.css, HOME-DASHBOARD.css, ZEN-PAGES.css              |
| Context: body:not(.exam-mode)                                                  |
+--------------------------------------------------------------------------------+
           │                                                        │
           ▼ (Launch SSW PM Exam)                                   ▼ (Launch JFT-Basic Exam)
+---------------------------------------+  +-------------------------------------+
| ZONE A: SSW PM CBT Simulator          |  | ZONE C: JFT-Basic A2 CBT Simulator  |
| (FROZEN / PROTECTED PROMETRIC ENGINE) |  | (4-SECTION CBT SIMULATOR)           |
| Stylesheets: styles.css               |  | Stylesheets: JFT-CBT.css            |
| QUESTION-EDITOR-UPDATES.css           |  | Context: body.exam-mode.jft-exam    |
| Context: body.exam-mode.ssw-exam      |  | Controls: Audio (max 2), Passages,  |
| Controls: Furigana, 70m timer, 150pts |  | ~50 Qs, 60m total, no section limit,|
| Prometric single-section layout       |  | Irreversible section advance,       |
|                                       |  | Raw metrics & diagnostic bands      |
+---------------------------------------+  +-------------------------------------+
```

---

## 2. Zone A: SSW Food Manufacturing CBT Invariants

### 2.1 Visual & Layout Invariants (Immutable)
The SSW PM examination interface replicates the official Prometric/JPF CBT screen. Any divergence from this visual structure breaks candidate muscle memory and constitutes an architectural violation.

- **Protected DOM Selectors**:
  ```css
  body.exam-mode
  .exam-shell
  .exam-header
  .exam-header-left
  .exam-header-center
  .exam-header-right
  .exam-title-group
  .exam-name
  .exam-section-title
  .exam-clock
  .exam-timer-wrap
  .exam-header-finish
  .exam-meta-strip
  .exam-main
  .exam-progress-rail
  .exam-progress-rail-track
  .exam-progress-rail-fill
  .exam-question-map
  .question-map-grid
  .question-map-item
  .exam-workspace
  .question-card
  .question-instruction
  .question-prompt
  .question-image-frame
  .answer-list
  .answer-choice
  .answer-letter
  .answer-content
  .answer-text
  .answer-radio
  .exam-bottom
  .exam-bottom-tools
  .exam-tool-button
  .exam-nav-buttons
  .exam-flag-button
  .exam-settings-popover
  ```

- **Protected Stylesheets**:
  - `styles.css` (Contains the legacy Prometric CBT grid and button styling).
  - `QUESTION-EDITOR-UPDATES.css` (Contains question card layout updates).
  - `RICH-HTML-STYLES.css` (Contains `<ruby>` furigana display rules).

- **CBT Atmosphere Kill-Switch**:
  ```css
  /* Guarantees zero atmospheric background or mist leakage during exam-mode */
  body.exam-mode::before,
  body.exam-mode::after {
    content: none !important;
    display: none !important;
    background: none !important;
  }
  ```

---

### 2.2 JavaScript Execution & State Invariants
- **Protected CBT State Properties**:
  - `state.activeSession` (Single active exam session).
  - `state.examPrefs` (`fontSizePrompt`, `fontSizeOptions`, `showFurigana`).
  - `state.examShortcuts` (Key mappings for answer selection, flag, next, prev).
- **Protected CBT Functions**:
  - `renderExam()`: Core DOM generation function for the active exam.
  - `renderExamSettingsPopover()`: The interactive ⚙ settings popover.
  - `applyExamPrefs()`: Real-time font size and furigana CSS variable injection.
  - `syncExamViewportHeight()`: Absolute viewport locking preventing mobile scroll bounce.
  - `startExamTicker()`: 1000ms deadline ticker.
  - `finishExam()`: Submission confirmation dialog and score calculation.
  - `rawStats()`: 40 questions × 3.75 pts = 150 pts score weighting.

---

### 2.3 Serviceability Policy for Zone A
Protection does **not** mean Zone A is completely frozen against necessary maintenance. In accordance with Constitution Principle I, the following rules govern modifications:

| Modification Type | Permitted? | Condition & Scope |
|---|---|---|
| **Bug Fixes** | **YES** | Resolving mobile viewport anomalies, fixing scroll jumps, resolving alignment defects. |
| **Accessibility Improvements** | **YES** | Improving contrast, adding missing ARIA attributes, fixing keyboard focus traps. |
| **Explicit Candidate Features** | **YES** | Integrating explicitly requested controls (e.g., Study List `+` button, retry incorrect answers). |
| **Visual Re-theming** | **NO** | Applying modern SaaS styles, gradients, floating pills, or changing colors away from Prometric standards is **strictly prohibited**. |
| **Layout Reshuffling** | **NO** | Moving the timer out of the center header or eliminating the question map is **strictly prohibited**. |

---

## 3. Zone Isolation Enforcement: SSW vs JFT

To guarantee that new JFT-Basic A2 features (audio playback, section transitions, passages) never leak into or destabilize SSW PM:

### 3.1 CSS Class Scoping
- When entering SSW PM CBT: `document.body.classList.add('exam-mode', 'ssw-exam')`.
- When entering JFT CBT: `document.body.classList.add('exam-mode', 'jft-exam')`.
- All JFT-specific styles (e.g., audio player panel, split-pane passage viewer, section tabs) must be prefixed with `body.jft-exam` or reside inside `JFT-CBT.css`.

### 3.2 State Isolation
- SSW PM session objects must **never** instantiate `audioController` or `currentSectionIndex`.
- JFT audio playback must be explicitly killed (`audio.pause(); audio.src = ''`) upon any exam exit or state transition to prevent background audio leaks.

### 3.3 JFT CBT Execution Invariants (Official JPF Standards)
When executing within Zone C (`body.jft-exam`), the JFT CBT engine must adhere to official Japan Foundation testing constraints:
1. **Timing**: 60-minute overall timer across ~50 questions. **Zero individual section time limits**; candidates allocate their own time.
2. **Section Navigation**: Candidates may review and modify answers within the active section. Once advanced to the next section, **returning to any previous section is strictly prohibited**.
3. **Listening Section**: Audio play count is enforced to a **maximum of two plays**. Forward-only progression applies to listening audio questions to prevent re-listening out of sequence.
4. **Scoring Integrity & Comprehensive Evaluation**: Session records store raw correct tallies and section sub-totals. Fabricating an official scaled score formula or applying a multiplier is **strictly prohibited**. In accordance with Japan Foundation documentation, there is **no minimum passing score for any individual section**; assessment is comprehensive across all four sections based on total score. Section-level accuracy percentages are preserved solely for diagnostic guidance. Any level feedback must be labeled as an **Unofficial Diagnostic Estimate** referencing the three official CEFR/JFS levels (A1: 145–174, A2.1: 175–199, A2.2: 200–250).

---

## 4. Empirical Verification & Quality Gate Protocol

Before any pull request or deployment touching CBT code is accepted, it must pass the following empirical verification protocol:

### 4.1 Automated Headless Chromium CDP Test Protocol
```bash
# 1. Run all regression test suites
node tests/test-exam-scroll-lock.mjs
node tests/test-exam-timer-centering.mjs
node tests/test-feature-009-shortcuts.mjs
node tests/test-feature-010-keyboard-shortcuts.mjs
node tests/test-feature-010-android-fullscreen.mjs
```

### 4.2 Multi-Viewport Screenshot Verification
1. **Desktop Viewport (1440 × 900 px)**:
   - Verify 3-column balanced header with timer centered horizontally.
   - Verify question map grid (4 columns) visible on left.
   - Verify answer choices A, B, C properly aligned with radio circles.
   - Capture screenshot to artifact directory.

2. **Mobile Viewport (390 × 844 px - iPhone 14 / Modern Android)**:
   - Verify question map collapses cleanly below question or toggles via ▦ button.
   - Verify zero horizontal scrolling or clipping on toolbar buttons (⚙, ▦, ⛶, +, F, ⚑, ‹, ›).
   - Verify sticky bottom action bar has adequate tap targets (≥ 44×44px hit areas).
   - Capture screenshot to artifact directory.
