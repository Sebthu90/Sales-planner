# UI & System Analysis: Sales Success Planner

**Date:** 2025-12-09
**Status:** Completed
**Scope:** Analysis of Legacy Excel Process & MVP Requirements

## 1. Existing System (The "Brownfield" Context)
The "existing system" is a manual process relying on distributed Excel spreadsheets and mental tracking.

*   **Current UI:** Excel Spreadsheets (dense, tabular data, hard to read on iPad).
*   **Current UX:**
    *   **Planning:** Reps check emails/files for targets. High cognitive load.
    *   **Presentation:** Reps show raw Excel grids to customers. confusing and unpersuasive.
*   **Data Flow:** Manual entry/reading of static files.

## 2. Transformation Goals (The "Enhancement")
The goal is to replace the "Excel UI" with a specialized "iPad Web App UI".

*   **New UI Paradigm:**
    *   **Visual Cards:** Replace rows with visual product cards.
    *   **Focus Dashboard:** Replace "hunting for info" with a summary landing page.
    *   **Interactive:** Simple "Accept" buttons instead of mental notes.
*   **Data Strategy:**
    *   **Input:** Existing Excel files (Constraint: Must not change the business process of *creating* the data).
    *   **Middleware:** "Magic JSON Maker" (Python/Pandas) to bridge Legacy Excel -> Modern JSON.
    *   **Output:** Read-only JSON consumed by React App.

## 3. Technical Constraints & Recommendations
*   **Frontend:** React + Tailwind (Speed to market).
*   **State:** Local state only (MVP).
*   **Assets:** Need distinct images for product cards (crucial for "Sexy" factor).
*   **Legacy Integration:** The Python script is the critical link to the "Brownfield" data source.

## 4. Conclusion
The "Brownfield" aspect is the data source (Excel). The UI will be Greenfield (React). The architecture must strictly separate the *Data Transformation* (Python) from the *Data Presentation* (React) to ensure the app remains lightweight and offline-capable.
