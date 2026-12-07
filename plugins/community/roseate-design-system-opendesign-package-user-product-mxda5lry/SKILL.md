# Roseate design system (OpenDesign package `user:product`)

## Product context
Roseate (`@insight-health-ai/roseate`, v0.17.0) is Insight Health's shared React component library for Aura, Aiva, Inbox and Lumi — Ant Design + Emotion + Tailwind on one token set.

Source folder: `/Users/anoop/work/roseate` (tokens in `src/theme/tokens`, antd mapping in `src/theme/antd/createAntdTheme.ts`, fonts in `src/styles/index.css`, logo in `src/components/logo/logo.tsx`).

## Package contents
| Path | Contents |
| --- | --- |
| `DESIGN.md` / `BRAND.md` | Canonical guide: roles, states, contrast, type, layout, kit, do/don't |
| `brand.json` | Machine-readable brand + `seed` overrides (colorPrimary #1dc396, colorLink #5d3fd3, Poppins, radius 6, controlHeight 32) |
| `logos/` | Insight Health wordmark + icon (localized from Roseate's `LOGO_URL`s) |
| `context/local-code/` | Intake evidence note + source snapshots |
| `context/brand.provisional.json` | Superseded first-pass values from pasted DESIGN.md |
| `system/` | Engine output from `od brand finalize`: tokens (default/dark/compact), `variables.css`, `theme.json`, `kit.html`, `kit.dark.html`, `artifacts/*` |
| `SKILL.md` | Agent instructions for using this system |

## Regenerate
Edit `brand.json`, then `od brand preview product-6d3556` and `od brand finalize product-6d3556`. Never edit `system/` by hand.

## Provenance

Formalized by OpenDesign from candidate cf72a774-ab0a-467e-a55b-e3475fe23ddf.
