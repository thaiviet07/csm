## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-25 - Tactile Feedback and Focus Indicators
**Learning:** Custom interactive elements often lack tactile feedback and keyboard focus indicators, making the app feel unresponsive and inaccessible.
**Action:** Standardize usage of `active:scale-95` for buttons and explicit `focus-visible:ring` styles to ensure responsiveness and accessibility.
