# KANSO — Unified Platform Architecture

> **Product Identity**:  
> **KANSO.**  
> *Focus on what matters.*  
>  
> **Mission**: A calm, distraction-free Japanese learning and examination platform unifying **JFT-Basic A2** and **SSW Food Manufacturing (特定技能1号・飲食料品製造業)** under a high-craft, zero-dependency Zen White digital environment.

---

## 1. High-Level System Architecture

KANSO employs a **Modular Shell & Pluggable Driver** architecture. Rather than building two separate applications or forcing two fundamentally different exam types into an awkward single format, KANSO separates shared platform services from exam-specific simulation drivers.

```mermaid
flowchart TD
    subgraph SHELL["KANSO Application Shell (Zen White Digital Library)"]
        Nav["Global Navigation (Sidebar & Mobile Drawer)"]
        TrackSwitch["Track Selector (SSW Food Mfg ⇄ JFT-Basic A2)"]
        TopBar["Global Topbar (Status, Language, Candidate Profile)"]
        Dashboard["Unified Candidate Dashboard (Readiness, Recent, Resume)"]
        StudyHub["Cross-Track Study List & Bookmark Repository"]
        BackupData["Unified Backup & Data Manager (JSON / ZIP)"]
    end

    subgraph CORE_INFRA["Shared Core Infrastructure (Zero-Dependency)"]
        DB["IndexedDB v3 (ssw-pm-mock-test-db) + Memory Fallback"]
        SW["PWA Service Worker & Cache Governance (Offline-First)"]
        Ruby["Furigana & HTML Ruby Sanitizer Pipeline"]
        Dict["Kotoba & JMdict Dictionary Service"]
        Media["Media & Blob URL Lifecycle Manager (Images + Audio)"]
    end

    subgraph DRIVERS["Pluggable CBT Examination Engines"]
        BaseEngine["Exam Engine Driver Contract (BaseExamDriver)"]
        SswDriver["SSW PM Driver (Zone A - Prometric Simulator)"]
        JftDriver["JFT-Basic A2 Driver (Zone C - 4-Section CBT Simulator)"]
    end

    SHELL --> CORE_INFRA
    SHELL --> DRIVERS
    DRIVERS --> CORE_INFRA
    BaseEngine -.-> SswDriver
    BaseEngine -.-> JftDriver
```

---

## 2. Shared Platform Components

### 2.1 Brand Identity & Shell System
- **Philosophy**: *Kanso* (簡素 - simplicity, elimination of clutter). Every screen exists solely to facilitate candidate mastery without distracting decorations, gamification noise, or extraneous animations.
- **Visual Design Standard**: **Zen White Digital Library** (governed by `DESIGN.md`):
  - **Dials**: `ENERGY 1` (serene portal), `RHYTHM 1` (editorial hairlines & generous whitespace), `MOTION 1` (instant 0.1s functional feedback).
  - **Tokens**: `--zen-bg: #faf9f5`, `--zen-surface: rgba(255, 255, 255, 0.86)`, `--zen-ink: #171717`, `--zen-muted: #4a4a45`, `--zen-accent: #4a6720`, `--zen-line: #dfdfd9`.
  - **Responsive Layout**: Transparent shell over calibrated Japanese ink atmosphere (`assets/zen-warrior-bg.png`), auto-collapsing sidebar (`188px` on desktop, off-canvas drawer on mobile), sticky topbar with multi-language selector (ID, EN, JA).

### 2.2 Shared Candidate Account & Dashboard
- **Candidate Profile**:
  - Offline-first profile stored in `meta.candidateProfile`.
  - Candidate name, target exam selection, study target date.
- **Multi-Track Progress & Readiness**:
  - **SSW PM Readiness Score**: Computed from 40-question mock exams (Target: ≥ 65% / 97.5 pts out of 150).
  - **JFT-Basic Diagnostic Readiness**: Evaluated from raw practice accuracy across the 4 test sections. To preserve psychometric integrity, raw practice scores (e.g. 42/50 correct, 84%) are kept strictly separate from official scaled scores. Unofficial diagnostic benchmarks indicate whether candidate performance aligns with A1 (145–174), A2.1 (175–199), or A2.2 passing readiness (≥ 200/250 benchmark for Specified Skilled Worker i), with an explicit notice that official JFT scores are derived exclusively via statistical equating by the Japan Foundation.
- **Active Session Resumption**:
  - Unified resume banner detecting interrupted or paused sessions from either track.
