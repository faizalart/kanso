# View & Navigation Contract

**Feature**: `011-kanso-core-platform`  
**Phase**: 1 — Contracts  
**Date**: 2026-11-28

---

## 1. Overview

The KANSO Single-Page Application (SPA) shell coordinates all view rendering through a deterministic, event-driven state dispatcher in `app.js`. This contract defines view identifiers, mount/unmount lifecycles, and DOM container conventions.

---

## 2. Route & View Identifiers

| View ID | Container Selector | Page Title (ID / JA / EN) | Description |
|---|---|---|---|
| `home` | `#page-home` | Beranda / ホーム / Home | Unified Dashboard, multi-track overview, resume banner, recent history. |
| `setup` | `#page-setup` | Mulai Ujian / 模擬試験 / Exam Setup | Track selection, package picker, mode selection (Mock / Practice). |
| `bank` | `#page-bank` | Bank Soal / 問題バンク / Question Bank | Question search, package filtering, 50-item lazy pagination, question editor. |
| `studylist` | `#page-studylist` | Study List / 学習リスト / Study List | Bookmarked questions, Kotoba vocabulary view, practice launcher. |
| `history` | `#page-history` | Riwayat Hasil / 試験履歴 / Exam History | Past exam attempts, score cards, review launcher, statistics. |
| `result` | `#page-result` | Hasil Ujian / 試験結果 / Result Review | Detailed attempt review, question cards, filter by result, retry errors. |
| `profile` | `#page-profile` | Profil & Pengaturan / プロフィール / Profile | Candidate name, target track, target exam date, language selector. |
| `backup` | `#page-backup` | Backup & Data / データ管理 / Backup & Data | JSON/ZIP archive export and restore, storage cleanup. |
| `exam` | `#exam-container` | CBT Ujian / CBT試験 / CBT Exam | **Zone A Protected**. Active Prometric simulator interface. |

---

## 3. View Lifecycle Contract

Every non-CBT view in KANSO adheres to the following interface:

```javascript
/**
 * View Lifecycle Controller Contract
 */
interface KansoViewController {
  /**
   * Initializes DOM container and binds event listeners once during boot.
   */
  init(container: HTMLElement): void;

  /**
   * Called whenever the view becomes active.
   * Loads fresh state from IndexedDB and updates DOM.
   */
  mount(params?: Record<string, any>): Promise<void>;

  /**
   * Called before navigating away from the view.
   * Cleans up observers, timers, and pending requests.
   */
  unmount(): void;
}
```

### Transition Invariants
1. **Single Active View**: Only one primary page container may have the `.active-page` class at any given time. All others have `display: none !important;` (governed by `.page-container:not(.active-page)`).
2. **Zone A Mutex**:
   - When entering `view: 'exam'`, `document.body.classList.add('exam-mode', 'ssw-exam')`.
   - The shell navigation (`.app-sidebar`, `.app-topbar`, `.mobile-drawer`) is hidden via CSS `display: none !important;`.
   - When leaving `view: 'exam'` (e.g., returning to `result` or `home`), `document.body.classList.remove('exam-mode', 'ssw-exam')` is guaranteed.

---

## 4. Global Shell Event Dispatcher

Views interact with the application shell and persistence layer via custom DOM events:

```javascript
// 1. Navigate to view
window.dispatchEvent(new CustomEvent('kanso:navigate', {
  detail: { view: 'setup', track: 'ssw-pm' }
}));

// 2. Profile updated
window.dispatchEvent(new CustomEvent('kanso:profile-updated', {
  detail: { profile }
}));

// 3. Language changed
window.dispatchEvent(new CustomEvent('kanso:lang-changed', {
  detail: { lang: 'id' } // 'id' | 'ja' | 'en'
}));

// 4. Active session resumed
window.dispatchEvent(new CustomEvent('kanso:resume-session', {
  detail: { sessionId: '...' }
}));
```
