# CSS Isolation & Zone Boundary Contract

**Feature**: `011-kanso-core-platform`  
**Phase**: 1 — Contracts  
**Date**: 2026-11-28

---

## 1. Architectural Zones

```
+-----------------------------------------------------------------------------------+
| GLOBAL CANVAS (body)                                                              |
|                                                                                   |
|  [ ZONE B: KANSO Shell & Pages ]           [ ZONE A: Protected CBT Exam Screen ] |
|  - body:not(.exam-mode)                     - body.exam-mode.ssw-exam             |
|  - .app-shell, .app-sidebar, .app-topbar    - .exam-shell, .exam-header           |
|  - .home-dashboard, .zen-page               - .exam-workspace, .question-card     |
|  - Stylings: ZEN-APP-SHELL.css,             - .answer-choice, .question-map-grid  |
|              HOME-DASHBOARD.css,            - Stylings: styles.css,               |
|              ZEN-PAGES.css                              QUESTION-EDITOR-*.css     |
|  - Background: Zen warrior canvas & mist    - Background: Plain solid CBT grey    |
+-----------------------------------------------------------------------------------+
```

---

## 2. Hard Boundaries & Kill Switches

### 2.1 Atmospheric Background Isolation
The Zen warrior background image (`assets/zen-warrior-bg.png`) and mist gradient overlays are strictly confined to `body:not(.exam-mode)`.

```css
/* Zone B Atmosphere (Active ONLY outside exam-mode) */
body:not(.exam-mode)::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -2;
  background-image: url('assets/zen-warrior-bg.png');
  background-size: cover;
  background-repeat: no-repeat;
  pointer-events: none;
}

body:not(.exam-mode)::after {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  background: radial-gradient(circle at 50% 50%, rgba(250, 249, 245, 0.45) 0%, rgba(250, 249, 245, 0.88) 100%);
  pointer-events: none;
}

/* Zone A Kill Switch (MANDATORY INVARIANT) */
body.exam-mode::before,
body.exam-mode::after {
  content: none !important;
  display: none !important;
  background: none !important;
}
```

### 2.2 Shell DOM Suppression in Exam Mode
When `body.exam-mode` is active, all Zone B shell containers are suppressed at the root level:

```css
body.exam-mode .app-shell,
body.exam-mode .app-sidebar,
body.exam-mode .app-topbar,
body.exam-mode .mobile-drawer,
body.exam-mode .page-container {
  display: none !important;
}

body.exam-mode #exam-container {
  display: block !important;
}
```

### 2.3 Style Leakage Prohibitions
1. **No Global Element Selectors in Zone B**: `ZEN-APP-SHELL.css`, `HOME-DASHBOARD.css`, and `ZEN-PAGES.css` MUST NEVER define naked element selectors (e.g., bare `button`, `input`, `table`, `select`, `h1`, `p`) that lack scoping classes or `body:not(.exam-mode)` prefixes.
2. **Read-Only Zone A Files**: `styles.css`, `QUESTION-EDITOR-UPDATES.css`, `RICH-HTML-STYLES.css`, and `CSV-IMPORT-STYLES.css` MUST NOT be modified or have their selectors renamed.

---

## 3. Responsive Focal Point Invariant

For `body:not(.exam-mode)`, the Zen warrior background position must strictly maintain responsive focal points to keep the meditating warrior on the cliff visible:

- **Desktop (`> 900px`)**: `background-position: 32% 66%`
- **Tablet (`<= 900px`)**: `background-position: 29% 68%`
- **Mobile (`<= 640px`)**: `background-position: 27% 72%`
