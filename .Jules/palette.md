## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-25 - Tactile & Accessible Focus Patterns
**Learning:** Standard Tailwind focus rings often clip or look cramped on icon-only buttons.
**Action:** Use `px-1 -ml-1` on icon buttons to breathe, and `ring-inset` for fixed-height containers like bottom navs.