- **Cross-Track Study List**:
  - Centralized repository of difficult or flagged questions.
  - Tagged by exam track (`track: 'ssw-pm' | 'jft-a2'`), category, and date added.
  - Candidates can launch specialized study sessions or retry sessions across either track.

### 2.3 Shared Question Bank & Search
- Single unified table view with tabbed filtering:
  - `[All Questions]` | `[SSW Food Manufacturing]` | `[JFT-Basic A2]`
- Lazy windowed pagination (50 items/page) to maintain 60 FPS scrolling even with 2,000+ questions in client memory.
- Search filter spanning Japanese plain text, furigana readings, and Indonesian translations.

---

## 3. Independent Examination Modules

### 3.1 SSW Food Manufacturing Module (`特定技能1号・飲食料品製造業`)

```
+----------------------------------------------------------------------------------+
| CBT Header: SSW PM Mock Test | SISA WAKTU: 01:08:42 | [ SELESAIKAN UJIAN ]        |
+----------------------------------------------------------------------------------+
| Meta Strip: Ujian: SSW PM Mock Test  |  Kandidat: Faiz                           |
+----+-----------------------------------------------------------------------------+
|    | Soal No. 12 [Asal: Ujian 1 #12]                           | ⚙ ▦ ⛶ + F       |
|    | <ruby>正<rt>ただ</rt></ruby>しいものを...                                    |
|    |                                                                             |
| R  | [Teks Soal / Ilustrasi Mesin / Keselamatan Kerja]                           |
| A  |                                                                             |
| I  | (A) <ruby>原材料<rt>げんざいりょう</rt></ruby>の<ruby>受入<rt>うけいれ</rt> |
| L  | (B) <ruby>製造工程<rt>せいぞうこうてい</rt></ruby>の<ruby>管理<rt>かんり</rt>|
|    | (C) <ruby>製品<rt>せいひん</rt></ruby>の<ruby>出荷<rt>しゅっか</rt></ruby>   |
| 1  |                                                                             |
| .  +-----------------------------------------------------------------------------+
| 40 | [ ⚑ Tandai ]                              [ ‹ Sebelumnya ]   [ Selanjutnya › ]|
+----+-----------------------------------------------------------------------------+
```

- **Specification**:
  - **Structure**: Single-section continuous test.
  - **Question Count**: 40 questions.
  - **Duration**: 70 minutes (absolute deadline countdown).
  - **Question Format**: Multiple-choice with 3 options (A, B, C) for standard exam keys, or 4 options for supplementary packs.
  - **Media**: Main question diagrams and machine safety illustrations (`.png`).
  - **Scoring**: $3.75\text{ pts} \times 40 = 150\text{ maximum points}$. Passing threshold: typically $60\%\text{--}65\%$ ($90\text{--}98\text{ pts}$).
  - **Interface**: Strictly preserved Zone A Prometric CBT layout.

---

### 3.2 JFT-Basic A2 Module (Japan Foundation Test for Basic Japanese)

```
+----------------------------------------------------------------------------------+
| KANSO CBT: JFT-Basic A2 | SISA WAKTU: 00:54:18 | BAGIAN 3/4: 聴解 [ Selesai Bagian ] |
+----------------------------------------------------------------------------------+
| Bagian: 1.文字・語彙 (12) | 2.会話・表現 (12) | 3.聴解 (12) ★ | 4.読解 (12)      |
+----------------------------------------------------------------------------------+
| Soal 3-05: 聴解・音声再生 (Sisa Putar: 1x)                      | ⚙ ⛶ +          |
|                                                                                  |
| [ ▶ Play Audio (00:24 / 00:48) ================== ] [ Audio Limit: 2 Max ]       |
|                                                                                  |
| 男の人と女の人が話しています。男の人は何を持っていきますか。                      |
|                                                                                  |
| (A) かさ                                                                         |
| (B) ぼうし                                                                       |
| (C) さいふ                                                                       |
| (D) カメラ                                                                       |
+----------------------------------------------------------------------------------+
| [ ⚑ Tandai ]                              [ ‹ Sebelumnya ]   [ Selanjutnya › ]   |
+----------------------------------------------------------------------------------+
```

