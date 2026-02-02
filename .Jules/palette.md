## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2025-02-02 - Focus Indicators for Mobile-First UIs
**Learning:** Standard outline focus rings often clip on tight layouts or look unpolished on icon-only buttons.
**Action:** Use `focus-visible:ring-2` with `px-1 -ml-1` (or `rounded-full p-1`) to create breathable focus areas without layout shifts.
