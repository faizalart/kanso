# Feature Specification: KANSO Core Platform & Non-CBT Redesign

**Feature Branch**: `011-kanso-core-platform`  
**Created**: 2026-11-28  
**Status**: Draft  
**Input**: User description: "Transform the existing SSW PM Mock Test application into KANSO. — Focus on what matters. Build the foundation of a unified Japanese learning and examination platform supporting JFT-Basic A2 and SSW Food Manufacturing (飲食料品製造業)."

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Unified KANSO Application Shell & Zen Minimalist Interface (Priority: P1)

As a Japanese language and SSW candidate, I want a calm, distraction-free application shell branded **KANSO. Focus on what matters.** across all non-CBT pages so that I can navigate between learning, question banks, history, profile, and exam preparation in a cohesive Japanese minimalist environment.

**Why this priority**: The unified shell and design system form the foundational visual and structural identity of KANSO across every non-examination screen. Without this shell, the application remains visually coupled to the single-purpose SSW PM branding.

**Independent Test**: Open the application on both desktop (1440px) and mobile (390px) viewports, navigate through every non-CBT page (Home/Landing, Dashboard, Mock Test Setup, Question Bank, Study List, Exam History, Profile/Settings, Backup & Data), and verify consistent warm ivory surfaces, charcoal typography, clean editorial layouts, responsive navigation drawer, and zero horizontal overflow.

**Acceptance Scenarios**:

1. **Given** a candidate opens KANSO for the first time or returns to the app, **When** the home/landing view loads, **Then** the interface displays the **KANSO.** identity ("Focus on what matters.") using a restrained neutral palette (warm ivory background, charcoal typography, crisp hairline dividers, generous whitespace) with zero decorative gradients or generic SaaS clutter.
2. **Given** a candidate is on any non-CBT page, **When** they use the primary navigation (sidebar on desktop, slide-out drawer on mobile), **Then** they can switch cleanly between Home/Dashboard, Exam Tracks/Setup, Question Bank, Study List, History & Statistics, Profile & Settings, and Backup & Data with active route highlighting and zero broken links.
3. **Given** a candidate switches the interface language (Indonesian, English, Japanese), **When** the language selection changes, **Then** all navigation labels, headings, and shell metadata update immediately across the KANSO shell.

---

### User Story 2 — Shared Candidate Profile, Unified Dashboard & Multi-Track Overview (Priority: P1)

As a candidate preparing for Japanese certification, I want a unified dashboard and candidate profile that tracks my study goals, active sessions, and readiness across examination tracks so that I can resume my work immediately and see what matters most.

**Why this priority**: Candidates need a centralized starting point that supports both SSW Food Manufacturing and the upcoming JFT-Basic A2 track without forcing them into identical rules or showing fake/placeholder functionality.

**Independent Test**: Open the Profile/Settings view, update the candidate name, target track, and target exam date, return to the Dashboard, verify persistence across page reloads, verify the active session resume banner if an SSW PM session is in progress, and verify that both SSW Food Manufacturing and JFT-Basic A2 appear as independent modules (with JFT-Basic A2 clearly marked as ready for future module integration rather than offering fake exam interactions).

**Acceptance Scenarios**:

1. **Given** a candidate opens the Candidate Profile & Settings page, **When** they enter their name, target examination track, and optional target date, **Then** the platform saves their profile locally and reflects it on the Dashboard and exam metadata.
2. **Given** an interrupted or in-progress SSW Food Manufacturing exam session exists, **When** the candidate visits the Dashboard, **Then** a prominent resume banner allows them to return directly to that session at the exact question and remaining time where they left off.
3. **Given** the Dashboard displays supported platform tracks, **When** the candidate views the track catalog, **Then** **SSW Food Manufacturing (飲食料品製造業)** is fully active for Mock Tests and Practice, while **JFT-Basic A2** is represented cleanly as an independent track with accurate status (no simulated or broken exam launch buttons).

---

### User Story 3 — Independent Module Architecture & Strict SSW PM CBT Protection (Priority: P1)

