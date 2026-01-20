## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2025-01-20 - Missing Focus Indicators
**Learning:** The prototype relied on browser defaults for focus states, making keyboard navigation impossible, especially in dark mode where default outlines may be invisible.
**Action:** Apply `focus-visible:ring-2` with context-aware `ring-offset` colors (e.g., `dark:ring-offset-black`) to all interactive elements.
