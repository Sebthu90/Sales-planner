## 5. State Management Strategy
### 5.1 Global Data State
*   `DataContext`: Loads `data.json` on mount. Provides `isLoading`, `error`, and `data` objects.

### 5.2 Session State (The "Order")
*   **Scope:** `CustomerView`.
*   **State:** `orders: Record<sku, number>`
*   **Logic:**
    *   Initialize with `suggested_qty` from JSON.
    *   User updates via Stepper -> Updates `orders[sku]`.
    *   Summary Card reads `orders` to compute totals.
    *   **Reset:** On navigating back to Dashboard, state is cleared (Ephemeral for MVP).