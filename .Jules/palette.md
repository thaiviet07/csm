## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-26 - Focus Ring Clipping on Icon Buttons
**Learning:** Standard Tailwind focus rings (`ring-2`) often clip or look cramped on small icon-only buttons with tight containers.
**Action:** Apply `px-1 -ml-1` to these buttons to expand the focus ring area without affecting the visual layout flow.