- **Specification**:
  - **Structure**: 4 sequential, distinct sections (approximately 12 questions per section, ~50 questions total according to Japan Foundation documentation):
    1. **文字と語彙** (*Script & Vocabulary*): Kanji reading, vocabulary usage, context (~12 questions).
    2. **会話と表現** (*Conversation & Expression*): Daily conversational expressions, grammar particles (~12 questions).
    3. **聴解** (*Listening Comprehension*): Situation audio playback, dialogue comprehension (~12 questions).
    4. **読解** (*Reading Comprehension*): Short/medium notices, email, flyer passages (~12 questions).
  - **Question Count**: Approximately 50 questions (~12 questions per section, ~50 questions total).
  - **Duration & Timing**: **60-minute total exam**. There is **no individual section time limit**; candidates freely manage and allocate their 60 minutes across all four sections.
  - **Progression & Navigation Rules**:
    - **Intra-Section Review**: Candidates may freely review, skip, and modify answers **within the current active section**.
    - **Irreversible Section Transition**: Candidates **cannot return to a previous section** once they submit or advance past it. A confirmation dialog warns the candidate before advancing.
    - **Listening Navigation Restrictions**: In the 聴解 section, audio playback is locked to a **maximum of two plays (max 2 plays)**. Candidates cannot freely navigate back and forth to re-listen after advancing past a listening item.
  - **Question Format**: 4-choice multiple-choice (A, B, C, D).
  - **Audio Controls**:
    - Embedded high-fidelity HTML5 Audio player with visual play-count counter (e.g. "Putar: 1/2").
    - Automatic audio stopping on navigation to prevent audio overlap.
  - **Passage Layout**:
    - Responsive split-surface reading layout: Passage card on top (or left pane) and active question on bottom (or right pane) for reading comprehension.

### 3.3 JFT-Basic Scoring Architecture & Equating Mandate

> [!IMPORTANT]
> **CRITICAL ARCHITECTURAL MANDATE: Official Scores Use Statistical Equating**  
> Official JFT-Basic scores ($10\text{--}250$) are calculated by the Japan Foundation using a statistical method known as **equating**, which adjusts for difficulty variations across different test forms and test sessions.  
> 
> **STRICT PROHIBITION**: KANSO must **never invent a scoring formula**, linear multiplier (e.g. raw correct $\times$ constant), or simulated curve to generate a purported "official scaled score." Doing so misleads candidates and violates testing integrity.

#### Separation of Raw Practice Scores vs Unofficial Diagnostic Estimates
KANSO enforces a strict architectural separation in session records, APIs, and result UI:

1. **Raw Practice Scores (Empirical Tally)**:
   - Primary user-facing score: Total Raw Correct (e.g. `42 / 50` questions, `84.0%`).
   - Section-by-section raw performance breakdown:
     * 文字と語彙: `10 / 12` correct (`83.3%`)
     * 会話と表現: `11 / 12` correct (`91.7%`)
     * 聴解: `11 / 12` correct (`91.7%`)
     * 読解: `10 / 12` correct (`83.3%`)
   - Time spent per section and total time used out of 60 minutes.

2. **Unofficial Diagnostic Estimation (Perkiraan Diagnostik Mandiri)**:
   - Provided strictly as an informational diagnostic readiness guide, never as an official score.
   - Reflects the official CEFR/JFS three-level assessment framework introduced by the Japan Foundation (effective August 2026):
     * **A2.2 (Passing Standard for SSW / Tokutei Gino 1)**: Official Scale Score $200\text{--}250$ (Candidate demonstrates strong, consistent mastery across daily communicative domains).
     * **A2.1 (Approaching A2 Baseline)**: Official Scale Score $175\text{--}199$ (Candidate is close to passing threshold, with identifiable gaps in specific sections).
     * **A1 (Basic Beginner Level)**: Official Scale Score $145\text{--}174$ (Candidate demonstrates elementary communicative ability).
     * **Below 145**: Official designation is Unrated (shown as `*` by the Japan Foundation).
   - Prominent UI Disclaimer: *"Skor resmi JFT-Basic dihitung secara eksklusif oleh The Japan Foundation menggunakan metode penyetaraan statistik (equating). Hasil pada simulator ini merupakan perkiraan diagnostik mandiri berbasis persentase jawaban benar."*

#### Comprehensive Assessment & Absence of Section Passing Hurdle
- **Official Standard**: According to official Japan Foundation regulations, there is **no minimum passing score for any individual section**. Japanese language proficiency is assessed comprehensively across all four sections based solely on the total scaled score.
- **Strict Implementation Rule**:
  - KANSO must **never implement independent section pass/fail requirements** or disqualify a session because an individual section fell below a threshold.
  - Section-level raw scores and accuracy percentages (`%`) are retained and presented exclusively for diagnostic, analytical, and learning purposes (enabling candidates to identify specific weaknesses for targeted review).

