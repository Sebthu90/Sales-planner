# Story: Weekly Planning Dashboard

## As a Sales Representative,
I want to see my weekly national focus and Friday targets,
And a list of my customers so that I can quickly plan my week and select a customer for presentation.

## Acceptance Criteria

### Functional
*   **GIVEN** I open the Sales Success Planner app,
    **WHEN** the app loads successfully,
    **THEN** I should see the "Weekly Planning Dashboard" as the initial screen.
*   **GIVEN** I am on the "Weekly Planning Dashboard",
    **WHEN** the data has loaded from `data.json`,
    **THEN** I should see the "National Focus" text.
*   **GIVEN** I am on the "Weekly Planning Dashboard",
    **WHEN** the data has loaded from `data.json`,
    **THEN** I should see the "Friday Targets" as a bulleted list.
*   **GIVEN** I am on the "Weekly Planning Dashboard",
    **WHEN** the data has loaded from `data.json`,
    **THEN** I should see a searchable list of customers.
*   **GIVEN** I am on the "Weekly Planning Dashboard",
    **WHEN** I tap on a customer in the list,
    **THEN** I should be navigated to the "Customer Presentation View" for that customer.
*   **GIVEN** I am on the "Weekly Planning Dashboard",
    **WHEN** the `data.json` contains a `generated_at` timestamp,
    **THEN** I should see "Data valid as of: [Date]" displayed on the dashboard.

### Non-Functional
*   The dashboard should be optimized for iPad landscape orientation.
*   The dashboard should load instantly from local `data.json`.
*   The UI should be minimalist and high-contrast, adhering to the design philosophy.

## Technical Notes

*   **View:** `DashboardView` (as per `architecture.md`).
*   **Components:** `WeeklyFocusWidget`, `FridayTargetsWidget`, `CustomerList`, `CustomerRow`.
*   **Data Source:** `DataContext` will provide `national_focus`, `friday_targets`, and `customers` from `data.json`. The `generated_at` timestamp will also be sourced from `data.json`.
*   **Styling:** Tailwind CSS.
*   **Icons:** Lucide React (e.g., for customer row chevrons).
*   **Relevant Docs:**
    *   `docs/prd/2-functional-requirements.md` (FR-02)
    *   `docs/front-end-spec/2-screen-specifications.md` (3.1 Dashboard (Home))
    *   `docs/architecture/3-component-hierarchy.md`
    *   `docs/architecture/2-data-schema.md` (AppData structure)

## Estimated Effort: Medium

## Status: Ready
