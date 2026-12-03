# Waypoint Design System

**An experimental design system designed for humans, developers, and AI-assisted workflows.**

Waypoint is the build phase of **Open Design System Lab**, an exploration of how design-system knowledge can be structured, discovered, and validated when AI agents participate in product-design and implementation workflows.

The goal is not to build a large component catalog. It is to establish a small, explicit, reusable system that can evolve through real product needs. **Road Trip Colombia** is the planned product case study for applying and stress-testing it; its product problem and scope are still to be researched.

## Project status

| Area | Status |
| --- | --- |
| Foundations v0.1 | Design decisions approved; component-level validation pending |
| Color tokens v0.1 | Initial DTCG JSON files authored |
| Typography, spacing, radius, icon, and responsive tokens | Next |
| Component library | Not yet implemented; Button is the first planned vertical slice |
| Automated token checks / component accessibility testing | Planned, not yet implemented |

## Repository structure

```text
.
├── README.md
├── docs/
│   └── foundations/
│       └── waypoint-foundations-v0.1.md
└── tokens/
    └── color/
        ├── palette.tokens.json
        └── semantic.tokens.json
```

## Foundations

Approved v0.1 design decisions cover:

- **Color:** indigo, neutral, and orange palettes, core semantic roles, and success/warning/error/info feedback colors.
- **Typography:** Manrope with eight named text styles and one scale for mobile and desktop.
- **Spacing:** 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, and 64 px.
- **Radius:** 0, 4, 8, 12, 16, and full.
- **Iconography:** Lucide outline, 16/20/24 px, 2 px stroke.
- **Responsive:** mobile-first; breakpoints at 600 and 1024 px.

See the [Foundations v0.1 decision record](docs/foundations/waypoint-foundations-v0.1.md) for the approved values, rationale, and deferred decisions. That document records design intent; token JSON files are the canonical technical source for implemented token values.

## Token architecture

Waypoint follows a **primitive/reference → semantic → component-specific (only when justified)** approach.

- [`palette.tokens.json`](tokens/color/palette.tokens.json) contains the 31 approved primitive colors (three 10-step palettes and global white).
- [`semantic.tokens.json`](tokens/color/semantic.tokens.json) contains semantic color aliases and twelve feedback tokens (`background`, `solid`, `text` for each feedback status).
- Semantic aliases refer to values in the palette file. Both files **must be loaded together** by a consuming tool or build process.
- The color token data uses the [DTCG 2025.10 specification](https://www.designtokens.org/tr/2025.10/format/). A full automated compatibility and build pipeline has not yet been configured.

Example:

```text
color.palette.indigo.600 → color.action.primary
```

## Working principles

1. One canonical owner for each implemented value; generated outputs must not become competing sources of truth.
2. Prefer semantic aliases to hardcoded palette values in product interfaces.
3. Reuse → compose/adapt → introduce a new capability only when evidence supports it.
4. Design decisions require human review; AI output does not become canonical by default.
5. Do not claim accessibility conformance until component behavior and combinations are tested.

## Next steps

1. Author and validate the remaining foundation tokens.
2. Introduce repeatable token-reference and format checks.
3. Design, review, build, and test the **Button** vertical slice.
4. Apply the system in a product-design workflow and record justified gaps for v0.2.

## Scope note

Elevation, dark mode, advanced multi-brand theming, and component-specific token catalogs are intentionally deferred until needed.

**License:** not yet selected. A public GitHub repository is not, by itself, an open-source license.
