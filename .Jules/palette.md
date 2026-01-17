## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Tactile Feedback and Focus States
**Learning:** Interactive elements lacked tactile feedback (active states) and visible focus indicators, making the app feel static and hindering keyboard navigation.
**Action:** Consistently apply `active:scale-95` for touch feedback and `focus-visible:ring-2` with high-contrast colors for accessibility on all interactive buttons.
