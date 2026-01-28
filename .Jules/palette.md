## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-05-22 - Tactile Feedback & Focus Visibility
**Learning:** Interactive elements lacked tactile feedback and keyboard focus indicators. Adding `active:scale` requires `transition-all` (not just `transition-colors`) for smooth animation.
**Action:** Standardize on `active:scale-95 transition-all` and `focus-visible:ring-2` for all touch targets to improve perceived responsiveness and accessibility.
