## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-25 - Missing Focus Indicators
**Learning:** The entire application lacked visual focus indicators for keyboard navigation, making it inaccessible for non-mouse users.
**Action:** Added `focus-visible` utility classes to all interactive elements to ensure compliance without affecting mouse users.
