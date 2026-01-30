## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-27 - Tactile Feedback & Focus Indicators
**Learning:** Interactive elements feel "dead" without active states. Adding `active:scale-95` and `transition-all` makes the app feel responsive. Consistent `focus-visible` rings are crucial for keyboard navigation in dark interfaces.
**Action:** Always include `transition-all active:scale-95` on icon buttons and ensure focus rings have sufficient contrast in dark mode.
