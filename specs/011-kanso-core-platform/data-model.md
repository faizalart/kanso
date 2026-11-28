# Data Model: KANSO Core Platform & Non-CBT Redesign

**Feature**: `011-kanso-core-platform`  
**Phase**: 1 — Design  
**Date**: 2026-11-28

---

## 1. Core Entities & Schemas

### 1.1 Candidate Profile (`CandidateProfile`)
Local candidate metadata stored offline in the existing `meta` store under key `candidateProfile`.

- **Storage Location**: IndexedDB `ssw-pm-mock-test-db` store `meta`, key `'candidateProfile'`
- **Schema**:
  ```typescript
  interface CandidateProfile {
    name: string;               // Display name (default: "Kandidat KANSO" / "Faiz")
    targetTrack: 'ssw-pm' | 'jft-a2'; // Active focus track
    targetDate: string | null;  // ISO date string "YYYY-MM-DD" or null
    language: 'id' | 'ja' | 'en'; // Active interface language
    updatedAt: number;          // Timestamp (Date.now())
  }
  ```
- **Validation Rules**:
  - `name`: Sanitized string, 1 to 50 characters, trimmed of surrounding whitespace.
  - `targetTrack`: Must be one of registered track IDs (`'ssw-pm'` or `'jft-a2'`).
  - `language`: Must be `'id'`, `'ja'`, or `'en'`.
  - Missing or corrupt profile falls back gracefully to default:
    `{ name: 'Kandidat KANSO', targetTrack: 'ssw-pm', targetDate: null, language: 'id', updatedAt: Date.now() }`.

---

### 1.2 Track Descriptor (`TrackDescriptor`)
Static in-memory registry defining supported learning and examination tracks.

- **Storage Location**: Static in-memory registry in `app.js` (or modular `tracks.js`).
- **Schema**:
  ```typescript
  interface TrackDescriptor {
    id: 'ssw-pm' | 'jft-a2';
    nameJa: string;             // Japanese official title
    nameId: string;             // Indonesian display title
    nameEn: string;             // English display title
    status: 'active' | 'upcoming'; // Module availability status
    durationMinutes: number;    // Standard exam duration
    questionCount: number;      // Standard exam question count
    sections: Array<{
      id: string;
      titleJa: string;
      titleId: string;
      approxCount: number;
    }>;
    scoringModel: 'weighted-150' | 'raw-diagnostic';
    descriptionId: string;
    officialUrl: string;
  }
  ```
- **Instances**:
  1. `ssw-pm`:
     - `status`: `'active'`
     - `durationMinutes`: `70`
     - `questionCount`: `40`
     - `scoringModel`: `'weighted-150'` (Prometric weighted 150 points model)
  2. `jft-a2`:
     - `status`: `'upcoming'` (informational only in this spec; zero fake mock buttons)
     - `durationMinutes`: `60`
     - `questionCount`: `~50` (~12 per section)
     - `sections`: `['vocab', 'expr', 'listen', 'read']`
     - `scoringModel`: `'raw-diagnostic'` (comprehensive assessment, no section pass hurdle)

---

### 1.3 Question Record (`QuestionRecord`)
Existing canonical question schema preserved intact with zero breaking modifications (Constitution §II).

- **Storage Location**: IndexedDB store `questions`
- **Schema**:
  ```typescript
  interface QuestionRecord {
    // Universal Mandatory Fields
    id: string;                 // Stable question key (e.g., "1", "12")
    setId: string;              // Package identifier (e.g., "ujian-1", "tipe2-nguyen1")
    setName: string;            // Human-readable package label
    points: number;             // Standard points (e.g., 3.75)
    prompt: string;             // HTML-annotated Japanese prompt (<ruby> Kanji)
    instructions: string;       // Instructions in Japanese/Indonesian
    explanation: string;        // Answer explanation and key vocabulary
    correctAnswer: string;      // Expected answer string
    correctIndex: number;       // Zero-based index of correct option (0, 1, 2)
    options: Array<{
      id: string;               // "A", "B", "C", "D"
      text: string;             // Japanese option text (with <ruby> where applicable)
      translation: string;      // Indonesian/English translation
    }>;
    promptTranslation: string;  // Full prompt translation

    // Contextual & Provenance Fields (Optional)
    sourcePdf?: string;
    sourcePage?: number;
    pdfPage?: number;
    questionImage?: string;     // Base64 or Blob reference
    imageMediaId?: string;
    imageSize?: string;
    imageRatio?: string;
    imagePosition?: string;
    questionText: string;       // Clean plain text representation (zero HTML tags, zero <ruby>)
    active?: boolean;
    createdAt?: number;
    updatedAt?: number;
  }
  ```
- **Validation Invariants**:
  - `questionText` MUST ALWAYS remain pure plain text without HTML tags or `<ruby>` tags.
  - Question identity is composite: `${setId}::${id}`.

---

