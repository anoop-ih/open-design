---
name: roseate-design-system
description: Build Insight Health product UI (Aura, Aiva, Inbox, Lumi) with Roseate tokens and components.
---

# Using Roseate

1. Load `system/variables.css` (or bind DESIGN.md hex values). Ground `#f3f4f6`, surfaces `#ffffff`, text `#111827`, muted `#6b7280`, borders 1px `#e5e7eb`.
2. Font: Poppins 400/500 body at 14px, 600 headings. Google Fonts URL in `brand.json`.
3. Primary action: green `#1dc396` fill with **ink text** (`#111827`) or `#165f4a` fill with white — never white on `#1dc396`. Hover = 700, active = 800 shade.
4. Links + "accent" buttons: violet `#5d3fd3` (hover `#4d32b4`).
5. Radius 6px on controls/cards; 8–12px only for large containers. Controls 24/32/40px.
6. Spacing on 4px unit; 8px inline, 16px group, 32px section. Cards padded 24px, outlined, unshadowed.
7. States: danger `#dc2626`, warning `#eab308` (fill only, text `#854d0e`), info `#3b82f6`; washes are the 50 shade.
8. Logo: `logos/insight-health-logo-black.svg`; icon below 120px width. Light backgrounds only.
9. Copy: sentence case, short imperative verbs, clinical plain language. Synthetic data only — never PHI.
10. In React code, import from `@insight-health-ai/roseate/components` and wrap with `RootProvider` instead of restyling antd.
