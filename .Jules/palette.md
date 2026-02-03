## 2024-10-25 - Accessibility Gaps in Muse Prototype
**Learning:** The Muse prototype uses `div` elements for images and icon-only buttons without labels, creating significant accessibility barriers.
**Action:** Systematically audit all interactive elements for `aria-label` and ensure decorative `div`s with semantic meaning carry `role="img"`.

## 2024-10-25 - Standardized Focus & Touch Patterns
**Learning:** Tailwind's `focus-visible` coupled with `active:scale-95` creates a native-feeling, accessible interaction model that works seamlessly across dark/light modes.
**Action:** Apply this standard class set to all future interactive elements: `focus-visible:ring-2 focus-visible:ring-primary dark:focus-visible:ring-white focus-visible:outline-none transition-all duration-200 active:scale-95`.