As a candidate taking an SSW Food Manufacturing mock examination, I want the active CBT examination screen to remain 100% identical in layout, controls, behavior, and scoring to the established Prometric/JPF simulator so that my exam preparation and muscle memory are never disrupted by the KANSO non-CBT redesign.

**Why this priority**: Preserving the proven SSW PM CBT experience is an absolute, non-negotiable invariant. Any visual leakage from the new Zen shell or behavioral change to the timer, navigation, or scoring would break exam fidelity.

**Independent Test**: Launch an SSW Food Manufacturing Mock Test (70 minutes, 40 questions) and Practice session from the redesigned KANSO setup page; verify that entering exam mode removes the KANSO shell/atmosphere completely and renders the exact SSW PM CBT interface (centered deadline timer, question map grid, answer selection, furigana toggle, font size sliders, fullscreen mode, study list quick-add, flag, keyboard shortcuts, submission modal, and 150-point weighted result calculation).

**Acceptance Scenarios**:

1. **Given** a candidate starts an SSW Food Manufacturing Mock Test from the redesigned setup screen, **When** the examination view renders, **Then** the KANSO sidebar, topbar, and background canvas are completely hidden, and zero KANSO shell CSS rules leak into the exam container.
2. **Given** the candidate is inside an active SSW PM CBT session, **When** they use the countdown timer, question map grid, answer choices, Furigana toggle, font size sliders, fullscreen toggle, keyboard shortcuts, flag button, or Study List quick-add, **Then** every control behaves identically to the established pre-KANSO baseline.
3. **Given** the candidate finishes and submits the SSW PM CBT exam, **When** the submission confirmation and result calculation execute, **Then** the score is computed using the existing SSW PM 150-point weighted model and transitions cleanly back into the redesigned KANSO Result & Review interface.

---

### User Story 4 — Redesigned Non-CBT Learning, Question Bank, History & Data Interfaces (Priority: P2)

As a candidate reviewing past exams and studying difficult vocabulary, I want the Question Bank, Study List, Exam History, Result Review, Progress Statistics, and Backup & Data pages redesigned in the KANSO minimalist system while keeping every existing study and data capability intact.

**Why this priority**: Once the shell, dashboard, and CBT protection boundaries are established, all secondary learning and management surfaces must share the same calm visual language and functional reliability.

**Independent Test**: Exercise each secondary page in turn—filter and paginate the Question Bank, add/remove items in the Study List and launch a Study List practice session, inspect past results and review cards in History, and export/import a backup archive—confirming zero loss of existing features.

**Acceptance Scenarios**:

1. **Given** a candidate opens the Question Bank, **When** they search, filter by package/media/status, or paginate through the library, **Then** the table renders cleanly in the KANSO design system with existing 50-item lazy pagination, Study List quick-actions, CSV import, and question editor modals fully functional.
2. **Given** a candidate opens the Study List, **When** they filter bookmarked questions, inspect Kotoba vocabulary/translations, or start a Study List practice/mock session, **Then** all bookmarks and selective translation tools operate seamlessly within the redesigned layout.
3. **Given** a candidate opens History & Statistics or Result Review, **When** they view past attempt metrics, filter review cards (All, Correct, Incorrect, Unanswered, Flagged), or launch a Retry Incorrect Questions session, **Then** all calculations, review filters, and retry workflows function accurately.
4. **Given** a candidate opens Backup & Data, **When** they export a JSON/ZIP backup or restore an existing backup file, **Then** all records (questions, sessions, study list, settings, profile) export and hydrate without data corruption.

---

### User Story 5 — Offline Resilience & Zero-Data-Loss Continuity (Priority: P2)

As a returning user with existing SSW PM mock test history, bookmarks, and custom questions stored locally on my device, I want the transition to KANSO to preserve all my local data and continue working offline without interruptions.

**Why this priority**: Existing users rely on local browser storage and offline PWA support; upgrading to the KANSO platform must never wipe existing progress or break offline access.

