## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-25 - Tactile Feedback and Focus Consistency
**Learning:** Icon-only buttons often lack sufficient hit area for focus rings. Adding padding with counter-margins (`p-1 -ml-1`) expands the interactive area without disrupting visual alignment.
**Action:** Apply `active:scale-95` and `focus-visible` styles with hit-area expansion to all interactive elements for consistent feedback.
