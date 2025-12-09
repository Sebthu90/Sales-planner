# UI/UX Specification: Sales Success Planner (SSP)

**Version:** 1.0
**Date:** 2025-12-09
**Status:** MVP Specification

## 1. Design Philosophy
*   **Aesthetic:** "Clean Enterprise." High contrast, large touch targets (iPad optimized), minimal visual noise.
*   **Tone:** Professional, persuasive, empowering.
*   **Core Metaphor:** The "Card." Moving away from rows (Excel) to distinct objects (Products/Tasks).

## 2. Global Elements
*   **Typography:** Sans-serif (Inter or system-ui). Readable at arm's length (Base size: 16px, Headers: 24px+).
*   **Color Palette:**
    *   **Background:** Off-white / Light Gray (`#f3f4f6`) to reduce glare.
    *   **Primary Action:** Royal Blue (`#2563eb`) for buttons.
    *   **Success:** Emerald Green (`#10b981`) for positive metrics/acceptance.
    *   **Warning/Deficit:** Rose Red (`#e11d48`) for negative "vs Last Year" numbers.
*   **Icons:** Lucide React (Stroke width: 2px).

## 3. Screen Specifications

### 3.1 Dashboard (Home)
**Layout:** Two-column grid (Landscape).
*   **Left Column (30%): Navigation & Focus**
    *   **Header:** App Logo + "Good Morning, [Name]"
    *   **Widget:** "Weekly Focus" (Text block from JSON).
    *   **Widget:** "Friday Targets" (Bullet list).
    *   **Metadata:** "Data valid as of: [Date]" (Small, subtle text, sourced from `data.json` timestamp).
*   **Right Column (70%): Customer List**
    *   **Search Bar:** Sticky top. "Search Store..."
    *   **List Items:** Simple rows.
        *   Text: Store Name + ID.
        *   Icon: Chevron Right.
        *   *Interaction:* Tap navigates to `CustomerView`.

### 3.2 Customer View ("The Presentation")
**Layout:** Single distinct view, focused on the conversation.
*   **Header:**
    *   Back Button (< Dashboard).
    *   Title: [Store Name] (Large, Bold).
    *   Subtitle: "Weekly Proposal".

*   **Product Card Carousel (Focus Mode)**
    *   **Interaction:** Horizontal scroll/swipe container. Snap-to-center. Focuses on ONE product at a time to drive the conversation.
    *   **Filtering:** Default to showing only "Opportunities" (items with a suggested adjustment or significant gap). Toggle "Show All / Show Opportunities" to switch view.
    *   **Card Component:**
        *   **Container:** White card, shadow-md, rounded-xl. Width: 80% of screen (centered).
        *   **Visual State:** If "Vs Last Year" is negative: Subtle red tint (`bg-red-50`) + red border (`border-red-200`).
        *   **Layout:** Vertical stack (Image Top) or Landscape Split (Image Left).
    
    *   **Card Content:**
        *   **Top (Image):**
            *   Large, high-quality. Object-fit: contain.
            *   *Tech Logic:* Source from `/public/images/{sku}.jpg`.
        *   **Middle (Data):**
            *   Title: Product Name (Bold, Large).
            *   **ID Badge:** "EPD: [Value]" (Small, Gray, Pill-shape). *Flexible label for Customer-specific ID.*
            *   **The Metric:** "Vs Last Year: [Value]" (Color-coded Red/Green).
            *   **Reason Context:** "Why? [National Plan Text]" (If available for this product, small and subtle).
        *   **Bottom (The Close):**
            *   **Suggestion:** "Proposed: [Qty]" (Label).
            *   **Input Action:** **Numeric Stepper Field**.
                *   [ - ] Button.
                *   [ Input: Default = Suggested Qty ].
                *   [ + ] Button.
                *   *Logic:* User creates the final order number here.

    *   **Empty State:** If a store has no opportunities or products: "Great job, [Store Name]! No new deviations found. All set!" (Positive message).
    *   **The "Summary Card" (End of Deck):**
        *   *Purpose:* Closes the meeting loop.
        *   **Content:**
            *   Title: "Order Summary".
            *   List: All modified/accepted items.
            *   **Total Volume:** Sum of all quantities.
            *   **Final Action:** "Finish Meeting" (Resets view / returns to Dashboard).

## 4. User Interaction Model
*   **Navigation:**
    *   Dashboard: Vertical Scroll.
    *   Customer View: **Horizontal Swipe** (Card Deck).
*   **Feedback:** Immediate visual update on Stepper (+/-).
*   **Error States:**
    *   Image Missing: Show placeholder.
    *   Data Missing: Show "N/A".

## 5. Assets Required
*   **Product Images:** ~5-10 JPEGs named by SKU (e.g., `1234.jpg`).
*   **Logo:** Simple SVG app icon.
*   **JSON Data:** Validated structure matching the component needs.