### 1.4 Examination Session (`SessionRecord`)
Preserves existing session state and resume capabilities across app reloads.

- **Storage Location**: IndexedDB store `sessions`
- **Schema**:
  ```typescript
  interface SessionRecord {
    id: string;                 // Session UUID or timestamp ID
    setId: string;              // Package ID or "practice" / "study-list"
    mode: 'exam' | 'practice';  // CBT mode
    track?: 'ssw-pm' | 'jft-a2'; // Track association (defaults to 'ssw-pm')
    startedAt: number;          // Timestamp start
    deadline: number;           // Absolute timestamp deadline (for 70m countdown)
    remainingSeconds?: number;  // Pause/resume remaining time
    currentQuestionIndex: number;
    questions: Array<QuestionRecord>; // Snapshot of questions
    answers: Record<string, number>;  // Map questionId -> selectedOptionIndex
    flags: Record<string, boolean>;   // Map questionId -> boolean flagged
    completed: boolean;         // Completion state
    completedAt?: number;
    score?: {
      correctCount: number;
      totalQuestions: number;
      scorePoints: number;      // Calculated out of 150 (SSW PM)
      passed: boolean;
      percentage: number;
    };
  }
  ```

---

### 1.5 Study List Item (`StudyListItem`)
Question bookmarks for targeted review and practice.

- **Storage Location**: IndexedDB store `studyList`
- **Schema**:
  ```typescript
  interface StudyListItem {
    id: string;                 // Composite key `${setId}::${questionId}`
    setId: string;
    questionId: string;
    addedAt: number;
    notes?: string;
    track?: 'ssw-pm' | 'jft-a2';
  }
  ```

---

## 2. Design System Tokens (Zen White Digital Library)

All non-CBT views strictly use these CSS Custom Properties defined on `:root`:

```css
:root {
  /* Canvas & Atmospheric Surfaces */
  --zen-bg: #faf9f5;
  --zen-surface: rgba(255, 255, 255, 0.86);
  --zen-surface-solid: #ffffff;
  --zen-surface-subtle: rgba(245, 244, 239, 0.7);

  /* Typography & Hairlines */
  --zen-ink: #171717;
  --zen-muted: #4a4a45;
  --zen-line: #dfdfd9;
  --zen-line-strong: #c8c8c0;

  /* Semantic Accents (WCAG AA Compliant) */
  --zen-accent: #4a6720;       /* Muted Sage / Olive - Primary Actions & Correct */
  --zen-accent-hover: #3b5319;
  --zen-accent-subtle: #f0f4ea;
  --zen-danger: #9e2a2b;       /* Restrained Crimson - Destructive Actions & Wrong */
  --zen-danger-subtle: #fdf2f2;
  --zen-warn: #b87333;         /* Amber - Flags & Warnings */
  --zen-warn-subtle: #fcf6ee;

  /* Metrics & Dimensions */
  --zen-sidebar-width: 188px;
  --zen-topbar-height: 52px;
  --zen-radius-sm: 3px;
  --zen-radius-md: 6px;
  --zen-transition: 0.12s ease;
}
```

---

## 3. State Transitions

### Navigation & View State Lifecycle
```text
[Init / Page Load]
       │
       ▼
Read 'candidateProfile' from DB
       │
       ├─► (Profile found) ──► Set activeTrack & candidateName in State
       └─► (No profile)    ──► Set default { name: 'Kandidat KANSO', targetTrack: 'ssw-pm' }
       │
       ▼
Check for active/interrupted Session in DB
       │
       ├─► (Active session exists) ──► Render Resume Banner on Dashboard
       └─► (No active session)     ──► Render Clean Standard Dashboard
       │
       ▼
User Navigates Route
       ├─► Route: 'home'       ──► Mount #page-home (Dashboard & Track Overview)
       ├─► Route: 'setup'      ──► Mount #page-setup (Exam/Practice Track Setup)
       ├─► Route: 'bank'       ──► Mount #page-bank (Question Bank & Lazy Pagination)
       ├─► Route: 'studylist'  ──► Mount #page-studylist (Bookmarks & Kotoba View)
       ├─► Route: 'history'    ──► Mount #page-history (Attempts & Performance)
       ├─► Route: 'profile'    ──► Mount #page-profile (Candidate Settings & Target Track)
       ├─► Route: 'backup'     ──► Mount #page-backup (JSON/ZIP Export & Hydration)
       └─► Route: 'exam'       ──► Mount Zone A CBT (body.exam-mode, Shell completely hidden)
```

---

## 4. Constitution & Integrity Checklist

- [x] IndexedDB database version remains v2 (no premature schema migrations).
- [x] `questions` store preserves universal mandatory and contextual fields without data loss.
- [x] Plain-text `questionText` remains free of HTML tags and `<ruby>`.
- [x] Zone A active examination state continues using original session and question models.
- [x] Candidate profile changes are strictly local, offline-first.
