## 4. Component Hierarchy

```
App
├── DataProvider (Context: Loads data.json)
├── Layout
│   ├── Navigation (Left Column / Dashboard)
│   └── MainContent
│       ├── DashboardView
│       │   ├── WeeklyFocusWidget
│       │   ├── FridayTargetsWidget
│       │   └── CustomerList (Searchable)
│       │       └── CustomerRow
│       └── CustomerView (The Presentation)
│           ├── CustomerHeader
│           └── ProductCarousel
│               ├── FilterToggle ("Show Opportunities")
│               ├── SwipeContainer (Snap-Scroll)
│               │   ├── ProductCard
│               │   │   ├── ProductImage
│               │   │   ├── MetricsBadge (Red/Green)
│               │   │   └── OrderStepper (Input)
│               │   └── SummaryCard (End of Deck)
│               └── CarouselIndicators (Dots)
```