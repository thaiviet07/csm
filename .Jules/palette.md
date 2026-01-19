## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Interactive Feedback Patterns
**Learning:** Buttons lacked keyboard focus states and touch feedback. Focus rings must handle dark mode explicitly (`dark:focus-visible:ring-white`) to be visible against dark backgrounds.
**Action:** Standardize all buttons with `focus-visible:ring-2` (responsive to theme) and `active:scale-95` for tactile feedback.
