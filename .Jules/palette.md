## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2026-01-31 - Tactile Feedback in Static Navigation
**Learning:** Adding `active:scale-95` (or 90) and `transition-all` creates an immediate "app-like" feel for web buttons without JavaScript logic, but requires `focus-visible` handling to ensure the transition doesn't interfere with accessibility outlines.
**Action:** Standardize `active:scale` + `focus-visible:ring` pattern for all primary touch targets.
