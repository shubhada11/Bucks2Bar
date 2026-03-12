# Bucks2Bar — Project Review

## Overview

**Bucks2Bar** is a static, single-page web application for tracking and visualising monthly income and expenses across a full calendar year. It requires no build step, no back-end, and no package manager — just open `index.html` in any modern browser.

---

## Tech Stack

| Concern | Library / Version |
|---|---|
| UI Framework | Bootstrap 5.3.3 (CDN) |
| Charting | Chart.js 4.4.4 (CDN) |
| PDF Export | jsPDF 2.5.1 (CDN) |
| Language | Vanilla JavaScript (ES5-compatible IIFE) |
| Markup | HTML5 |

---

## File Structure

```
Bucks2Bar/
├── index.html   — markup, Bootstrap layout, tab structure, input table
├── script.js    — chart initialisation, data reading, PDF export logic
└── review.md    — this file
```

---

## Features

### Data Tab
- Bootstrap-styled table with 12 rows (Jan – Dec)
- Each row contains two `£`-prefixed `<input type="number">` fields: **Income** and **Expenses**
- Pre-filled sample data: income steps from £100 (Jan) to £1,200 (Dec); expenses step from £50 (Jan) to £600 (Dec)
- **Clear All** button resets every input field

### Chart Tab
- Grouped bar chart rendered on a `<canvas>` element via Chart.js
- **Income** bars displayed in green; **Expenses** bars in red
- Chart refreshes automatically every time the Chart tab is activated, reflecting the latest input values
- Tooltips show `£`-formatted values on hover
- Y-axis ticks are `£`-formatted
- Responsive — resizes with the browser window

### PDF Export
- **Download PDF** button in the Chart tab header
- Generates an A4 landscape PDF via jsPDF containing:
  - Bold title: *Bucks2Bar — Income vs Expenses 2026*
  - Horizontal rule beneath the title
  - Full-width chart image (aspect-ratio preserved)
  - Footer with generation date
- Saved as `bucks2bar-chart.pdf`
- Triggers a chart refresh before export so the PDF always reflects the latest inputs, even if triggered from the Data tab

---

## Sample Data

| Month | Income (£) | Expenses (£) |
|-------|-----------|-------------|
| Jan | 100 | 50 |
| Feb | 200 | 100 |
| Mar | 300 | 150 |
| Apr | 400 | 200 |
| May | 500 | 250 |
| Jun | 600 | 300 |
| Jul | 700 | 350 |
| Aug | 800 | 400 |
| Sep | 900 | 450 |
| Oct | 1,000 | 500 |
| Nov | 1,100 | 550 |
| Dec | 1,200 | 600 |

---

## Architecture Notes

- All JavaScript is wrapped in an IIFE (`(function(){ 'use strict'; }())`) to avoid polluting the global scope.
- `initChart()` is called once on `DOMContentLoaded` and stores the Chart.js instance in a module-scoped `chart` variable.
- `readData()` is a pure function — it reads the DOM and returns `{ income[], expenses[] }` without side effects.
- `refreshChart()` calls `readData()` and updates the chart datasets, then calls `chart.update()`.
- The Bootstrap `show.bs.tab` event drives chart refresh, keeping the Data and Chart tabs in sync without polling.

---

## Known Limitations / Potential Improvements

| # | Item |
|---|------|
| 1 | Data is not persisted — refreshing the page resets inputs to their default values. `localStorage` could be added to persist user entries. |
| 2 | No input validation — negative numbers are technically accepted (though `min="0"` is set). Client-side validation feedback could be added. |
| 3 | Year is hard-coded as 2026 in both the card header and the PDF title. A year selector could make the app reusable across years. |
| 4 | PDF export captures only the chart, not the data table. A second PDF page with the tabular data could be added. |
| 5 | No currency selector — currently defaults to GBP (£). A dropdown for USD/EUR/GBP could broaden usability. |

---

## How to Run

1. Clone or download the `Bucks2Bar/` folder.
2. Open `index.html` directly in a browser (Chrome, Edge, Firefox, Safari).
3. No server, no `npm install`, no compilation required.

---

*Generated: March 2026*