**Independent Test**: Load the application with pre-existing local session history, study list items, and custom questions; verify all records appear accurately in the KANSO Dashboard, History, and Study List; disable network connectivity and verify the application boots and runs offline.

**Acceptance Scenarios**:

1. **Given** a device already contains SSW PM questions, completed exam sessions, study list bookmarks, and exam preferences in local storage, **When** the KANSO update loads, **Then** 100% of existing user data remains intact and accessible in the redesigned views.
2. **Given** a user loses internet connectivity after installing or visiting KANSO, **When** they open the application or start an SSW PM Mock Test offline, **Then** the application shell, question bundles, images, and local persistence continue operating without network errors.

---

### Edge Cases

- **Unconfigured Candidate Profile**: When no custom candidate profile has been saved yet, the platform falls back gracefully to default candidate settings without blocking dashboard rendering or exam launches.
- **Interrupted Session Across Tracks**: If an active session exists in local storage without an explicit track identifier (legacy SSW PM session), the system defaults its track identity to SSW Food Manufacturing so it can be resumed safely.
- **Empty States**: When a user clears data or has zero completed exams or zero Study List bookmarks, the Dashboard, History, and Study List display calm, purposeful empty states with clear calls to action rather than broken layouts or zero-value clutter.
- **Mobile Viewport Boundaries**: On narrow viewports (e.g., 360px–390px), long Japanese titles, tables, and action bars reflow cleanly without horizontal page scrolling or clipped buttons, and interactive controls maintain comfortable touch tap targets.
- **Incomplete or Future Track Selection**: Selecting JFT-Basic A2 in track overviews must clearly communicate its preparation/upcoming module status without presenting non-functional exam start buttons or placeholder mock scores.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001 (KANSO Identity & Visual System)**: All non-CBT pages MUST implement the unified **KANSO.** ("Focus on what matters.") Japanese minimalist design system featuring a warm ivory canvas, charcoal primary typography, restrained neutral palette, generous whitespace, hairline dividers, and zero decorative gradients or generic SaaS visual clutter.
- **FR-002 (Unified Application Shell)**: The system MUST provide a shared responsive application shell (desktop sidebar, mobile navigation drawer, topbar with language switcher and offline status indicator) unifying navigation across Home/Dashboard, Exam Setup, Question Bank, Study List, History & Statistics, Profile & Settings, and Backup & Data.
- **FR-003 (Candidate Profile & Preferences)**: Users MUST be able to view and edit a local Candidate Profile (candidate name, primary target track, optional target exam date, and general app preferences) persisted locally across sessions.
- **FR-004 (Unified Dashboard)**: The Home/Dashboard view MUST consolidate active session resumption, multi-track overview cards (SSW Food Manufacturing active; JFT-Basic A2 prepared as an independent track slot), cumulative study statistics, and recent examination history.
- **FR-005 (Independent Module Architecture)**: The platform MUST structure application configuration, question packages, scoring calculation, and exam launch routing so that **SSW Food Manufacturing** and future **JFT-Basic A2** operate as independent modules with distinct rules, question banks, and scoring models, while sharing core storage, dictionary, furigana, and shell infrastructure.
- **FR-006 (Out-of-Scope Boundary for JFT Exam Engine)**: This specification MUST NOT implement the JFT-Basic A2 CBT examination engine, audio playback controller, listening/reading section flows, or JFT question content; those belong to a dedicated subsequent specification.
- **FR-007 (Absolute SSW PM CBT Protection)**: Entering an SSW Food Manufacturing Mock Test or Practice session MUST render the existing, visually and functionally unchanged SSW PM CBT interface. Global KANSO shell styles and layouts MUST be strictly isolated from active CBT examination mode (`exam-mode`).
- **FR-008 (Preservation of SSW PM CBT Controls & Scoring)**: All existing SSW PM CBT features—absolute 70-minute deadline timer, question map grid, answer selection, furigana toggle, font size sliders, fullscreen mode, keyboard shortcuts, selective translations/Kotoba lookup in practice mode, flagging, Study List quick-add, submission confirmation modal, and 150-point weighted scoring—MUST remain 100% operational.
- **FR-009 (Redesigned Secondary Surfaces)**: Question Bank (with 50-item pagination, search, filters, CSV import, and question editor), Study List (with filtering, Kotoba view, and custom session launch), Exam History, Result Review (with filter bar and Retry Incorrect Questions), and Backup & Data (JSON/ZIP export and restore) MUST be restyled into the KANSO design system without losing any existing functionality.
- **FR-010 (Zero Fake Functionality)**: Every visible button, link, and control across the KANSO interface MUST perform a real, working action or accurately represent module availability; placeholder controls or simulated non-working metrics are prohibited.
- **FR-011 (Data & Offline Continuity)**: Existing local IndexedDB data stores, question schemas, and offline PWA capabilities MUST be preserved with zero data loss for existing SSW PM users, and no external runtime dependencies or frameworks may be introduced.

