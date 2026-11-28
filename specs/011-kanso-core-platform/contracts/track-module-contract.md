# Track Module Contract

**Feature**: `011-kanso-core-platform`  
**Phase**: 1 — Contracts  
**Date**: 2026-11-28

---

## 1. Overview

KANSO supports multiple independent learning and examination tracks under a unified application shell. This contract formalizes how examination tracks register with the platform, declare capabilities, and route examination execution.

---

## 2. Track Module Interface

```typescript
/**
 * Track Module Definition
 */
interface KansoTrackModule {
  // Identity & Metadata
  readonly id: 'ssw-pm' | 'jft-a2';
  readonly nameJa: string;
  readonly nameId: string;
  readonly nameEn: string;
  readonly status: 'active' | 'upcoming';
  readonly version: string;

  // Capabilities
  readonly capabilities: {
    hasCbtExam: boolean;
    hasPracticeMode: boolean;
    hasAudioPlayer: boolean;
    hasReadingPassages: boolean;
    hasSections: boolean;
    hasFurigana: boolean;
  };

  // Exam Rules
  readonly rules: {
    durationMinutes: number;
    questionCount: number;
    allowIntraSectionReview: boolean;
    allowSectionReturn: boolean;
    audioMaxPlays?: number;
    scoringModel: 'weighted-150' | 'raw-diagnostic';
  };

  /**
   * Renders the track-specific setup configuration view.
   */
  renderSetup(container: HTMLElement, onLaunch: (config: any) => void): void;

  /**
   * Initializes and returns the CBT Exam Driver.
   * (Invoked only for active modules when launching an exam).
   */
  createExamDriver(session: any, container: HTMLElement): BaseExamDriver;
}
```

---

## 3. Active vs Upcoming Tracks in KANSO Core

### 3.1 SSW Food Manufacturing (`ssw-pm`)
- **Status**: `'active'`
- **Driver**: Bound to existing `renderExam()` implementation in `app.js` and `styles.css`.
- **Capabilities**:
  ```json
  {
    "hasCbtExam": true,
    "hasPracticeMode": true,
    "hasAudioPlayer": false,
    "hasReadingPassages": false,
    "hasSections": false,
    "hasFurigana": true
  }
  ```
- **Exam Rules**: 70 minutes, 40 questions, single continuous section, 150 points weighted scoring.

### 3.2 JFT-Basic A2 (`jft-a2`)
- **Status**: `'upcoming'` (Design slot only in this specification)
- **Driver**: `null` (Engine implementation explicitly deferred to separate specification per FR-006)
- **Capabilities**:
  ```json
  {
    "hasCbtExam": false,
    "hasPracticeMode": false,
    "hasAudioPlayer": true,
    "hasReadingPassages": true,
    "hasSections": true,
    "hasFurigana": true
  }
  ```
- **UI Behavior in KANSO Core**:
  - Displayed on Dashboard as an upcoming track card.
  - Clicking track card presents a clean, informational overview dialog (structure, 4 sections, 60 minutes, CEFR A2 target, link to Japan Foundation).
  - **Zero fake launch buttons**: Exam launch buttons are omitted or replaced with clear informational indicators ("Modul sedang disiapkan").

---

## 4. Track Decoupling Invariant

1. Adding, editing, or testing the JFT-Basic A2 track module MUST NOT require changes to `SswPmExamDriver`, `renderExam()`, or SSW PM scoring rules.
2. The unified Question Bank, Study List, and History views must filter records by track without hardcoding track logic inside storage queries.
