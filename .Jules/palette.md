## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2026-01-26 - Interactive State Consistency
**Learning:** Buttons in Muse require `transition-all` instead of just `transition-colors` to support tactile `active:scale-95` feedback without conflict. Focus rings on bottom navigation need `focus-visible:ring-inset` to avoid overflow clipping.
**Action:** Standardize all buttons with `transition-all active:scale-95` (or 90) and ensure focus rings are visible against the dark mode palette.
