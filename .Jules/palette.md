## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Tactile Feedback and Focus Consistency
**Learning:** Static prototypes often feel unresponsive and are inaccessible without explicit `active` states and `focus-visible` indicators. Adding `active:scale-95` and consistent focus rings transforms the experience from "static site" to "app-like".
**Action:** Default all interactive elements to have `focus-visible` rings and `active:scale` transforms unless there is a specific design reason not to.
