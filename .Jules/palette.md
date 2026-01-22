## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2025-01-22 - Tactile Feedback and Focus Indicators
**Learning:** Default browser focus rings are often invisible or ugly on custom dark/light themes. Users also lack feedback on touch devices without active states.
**Action:** Standardize `focus-visible:ring-2` with theme-aware colors and `active:scale-95` for all interactive elements to improve accessibility and "feel".
