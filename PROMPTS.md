# PROMPTS.md — Prompt Engineering & Iteration Log

This document records the structured prompts, design decisions, and iterative improvements used in Google Antigravity to build **AquaGrid Jabalpur** for the **PromptWars × ZeroTheory** hackathon (Problem Statement 05: *Project AquaGrid*).

---

## Prompt 1 — Problem Framing & Architecture Design
**Goal:** Establish a realistic civic context for Jabalpur without external paid APIs or sensitive data collection.

> *"Create a complete, responsive, interactive civic web application called 'AquaGrid Jabalpur' for Project AquaGrid (Water Security & Resource Management). Build around Jabalpur water supply challenges—disruptions linked to the Ramnagara treatment plant, overhead tank refilling delays in Devtal, uneven ward supply, and household wastage. Support Citizen View vs. Administrator / Control Room View, English / हिंदी toggle, and synthetic data disclaimers."*

**Key Architectural Decisions:**
- Chose a zero-dependency modular vanilla HTML/CSS/JS architecture (`data.js`, `i18n.js`, `storage.js`, feature modules, and `app.js`) so the prototype runs immediately both via `http://localhost` and direct `file://` opening without Node build friction.
- Isolated all sample Jabalpur ward datasets, initial leaks, and simulated advisories in `js/data.js` with explicit synthetic-data documentation.

---

## Prompt 2 — Ward Availability Dashboard & Detail Drawer
**Goal:** Help citizens and officials inspect ward supply status, refill windows, and actionable guidance.

> *"Build an interactive Ward-Wise Water Availability Dashboard with status filters (All, Normal, Low Pressure, Disrupted), search by ward/locality, Card Grid and Table views, and a Ward Detail Drawer showing a 7-day reserve trend, active leak counts, and Citizen vs. Official actions."*

**Refinements Applied:**
- Added an inline SVG 7-day reserve sparkline inside the drawer (`renderSparklineSvg`) so trends render crisply offline with zero charting library dependencies.
- Linked `Active Leaks` dynamically to `state.leaks` so submitting or resolving a leak ticket immediately updates the ward's open leak count and top KPI strip.
- Added Control Room status simulation buttons inside the drawer when in Admin View.

---

## Prompt 3 — Water Tanker Allocation Simulator
**Goal:** Model scarce tanker capacity and reserve water constraints during pipeline disruptions.

> *"Build an interactive Water Tanker Allocation Simulator with sliders for tankers (5–60), capacity (5,000 L / 10,000 L / 15,000 L), trips/day, reserve water pool (L), 3 priority modes (Critical Outage & Vulnerable First, Population-Weighted Fair Split, Balanced Hybrid), and crisis ward toggles. Display demand vs. deliverable, per-ward trips, unmet deficit, and before/after relief bars."*

**Refinements Applied:**
- Enforced realistic physical constraints: `totalDeliverable = min(tankers * capacity * tripsPerDay, reservePoolLiters)` and integer trip assignment capped by each ward's crisis demand.
- Added stacked **Before vs. After Relief Coverage** bars to visually distinguish baseline piped availability from tanker-delivered relief and unserved deficit.

---

## Prompt 4 — Privacy-First Leak Reporting & Household Conservation Planner
**Goal:** Close the loop between street distribution losses and household demand reduction.

> *"Add a Pipeline Leakage Reporting & Field Queue (with Ward, Landmark, Issue Type, Severity, L/hr loss, optional local photo preview, and no personal IDs) with 4-stage progression, plus a Household Water Consumption Calculator & Conservation Planner with LPCD benchmark comparison, Disruption Survival Buffer, and interactive savings checklist."*

**Refinements Applied:**
- Added a clear privacy callout warning against entering Aadhaar, phone numbers, or personal names.
- Built a live **Disruption Survival Buffer** showing how many days stored household water lasts at normal usage versus emergency 55 LPCD rationing.
- Persisted all user leak submissions, simulator configurations, calculator inputs, and checklist progress to `localStorage` (`js/storage.js`).

---

## Prompt 5 — Verification & Quality Pass
**Goal:** Verify responsiveness, bilingual switching, persistence, and runtime error-free behavior in a live browser.

> *"Serve AquaGrid Jabalpur locally, inspect both Citizen and Control Room views, test English/हिंदी switching, submit a leak report, run tanker allocation scenarios, verify household LPCD calculations, and confirm zero console errors."*
