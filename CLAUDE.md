# CLAUDE.md — MotoGP Pronostics 2026

This file provides guidance for AI assistants working in this repository.

---

## Project Overview

**Pronostics MotoGP 2026** is a single-file, client-side web application for managing collaborative MotoGP race predictions. It is hosted on GitHub Pages and requires no build step, no backend, and no package manager.

- **Language**: French (UI text, comments, variable names)
- **Persistence**: Browser `localStorage` only — no server, no database
- **Deployment**: Push to `master` → GitHub Pages serves `index.html` directly

---

## Repository Structure

```
pronoscitmotogp.github.io/
└── index.html   ← The entire application (HTML + CSS + JS, ~1700 lines)
```

There are no subdirectories, no build artifacts, no config files, and no external assets beyond a CDN-loaded library.

---

## Architecture: Single-File Application

The `index.html` file is divided into three logical sections:

| Lines | Section | Contents |
|-------|---------|----------|
| 1–7 | Document head | Title, viewport, XLSX CDN script tag |
| 8–552 | `<style>` | All CSS — layout, components, responsive breakpoints |
| 554–740 | `<body>` HTML | Page structure: login form, main page, prediction modal |
| 742–1704 | `<script>` | All JavaScript — data, logic, event handlers |

### CSS Organization (lines 8–552)
- General reset and color variables (red `#d40000`, black, white)
- Login page (centered card, gradient background)
- Main layout (header, tabs, GP grid)
- GP cards (`.gp-card`, `.gp-info`, `.gp-status`)
- Prediction modal
- Admin panel
- Configuration/closure panel
- Responsive media queries (`max-width: 768px`)

### HTML Structure (lines 554–740)
- `#login-page` — registration/login form
- `#main-page` — application shell:
  - Header: "Pronostics MotoGP 2026" + user info
  - Tab navigation: Calendar (`#calendar-tab`) / Configuration (`#config-tab`)
  - `#gp-grid` — dynamically populated GP cards
  - Admin panel: data export buttons
  - `#config-tab` — admin closure-time settings
- `#prediction-modal` — overlay with sections: Q1, Q2, Sprint, Race, Bonus

### JavaScript Data (lines 742–850 approx.)
- `grandPrix` array — 22 races for 2026 (Thailand → Valencia)
- `riders` array — 22 MotoGP rider names
- `bonusQuestions` array — question text + answer options per GP
- `categoriesConfig` array — 5 prediction categories with default pre-event closure offsets

### JavaScript Functions (lines 850–1704)
| Function | Purpose |
|----------|---------|
| `showMainPage()` / `logout()` | Auth flow using localStorage |
| `loadGrandPrix()` | Render GP cards into `#gp-grid` |
| `simulateGPStatus(gp)` | Compute open/upcoming/closed state |
| `openPredictionModal(gpId)` | Populate and show prediction form |
| `saveUserPredictions()` | Persist predictions to localStorage |
| `loadUserPredictions(gpId)` | Restore saved selections |
| `validatePredictions()` | Duplicate-rider check with visual feedback |
| `checkCategoryClosures(gpId)` | Determine which categories are locked |
| `loadGPClosureConfigs(gpId)` | Load admin-set closure times |
| `exportAllPredictionsToExcel()` | Full data dump via XLSX.js |
| `exportGPDataToExcel(gpId)` | Single-GP export |
| `exportUsersToExcel()` | User list export |
| `loadBonusOptions(gpId)` | Render bonus question options dynamically |

---

## Key Conventions

### Naming
- **JavaScript**: `camelCase` for all variables and functions
- **CSS classes/IDs**: `kebab-case` (e.g., `.gp-card`, `#gp-grid`)
- **Form element IDs**: category-prefixed with position (e.g., `q1-1`, `sprint-3`, `race-2`)
- **localStorage keys**: `userLoggedIn`, `userEmail`, `userPseudo`, `allUsers`, `allPredictions`, `closureConfigs`, `predictions_{email}_{gpId}`

### Language
All UI text, comments, and most identifiers are in **French**. Keep this consistent when adding features or content.

### Styling
- Follow the existing CSS order: global → login → layout → cards → modal → admin → responsive
- Use the established color palette: red `#d40000`, black `#000`, white `#fff`
- Status indicators use emoji: 🟢 (open), 🟡 (upcoming), 🔴 (closed)
- Do not add external CSS frameworks or additional CDN links

### JavaScript Patterns
- All state lives in `localStorage` — no global mutable state outside of the DOM
- Admin detection: first registered user gets `isAdmin = true`, stored in `allUsers`
- Validation gives inline visual feedback (red borders, error messages) before saving
- Event listeners are attached programmatically via `addEventListener`, not inline `onclick`

---

## External Dependencies

| Library | Source | Usage |
|---------|--------|-------|
| SheetJS (XLSX) v0.18.5 | cdnjs.cloudflare.com | Excel export (`XLSX.utils`, `XLSX.writeFile`) |

No npm, no bundler, no other dependencies.

---

## Development Workflow

### Making Changes
1. Edit `index.html` directly — it is the only source file
2. Open it in a browser (`file://` or a local HTTP server) to test
3. All features must work without any build step

### Testing
There is no automated test suite. Test manually in a browser:
- Open browser DevTools → Application → Local Storage to inspect state
- Use the admin export buttons to verify data integrity
- The admin panel includes a "Test closures" function for debugging closure logic

### Linting / Formatting
No linter or formatter is configured. Follow the existing indentation (2-space soft tabs in CSS, 4-space in JS) and style already present in the file.

### Deployment
```bash
git add index.html
git commit -m "Description of change"
git push origin master
```
GitHub Pages automatically serves the updated file within seconds.

---

## Data Model (localStorage)

| Key | Type | Description |
|-----|------|-------------|
| `userLoggedIn` | `"true"` | Session flag |
| `userEmail` | string | Logged-in user's email |
| `userPseudo` | string | Display name |
| `allUsers` | JSON array | All registered users `{pseudo, email, password, isAdmin}` |
| `allPredictions` | JSON object | All users' predictions keyed by email |
| `predictions_{email}_{gpId}` | JSON object | Individual prediction `{q1, q2, sprint, race, bonus}` |
| `closureConfigs` | JSON object | Admin-set closure datetimes per GP and category |

---

## Security Notes

This is a **toy/hobby application** with no security guarantees:
- Passwords are stored in plaintext in `localStorage`
- There is no server-side validation
- All data is accessible to anyone with browser DevTools
- Admin status is self-granted by registration order

Do not add features that store sensitive real-world data. Do not attempt to add a "real" authentication system without also adding a backend.

---

## Modification Guidelines for AI Assistants

1. **Read the full file before editing** — CSS, HTML, and JS are interdependent in a single file
2. **Keep it a single file** — do not split into separate `.css`/`.js` files unless explicitly asked
3. **Preserve the French language** — all user-facing text and new comments should be in French
4. **Do not introduce new dependencies** — no npm packages, no additional CDN links without explicit approval
5. **Test for regressions** — changes to the prediction modal affect Q1, Q2, Sprint, Race, and Bonus simultaneously
6. **Respect localStorage key names** — existing saved data will break if key names change
7. **Mobile-first awareness** — the app is used on phones; maintain responsive layout at `768px` breakpoint
