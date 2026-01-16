## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Missing Keyboard Focus Indicators
**Learning:** The Muse prototype completely lacked visible focus states for keyboard users, making navigation impossible for them.
**Action:** Always verify `focus-visible` styles are present on all interactive elements, using a consistent ring style (e.g., `focus-visible:ring-2`) to ensure accessibility compliance.