---

## 4. Pluggable Examination Engine Architecture

To ensure SSW PM is **100% visually and behaviorally preserved** while allowing JFT-Basic A2 to implement complex section rules and audio playback, KANSO establishes an **Exam Driver Interface**:

```javascript
/**
 * Abstract Exam Driver Contract
 */
class BaseExamDriver {
  constructor(session, container, options) {
    this.session = session;
    this.container = container;
    this.options = options;
  }

  // Lifecycle methods
  mount() {}
  renderQuestion(questionIndex) {}
  handleAnswer(questionId, answerIndex) {}
  handleNavigation(direction) {}
  tick(remainingSeconds) {}
  calculateRawStats() {}
  destroy() {}
}
```

### 4.1 Concrete Driver Implementations
1. **`SswPmExamDriver`**:
   - Encapsulates existing `renderExam()`, `styles.css` Zone A layout, and the 150-point formula ($3.75\text{ pts} \times 40 = 150$).
   - Preserves all established keyboard shortcuts, font size sliders, and Furigana toggles.
   - Completely isolated from JFT-specific section tabs or audio players.

2. **`JftBasicExamDriver`**:
   - Enforces the **60-minute overall timer** with zero individual section time limits.
   - Manages the **4-section progression**:
     * Allows intra-section review and answer modifications.
     * Enforces irreversible section advances (prohibits returning to previous sections).
     * Enforces listening section navigation restrictions (audio max 2 plays, forward-only audio question sequence).
   - Integrates the `AudioPlaybackController` for listening questions.
   - Manages the `PassageViewController` for reading passages.
   - Computes **Raw Practice Scores** (counts, percentages, section breakdowns) and maps informational **Unofficial Diagnostic Bands** without fabricating an equated score formula.

---

## 5. Storage & Database Architecture (IndexedDB v3)

KANSO maintains complete backward compatibility with the existing `ssw-pm-mock-test-db` by incrementing the version to **3** and activating the dormant stores.

```mermaid
erDiagram
    META ||--o{ CANDIDATE_PROFILE : holds
    QUESTIONS ||--o{ OPTIONS : contains
    QUESTIONS }|--|| PACKAGES : belongs_to
    PASSAGES ||--o{ QUESTIONS : references
    AUDIO_GROUPS ||--o{ QUESTIONS : references
    SESSIONS ||--o{ SESSION_ANSWERS : contains
    STUDY_LIST ||--|| QUESTIONS : bookmarks

    QUESTIONS {
        string id PK "composite: setId::questionId"
        string track "ssw-pm | jft-a2"
        string setId FK
        string section "vocab | expr | listen | read (JFT)"
        string prompt
        string questionText
        string promptTranslation
        int correctIndex
        float points
        string passageId FK "optional"
        string audioId FK "optional"
    }

    PASSAGES {
        string id PK
        string track "jft-a2"
        string title
        string textJapanese
        string textTranslation
        string sourcePdf
    }

    AUDIO_GROUPS {
        string id PK
        string track "jft-a2"
        string audioUrl
        float duration
        int maxPlays "default 2"
    }

    SESSIONS {
        string id PK
        string track "ssw-pm | jft-a2"
        string examMode "exam | practice | section"
        int startedAt
        int deadline
        string status "completed | in_progress | interrupted"
        json rawScoreData
    }
```

### 5.1 Upgrade Migration Path
When opening `ssw-pm-mock-test-db` at version 3:
1. All existing records in `questions`, `sessions`, `meta`, and `studyList` remain 100% untouched.
2. An index `track` is added to `questions` and `sessions` (defaulting existing records to `'ssw-pm'`).
3. The existing `themes`, `passages`, and `audioGroups` stores are formally bound to the JFT module.

---

## 6. Offline PWA & Asset Distribution Architecture

- **Service Worker (`sw.js`)**:
  - Scope: Platform shell and question bundles.
  - Multi-tier caching:
    - `kanso-shell-v1`: Core HTML, CSS, and JS modules.
    - `kanso-data-ssw-v1`: Static JSON bundles for SSW Food Manufacturing.
    - `kanso-data-jft-v1`: Static JSON bundles and audio files for JFT-Basic A2.
    - `kanso-media-cache`: Dynamic Blob storage for diagrams and listening audio files.
  - Atomic cache eviction: Updates to JFT data bundles do not invalidate SSW PM question caches, ensuring minimal bandwidth usage.
