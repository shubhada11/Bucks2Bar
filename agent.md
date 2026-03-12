# Bucks2Bar — Agent Log

This file documents all prompts, decisions, and actions taken by **GitHub Copilot** (Claude Sonnet 4.6) to build the Bucks2Bar project from scratch.

---

## Session Overview

| Field | Detail |
|---|---|
| Date | March 12, 2026 |
| Agent | GitHub Copilot (Claude Sonnet 4.6) |
| Workspace | `c:\Users\...\Desktop\Projects\` |
| Output folder | `Bucks2Bar/` |
| Total files created | 4 (`index.html`, `script.js`, `review.md`, `agent.md`) |

---

## Prompt History & Actions

### Prompt 1 — Project Initialisation

**User:**
> This is a static html project called Bucks2Bar. We need a UI library for styling and we need income and expense inputs for months jan-dec. The UI should split into 2 tabs ("Data" and "chart"), the chart tab plots a bar chart of the income and expense from the inputs in the Data tab. We still need a suitable chart library to render this chart.

**Agent actions:**
1. Inspected the existing workspace — found `Copilot_workspace_1/index.html` and `script.js` (boilerplate only); `Bucks2Bar/` folder was empty.
2. Asked three clarifying questions via interactive prompts:
   - UI library preference → **Bootstrap 5** selected
   - Chart library preference → **Chart.js** selected
   - File location → **Bucks2Bar/ folder** selected
3. Presented a detailed implementation plan before proceeding (awaited user confirmation).

---

### Prompt 2 — Proceed

**User:**
> proceed

**Agent actions:**
1. Created `Bucks2Bar/index.html`:
   - Bootstrap 5.3.3 CSS + JS bundle (CDN)
   - Chart.js 4.4.4 (CDN)
   - Dark navbar with "Bucks2Bar" brand
   - Bootstrap nav-tabs: **Data** tab and **Chart** tab
   - Data tab: Bootstrap table with 12 rows (Jan–Dec), each with `£`-prefixed income and expense `<input type="number">` fields and a **Clear All** button
   - Chart tab: `<canvas id="budgetChart">` inside a Bootstrap card

2. Created `Bucks2Bar/script.js`:
   - IIFE with `'use strict'`
   - `MONTHS` and `MONTH_KEYS` constants
   - `initChart()` — Chart.js grouped bar chart; Income (green), Expenses (red)
   - `readData()` — reads all 24 inputs and returns `{ income[], expenses[] }`
   - `refreshChart()` — updates chart datasets and calls `chart.update()`
   - `show.bs.tab` event listener on Chart tab button triggers `refreshChart()`
   - `DOMContentLoaded` handler calls `initChart()`
   - **Clear All** button event listener

---

### Prompt 3 — PDF Download

**User:**
> give a download option to download chart, the download should happen in pdf format

**Agent actions:**
1. Added **jsPDF 2.5.1** CDN script tag to `index.html` (after Chart.js).
2. Added **Download PDF** button to the Chart tab card header.
3. Added `downloadChartAsPDF()` to `script.js`:
   - Creates A4 landscape PDF via `window.jspdf.jsPDF`
   - Adds bold title, horizontal rule, full-width chart image, and date footer
   - Saves as `bucks2bar-chart.pdf`
4. Wired the Download PDF button: calls `refreshChart()` first (to sync latest inputs), then `downloadChartAsPDF()`.

---

### Prompt 4 — Pre-fill Income Data

**User:**
> fill income from 100 to 1200 in income column

**Agent actions:**
1. Added `value` attributes to all 12 income inputs in `index.html` in a single parallel multi-replace operation:
   - Jan: 100, Feb: 200, Mar: 300, Apr: 400, May: 500, Jun: 600
   - Jul: 700, Aug: 800, Sep: 900, Oct: 1000, Nov: 1100, Dec: 1200

---

### Prompt 5 — Pre-fill Expense Data

**User:**
> increase 50 in expense column for each column step up 50 more

**Agent actions:**
1. Added `value` attributes to all 12 expense inputs in `index.html` in a single parallel multi-replace operation:
   - Jan: 50, Feb: 100, Mar: 150, Apr: 200, May: 250, Jun: 300
   - Jul: 350, Aug: 400, Sep: 450, Oct: 500, Nov: 550, Dec: 600

---

### Prompt 6 — Review Document

**User:**
> write review.md file

**Agent actions:**
1. Created `Bucks2Bar/review.md` containing:
   - Project overview and tech stack table
   - File structure tree
   - Feature breakdown (Data tab, Chart tab, PDF export)
   - Full sample data table (12 months × income + expenses)
   - Architecture notes (IIFE, chart lifecycle, event-driven refresh)
   - 5 known limitations / improvement suggestions
   - How-to-run instructions

---

### Prompt 7 — Agent Log

**User:**
> generate agent.md file

**Agent actions:**
1. Created this file (`Bucks2Bar/agent.md`) documenting the full session.

---

## Design Decisions

| Decision | Rationale |
|---|---|
| Bootstrap 5 over Tailwind | Better out-of-the-box components (tabs, table, form-control) for a CDN-only static page with no build pipeline |
| Chart.js over ApexCharts | Smaller CDN footprint, simpler grouped bar API, well-suited to static HTML |
| jsPDF for PDF export | Lightweight, CDN-deliverable, no server required; supports canvas image embedding directly |
| IIFE module pattern | Avoids polluting the global scope without requiring ES modules or a bundler |
| `show.bs.tab` event | Keeps chart in sync with data inputs without polling or manual button clicks |
| `refreshChart()` before PDF export | Ensures PDF always reflects the latest inputs regardless of which tab is active |
| Files in `Bucks2Bar/` | Kept separate from the pre-existing `Copilot_workspace_1/` files to avoid overwriting unrelated work |

---

## Final File Inventory

| File | Description |
|---|---|
| `index.html` | Main application — layout, tabs, input table, chart canvas |
| `script.js` | Application logic — Chart.js init, data reading, PDF export |
| `review.md` | Human-readable project review and documentation |
| `agent.md` | This file — AI agent session log |

---

*Agent: GitHub Copilot (Claude Sonnet 4.6) — March 12, 2026*
