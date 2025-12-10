# Analysis: Excel Data Transformation Options for SSP MVP

**Date:** 2025-12-09
**Context:** The Sales Success Planner (SSP) requires a "Magic JSON Maker" to transform complex, "huge" Excel files into a clean `data.json` format for the iPad web application.
**Constraint:** Must be implemented quickly for the Thursday MVP deadline.

## Option 1: Python Script (Recommended)
Using the `pandas` library, which is the industry standard for data manipulation.

*   **How it works:** A standalone script (`magic_maker.py`) reads the `.xlsx` file, cleans the data, and dumps a JSON file.
*   **Pros:**
    *   **Extremely Powerful:** Handles huge files and complex transformations (merging sheets, filtering rows) effortlessly.
    *   **Fast Development:** 10-20 lines of code can often do the job of hundreds in other languages.
    *   **Data Cleaning:** Excellent for handling missing values or weird formatting in the source Excel.
*   **Cons:** Requires Python environment (easy for you, maybe harder if distributing the script to non-techies later).
*   **Verdict:** **Best for MVP.** It's the fastest way to handle "messy" real-world Excel data reliably.

## Option 2: Node.js Script (SheetJS)
Using the `xlsx` (SheetJS) library.

*   **How it works:** A JavaScript file (`convert.js`) running in Node reads the file.
*   **Pros:**
    *   **Single Language:** Keeps the whole project (App + Script) in JavaScript/TypeScript.
    *   **Integration:** Easier to eventually move this logic *into* the web app itself (if you want drag-and-drop parsing later).
*   **Cons:** `pandas` is generally more intuitive for complex data "reshaping" (pivoting/filtering) than raw JS arrays.
*   **Verdict:** Good backup if you want to avoid installing Python.

## Option 3: Excel Power Query / VBA
Using Excel's built-in tools to export JSON.

*   **How it works:** You build a "Query" inside the Excel file that reshapes the data, or write a VBA macro to "Save as JSON".
*   **Pros:** No external code required; lives inside the Excel file.
*   **Cons:**
    *   **Fragile:** VBA is notoriously annoying to debug.
    *   **Hidden Logic:** Logic gets buried inside the Excel file rather than visible in your git repo.
    *   **Hard to Version Control.**
*   **Verdict:** Avoid for this project. Too risky for a Thursday deadline.

## Recommendation: Option 1 (Python + Pandas)

For the "Magic JSON Maker," **Python with Pandas** is the superior choice for speed and reliability.

**Why:**
1.  **Speed:** You can write the transformation logic in minutes.
2.  **Flexibility:** You can easily "print" the data to console to debug exactly what's going wrong with the input file.
3.  **Scalability:** It handles large datasets without crashing.

**Proposed Script Structure:**
```python
import pandas as pd
import json

# 1. Load Data
df = pd.read_excel('input.xlsx', sheet_name='Sheet1')

# 2. Transform
# - Filter for active customers
# - Calculate "Gap" (Order vs Last Year)
# - Format columns

# 3. Export
data = df.to_dict(orient='records')
with open('src/data.json', 'w') as f:
    json.dump(data, f, indent=2)
```
