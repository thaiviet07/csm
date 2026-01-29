## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2025-01-29 - Standardizing Focus Indicators
**Learning:** Edge-to-edge navigation bars require `focus-visible:ring-inset` to prevent focus rings from being clipped or causing overflow scrollbars.
**Action:** Always check container boundaries when applying focus rings and use `ring-inset` for constrained or sticky elements.
