# Research: KANSO Core Platform & Non-CBT Redesign

**Feature**: `011-kanso-core-platform`  
**Phase**: 0 — Research & Unknown Resolution  
**Date**: 2026-11-28

---

## R-01 — Application Routing Pattern

**Decision**: Extend the existing state-machine routing in `app.js` via the established `navigate(view)` pattern and `showPage()` / `hidePage()` helpers.

**Rationale**: `app.js` already manages view state through a central `state` object and CSS class toggles on page containers (`#page-home`, `#page-setup`, `#page-bank`, etc.). Adding new KANSO views means adding new page containers and extending the `navigate()` dispatcher — no framework router or new abstraction is needed.

**Alternatives considered**: SPA router library (rejected: adds external dependency, violates Constitution §VI); hash-based URL router (rejected: existing code uses a custom show/hide pattern already established and stable).

---

## R-02 — CSS Isolation Boundary Enforcement

**Decision**: Zone A isolation is enforced by two complementary mechanisms already present in the codebase: (1) `body.exam-mode::before, body.exam-mode::after { content: none !important; display: none !important; }` removes atmospheric shell pseudo-elements, and (2) all new Zone B CSS rules are either scoped to `body:not(.exam-mode)` or to named page container classes (`.home-dashboard`, `.zen-setup-page`, `.zen-bank-page`, etc.).

**Rationale**: Both mechanisms are present and verified in the existing CSS files (`ZEN-APP-SHELL.css`, `styles.css`). No new CSS scoping strategy is required; the existing two-layer guard is sufficient and confirmed by the CBT-PROTECTION-BOUNDARIES audit.

**Alternatives considered**: Shadow DOM / CSS modules (rejected: overkill for a vanilla single-file SPA; zero build toolchain); CSS `@layer` cascade layers (rejected: unnecessary complexity for the established flat architecture; would require refactoring all existing selectors).

---

## R-03 — Candidate Profile Storage Location

**Decision**: Store candidate profile in the existing `meta` IndexedDB store under key `candidateProfile` as a JSON object: `{ name, targetTrack, targetDate, language }`. Fall back gracefully to default values when key is absent.

**Rationale**: The `meta` store already exists in `db.js` and is used for `autoSeedDone`, `appVersion`, and similar application metadata. Adding `candidateProfile` follows the established pattern without schema changes (no DB version bump needed).

**Alternatives considered**: Separate IndexedDB store (rejected: requires DB v3 upgrade; deferred to JFT engine spec); localStorage (rejected: existing larger blobs already in IndexedDB; consistency principle).

---

## R-04 — Multi-Track Architecture Without DB Version Upgrade

**Decision**: The `track` field on question records and sessions is **not added in this feature**. KANSO Core establishes the shell, routing, and track-aware UI without requiring a DB version upgrade. The `track` index on `questions` and `sessions` stores is deferred to the JFT-Basic A2 engine specification which will perform the v2 → v3 upgrade.

**Rationale**: Adding a DB version upgrade carries risk of data corruption if migration code is flawed. Since this feature does not import any JFT question content and does not launch any JFT exam sessions, there is no functional need to add the `track` index now. The JFT-Basic slot on the dashboard is a UI-only structural slot, not a live exam module.

