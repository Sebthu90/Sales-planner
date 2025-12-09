## 3. Functional Requirements

### 3.1 Data Ingestion ("The Magic JSON Maker")
**ID:** FR-01
**Description:** A standalone Python script to transform raw Excel files into a structured `data.json` file for the app.
**Requirements:**
*   Must read the provided Excel template.
*   Must extract: Customer Name, Product Details (SKU, Image URL/Path), Last Year's Order Qty, Suggested Order Qty, National Plan text.
*   Must output a valid JSON file.

### 3.2 Weekly Planning Dashboard ("What Do I Do?")
**ID:** FR-02
**Description:** The landing screen for the salesperson.
**Requirements:**
*   **Header:** App Logo/Title.
*   **Focus Section:** Display "National Focus" and "Friday Targets" (sourced from JSON).
*   **Customer List:** Display a searchable/scrollable list of customers available in the loaded data.

### 3.3 Customer Presentation View ("Make Excel Sexy")
**ID:** FR-03
**Description:** The core selling interface.
**Requirements:**
*   **Header:** Display selected Customer Name clearly.
*   **Product Cards:** List products visually. Each card must show:
    *   High-quality Product Image.
    *   **Metric:** "Order vs Last Year" (displayed as a clean +/- number, color-coded Red/Green).
    *   **Suggestion:** "Suggested Adjustment" (e.g., "+1 Halvpall").
*   **Interaction:** A simple "Accept" or "Acknowledge" button for the suggestion.