### Key Entities

- **Candidate Profile**: Local user metadata representing the learner's identity and goals (name, preferred interface language, target track, target exam date).
- **Exam Track Configuration**: Independent descriptor defining the identity, rules, duration, and scoring strategy for a supported examination track (`ssw-pm` active; `jft-a2` structural slot).
- **Question Record**: Canonical learning item associated with a track and package (`setId`), containing Japanese text with `<ruby>` annotations, plain text, translations, options, media references, and answer key.
- **Examination Session**: Recorded mock test or practice attempt tied to a track, capturing timestamps, deadline, question snapshot, user answers, flags, and completion status.
- **Study List Item**: Personal bookmark referencing a question record for focused review, retaining cross-session association.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001 (Visual Consistency)**: 100% of non-CBT pages (Dashboard, Setup, Question Bank, Study List, History, Result Review, Profile/Settings, Backup) conform to one unified KANSO design token palette and layout grammar with WCAG AA text contrast ($\ge 4.5:1$ for normal text) verified across desktop (1440px) and mobile (390px) viewports.
- **SC-002 (CBT Zero-Regression Parity)**: SSW Food Manufacturing CBT screen achieves 100% functional and visual parity against the pre-KANSO baseline across all core interactions (timer countdown, question navigation, answer selection, furigana toggle, font sliders, fullscreen, keyboard shortcuts, and exam submission) with zero style leakage from the new shell.
- **SC-003 (Responsive Layout Integrity)**: Zero horizontal page overflow (`scrollWidth <= innerWidth`) and all interactive controls meet comfortable touch target ergonomics across both 1440px desktop and 390px mobile viewports on every non-CBT and CBT page.
- **SC-004 (Data & PWA Preservation)**: 100% of pre-existing local SSW PM questions, completed exam histories, and Study List bookmarks remain accessible after upgrade, and the application boots and executes an SSW PM mock test offline with zero console or HTTP 404 errors.
- **SC-005 (Architectural Decoupling)**: Adding or configuring a new examination track requires zero changes to the SSW PM CBT engine or scoring logic, confirming module independence.
- **SC-006 (Zero-Dependency Compliance)**: The platform remains 100% free of external runtime frameworks or CDN dependencies.

---

## Assumptions

- **Local-First Identity**: "Profile" and "Account" refer to a local, offline-first candidate profile stored in browser storage rather than remote cloud authentication or server-side user accounts.
- **Single-Codebase Foundation**: The existing Vanilla JavaScript, HTML5, CSS3, IndexedDB, and Service Worker stack remains the implementation foundation, refactored incrementally rather than rewritten in a third-party framework.
- **JFT-Basic A2 Scope Deferral**: While KANSO Core establishes the shared shell, track-aware architecture, and JFT-Basic A2 structural slot, the JFT-Basic A2 CBT simulator, listening audio controller, reading passage viewer, and JFT question content will be specified and implemented in a separate follow-up feature.
- **Existing Design & Architecture References**: The visual rules and architectural boundaries documented in `DESIGN.md`, `.specify/memory/constitution.md`, and `docs/KANSO-*.md` serve as the authoritative baseline for planning and implementation.
