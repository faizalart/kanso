# Quickstart & Validation Guide: KANSO Core Platform

**Feature**: `011-kanso-core-platform`  
**Phase**: 1 — Validation & Quickstart  
**Date**: 2026-11-28

---

## 1. Prerequisites & Environment

- **OS**: Windows (PowerShell)
- **Node.js**: v18+ available in PATH
- **Browser**: Google Chrome / Chromium installed (for CDP headless checks)
- **Server**: Node HTTP server or Python simple HTTP server (`npx serve .` or `python -m http.server 8000`)
- **Zero-Dependency Check**: No `node_modules` required for runtime application execution.

---

## 2. Validation Scenarios (Step-by-Step)

### Scenario 1: Shell Navigation & Design System Integrity
**Goal**: Verify that all non-CBT views render with KANSO Zen White minimalist tokens, zero horizontal overflow, and consistent responsive behavior.

1. Start local web server:
   ```powershell
   # In workspace root
   node -e "const http = require('http'), fs = require('fs'), path = require('path'); ... http.createServer(...).listen(8080);"
   ```
2. Navigate to `http://localhost:8080`:
   - Verify page title and favicon show KANSO branding.
   - Verify atmospheric background (`assets/zen-warrior-bg.png`) is visible with subtle mist.
   - Verify desktop sidebar (188px) and topbar (52px) render cleanly.
3. Test primary routes:
   - Click **Beranda**: Verify Unified Dashboard displays candidate profile summary, active session resume banner (if any), and track overview cards.
   - Click **Mulai Ujian**: Verify SSW PM is selectable and launchable; verify JFT-Basic A2 shows upcoming status with zero broken buttons.
   - Click **Bank Soal**: Verify table loads 50 questions with lazy pagination, search bar, and clean Zen styling.
   - Click **Study List**: Verify bookmarked items load with Kotoba review and practice options.
   - Click **Riwayat & Statistik**: Verify historical attempt ledger and statistics.
   - Click **Profil & Pengaturan**: Edit candidate name and target track; reload page; verify persistence.
   - Click **Backup & Data**: Verify export and backup buttons render cleanly.
4. Responsive Check (Mobile 390px):
   - Set viewport to 390×844px.
   - Verify sidebar collapses into a drawer accessed via the topbar hamburger icon.
   - Verify zero horizontal scroll (`document.documentElement.scrollWidth <= window.innerWidth`).

---

### Scenario 2: SSW Food Manufacturing CBT Zero-Regression Parity
**Goal**: Verify that active CBT examination mode remains 100% identical visually and functionally to the pre-KANSO baseline.

1. From **Mulai Ujian**, launch an SSW Food Manufacturing Mock Test (Ujian 1).
2. Verify Zone A Isolation:
   - `body.classList.contains('exam-mode')` is true.
   - KANSO sidebar, topbar, and atmospheric background are completely removed (`display: none !important`).
   - Center deadline countdown timer (01:10:00) counts down accurately.
   - 40-question map grid displays all question numbers.
3. Test Core CBT Controls:
   - Click question choices (A, B, C): verify selection highlight and answer state recording.
   - Toggle Furigana switch: verify `<rt>` tags hide and show instantly.
   - Adjust Font Size slider: verify prompt and option font sizes scale smoothly.
   - Click Flag `⚑`: verify question map item displays flag icon.
   - Click Next `>` / Previous `<`: verify question transitions without scroll jumps.
   - Press keyboard shortcuts (Arrow keys, 1/2/3, F): verify expected interactions.
4. Finish Exam & Result Transition:
   - Click **Selesaikan Ujian** and confirm in the submission modal.
   - Verify score computes accurately using the 150-point weighted model.
   - Verify transition back into the redesigned KANSO Result & Review view.

---

### Scenario 3: Data & Offline Continuity Verification
**Goal**: Verify that existing IndexedDB data is preserved and the app operates fully offline.

1. Data Persistence:
   - Inspect IndexedDB `ssw-pm-mock-test-db` in DevTools Application tab.
   - Confirm version is 2 and all records in `questions`, `sessions`, `meta`, and `studyList` are intact.
2. Offline Operation:
   - In Chrome DevTools, check **Offline** in Network throttling.
   - Reload page (`F5`): verify app shell loads from Service Worker cache.
   - Navigate between Beranda, Bank Soal, and Study List: verify all data renders from IndexedDB.
   - Launch and complete a practice session: verify session saves to IndexedDB offline.

---

## 3. Tier 3 Quality Gate Automated Verification

Run existing and specialized verification scripts to confirm zero-regression compliance:

```powershell
# 1. Zero-dependency check (Gate 1)
node -e "const pkg = fs.existsSync('package.json') ? JSON.parse(fs.readFileSync('package.json')) : {}; if (pkg.dependencies && Object.keys(pkg.dependencies).length > 0) process.exit(1); console.log('Gate 1 PASS: Zero external runtime dependencies');"

# 2. Multi-viewport browser parity & screenshot capture (Gate 3)
node test-feature-010-keyboard-shortcuts.mjs
node test-soal-ujian-14-16-integration.mjs

# 3. Service Worker cache governance check (Gate 4)
node verify-cache-governance.js
```

---

## 4. Acceptance Sign-off Matrix

| Criterion | Target | Verification Method | Status |
|---|---|---|---|
| **SC-001 (Visual Consistency)** | 100% non-CBT views in Zen White style | Visual & DOM inspection at 1440px / 390px | Pending Impl |
| **SC-002 (CBT Parity)** | Zero changes to Zone A Prometric UI | Scenario 2 manual & automated script | Pending Impl |
| **SC-003 (Responsive Layout)** | Zero horizontal overflow at 390px | CDP scrollWidth evaluation | Pending Impl |
| **SC-004 (Data & Offline)** | 100% existing data preserved, SW offline | IndexedDB inspection + offline reload | Pending Impl |
| **SC-005 (Decoupling)** | SSW PM untouched by track architecture | Code audit & test execution | Pending Impl |
| **SC-006 (Zero Dependencies)** | No runtime npm/CDN dependencies | Gate 1 check | Pending Impl |
