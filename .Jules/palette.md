## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Missing Keyboard Focus Indicators
**Learning:** The prototype lacked visible focus states for interactive elements, making keyboard navigation impossible to track visually.
**Action:** Always add `focus-visible` ring styles to buttons and links, using `ring-offset` to ensure contrast against different backgrounds.