**Alternatives considered**: Upgrade to v3 now (rejected: unnecessary risk for this feature's scope; JFT engine spec will own the upgrade); Separate database for JFT (rejected: fragments user data; violates Constitution §II store preservation mandate).

---

## R-05 — KANSO Branding Identity in CSS Token

**Decision**: KANSO rebrand applies to `ZEN-APP-SHELL.css` (topbar title, sidebar brand, favicon via `manifest.webmanifest`) and `index.html` meta. The existing CSS custom properties (`--zen-bg`, `--zen-ink`, `--zen-accent`, `--zen-muted`, `--zen-line`, `--zen-surface`) are **preserved as-is** — they already express the Zen White Digital Library identity. No new token naming scheme is introduced.

**Rationale**: Design tokens are already aligned with the KANSO Zen minimalist identity. The rebrand is a content/label change, not a color system overhaul.

**Alternatives considered**: New `--kanso-*` token namespace (rejected: gratuitous rename of working tokens; Constitution §III prohibits unsolicited wide-scale refactoring).

---

## R-06 — JFT-Basic A2 Slot Representation on Dashboard

**Decision**: The JFT-Basic A2 track appears as an informational module card on the KANSO dashboard with accurate status text (e.g., "Modul dalam pengembangan — segera hadir") and **no exam launch button**. The card shows the official JFT-Basic branding (JFT-Basic A2, Japan Foundation) and links to the official Japan Foundation page as an external resource. Zero fake interactions.

**Rationale**: FR-006 and FR-010 explicitly prohibit fake exam buttons and require accurate module availability status. The CBT-PROTECTION-BOUNDARIES §3.3 Zone C invariants apply only when the actual JFT engine is implemented.

**Alternatives considered**: Completely hidden (rejected: candidates need to know the platform supports JFT-Basic); Grey-disabled exam button (rejected: misleads candidates about functionality; violates FR-010 zero-fake-functionality rule).

---

## R-07 — Service Worker & Cache Version Synchronization

**Decision**: When KANSO Core modifies `index.html` and CSS assets, the cache governance must be updated: `CACHE_NAME` in `sw.js`, asset query versions (`?v=` hashes) in `index.html`, and the SW registration call in `app.js` must all be synchronized to the same version string. The existing mismatch (sw.js `shell-v42` vs `index.html` `ssw28`/`ssw41` vs app.js `ssw39`) is a pre-existing defect; this feature provides the opportunity to reconcile all three to a single KANSO shell version.

**Rationale**: Constitution §VI mandates strict synchronization. The governance check in `verify-cache-governance.js` will fail until all three are aligned. KANSO Core is the right moment to perform this cleanup as part of the shell update.

**Alternatives considered**: Leave the mismatch in place (rejected: Constitution §VI strict prohibition; would leave Gate 4 permanently failing for future features).

---

## R-08 — Navigation Structure & Sidebar Items

**Decision**: The KANSO sidebar navigation includes the following top-level items in order:

1. **Beranda** (Home / Dashboard) — house icon
2. **Mulai Ujian** (Exam Setup) — exam/pencil icon
3. **Bank Soal** (Question Bank) — grid/library icon
4. **Study List** — bookmark icon
5. **Riwayat & Statistik** (History & Statistics) — chart icon
6. **Profil & Pengaturan** (Profile & Settings) — user icon
7. **Backup & Data** — archive icon

The track selector (SSW Food Manufacturing / JFT-Basic A2) lives on the Dashboard and Exam Setup pages as an in-page tab/selector, not as a separate top-level nav item.

**Rationale**: Matches existing navigation items plus the new Profile page. Keeps the sidebar clean and uncluttered (Zen ENERGY 1). The track distinction is contextually meaningful only on pages where it affects behavior (dashboard overview, exam launch).

**Alternatives considered**: Track-specific nav sections (rejected: adds nav clutter; both tracks share the same Question Bank, Study List, and History views — filtering is in-page).

---

## R-09 — Responsive Shell Behavior

**Decision**: Desktop (> 900px): permanent 188px sidebar. Tablet/Mobile (≤ 900px): sidebar collapses off-canvas; hamburger button in topbar opens/closes it as an overlay drawer. This follows the existing pattern already implemented in `ZEN-APP-SHELL.css`.

**Rationale**: Pattern already exists and works; this feature extends it, does not replace it.

---

## R-10 — KANSO Favicon & App Name

**Decision**: `manifest.webmanifest` updated to `"name": "KANSO", "short_name": "KANSO"`. Favicon `icon.svg` updated to KANSO monogram (K on `#171717` background with `#4a6720` accent element). The existing SVG approach is preserved; only content changes.

**Rationale**: Branding identity requirement (FR-001). Minimal change to metadata files only.
