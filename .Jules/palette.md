## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Tactile and Focus Feedback Standards
**Learning:** Dark mode interfaces obscure default browser focus rings, and static buttons lack "heft" on mobile.
**Action:** Apply `focus-visible:ring-2 dark:focus-visible:ring-white` and `active:scale-95` to all primary interactive elements to ensure accessibility and responsiveness.
