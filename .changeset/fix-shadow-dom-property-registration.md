---
"react-scan": patch
---

Fix overlay UI rendering (toggle switch thumb, resize handles, arrow rotation, slider thumb) that broke in 0.5.7 when Tailwind v4 introduced `@property` rules for `--tw-translate-*` and other utilities. Chrome does not register `@property` rules declared inside a shadow-DOM `<style>`, so `translate: var(--tw-translate-x) var(--tw-translate-y)` collapsed to `none`. React Scan now hoists the bundled `@property` rules to `document.head`, where they cascade into the shadow tree and the initial values apply as intended.
