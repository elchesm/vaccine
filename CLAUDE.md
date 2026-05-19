# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A personal family vaccine tracker PWA for Ryan and 선향 (Seon Hyang), built as a **single HTML file** with no build tooling, no dependencies, and no framework. The entire application lives in `index.html`.

## Development

No build, lint, or test commands exist. To develop:
- Open `index.html` directly in a browser, or serve it with any static file server (e.g., `python -m http.server`)
- All changes are in `index.html` — there are no other source files

To deploy: push `index.html` to the `main` branch; the repo is hosted at https://github.com/elchesm/vaccine.

## Architecture

**Single-file SPA**: HTML structure, all CSS (within `<style>`), and all JavaScript (within `<script>`) are in one file.

**Storage**: `localStorage` — `saveData()` writes and `loadData()` reads a JSON blob keyed `vaccineApp`. Data persists client-side only.

**Data model**:
```javascript
appData = {
  ryan: { name, email, avatar, color, vaccines: [...] },
  sh:   { name, email, avatar, color, vaccines: [...] }
}
// Each vaccine: { id, name, icon, doses: [{ label, date, status, note, calDone }] }
// status values: 'done' | 'next' | 'future'
```

**Calendar integration**: The "캘린더에 추가" buttons call `callCalendar()`, which POSTs to the Anthropic API (`/v1/messages`) using `claude-sonnet-4-20250514` with the Google Calendar MCP server. The API key is embedded inline in the JS — treat it as a secret. After a successful calendar add, `calDone: true` is set on the dose to prevent duplicate registration.

**Key functions**:
- `renderCards(person)` — rebuilds the entire card list for the active tab
- `saveData()` / `loadData()` — localStorage read/write with deep clone
- `addVaccineEntry()` / `deleteVaccine()` — mutate `appData` then re-render
- `addOneToCalendar(person, vaccId, doseIdx)` / `addAllToCalendar(person)` — calendar integration
- `switchTab(tab)` — toggles between `ryan` and `sh` views
- `showToast(msg, type)` — non-blocking notifications (loading / success / error)

## Key Constraints

- **Mobile-first / iOS PWA**: Safe-area insets, 44–52px tap targets, standalone mode detection. Don't break touch UX.
- **Korean UI**: All visible text is in Korean. Keep labels, toasts, and status text consistent with existing Korean copy.
- **No external dependencies**: Don't add npm, CDN scripts (beyond the existing Google Fonts/JetBrains Mono), or build steps.
- **Mounjaro note**: Ryan's data includes a live-vaccine precaution warning tied to tirzepatide — preserve this note in any data-structure changes.
