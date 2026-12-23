---
name: carbon-spacing-grid
description: Design and implement spacing and 16-column 2x Grid layouts using IBM Carbon Design System v11. Use when applying Carbon's 2px to 160px spacing scale ($spacing-01 through $spacing-13, $fluid-spacing-01 to 04), 2x Grid breakpoints (sm, md, lg, xlg, max), Wide/Narrow/Condensed gutter modes, @carbon/layout Sass tokens, or migrating legacy v10 layout tokens.
license: MIT
metadata:
  author: nemuio-o
  version: "1.0.0"
  source: "https://www.carbondesignsystem.com/building-blocks/foundations/spacing"
---

# carbon-spacing-grid

Apply IBM Carbon Design System v11's unified spacing scale (2px to 160px) and 2x Grid (4/8/16 columns) to enterprise web applications.

## When to Use

- Designing or coding UIs with IBM Carbon Design System v11 (`@carbon/react`, `@carbon/layout`, `@carbon/styles`)
- Selecting exact `$spacing-01` through `$spacing-13` or `$fluid-spacing-01` through `$fluid-spacing-04` tokens
- Configuring 2x Grid breakpoints (`sm`, `md`, `lg`, `xlg`, `max`) and Wide, Narrow, or Condensed gutter modes
- Migrating legacy Carbon v10 `$carbon--layout-*` or `$carbon--spacing-*` tokens to v11

## Core Principles

1. **8px Mini Unit with 2px micro precision**: Carbon's grid and spacing derive from an 8px mini unit (`$spacing-03`), subdivided down to `2px` (`$spacing-01`) for tight component internals and scaled up to `160px` (`$spacing-13`) for macro layout.
2. **Unified v11 scale**: Carbon v11 removed the separate v10 `$carbon--layout-*` tokens and unified all component and layout spacing under `$spacing-01` through `$spacing-13`.
3. **Never let typography hang into gutters**: In Narrow mode, containers may hang `16px` into gutters, but text must always stay strictly aligned to the column grid.
4. **Spacing tokens are static, not auto-responsive**: Fixed `$spacing-*` tokens do not shrink automatically on smaller viewports; swap tokens at breakpoints (e.g., `$spacing-05` at 1440px down to `$spacing-03` at 768px) or use `$fluid-spacing-*`.

## Spacing Scale (`$base-font-size: 16px`)

| Token (v11 SCSS) | rem | px | Legacy v10 Equivalent | Typical Role |
| --- | --- | --- | --- | --- |
| `$spacing-01` | `0.125rem` | `2px` | `$carbon--spacing-01` | Micro adjustments |
| `$spacing-02` | `0.25rem` | `4px` | `$carbon--spacing-02` | Tight internal spacing |
| `$spacing-03` | `0.5rem` | `8px` | `$carbon--spacing-03` | 1x Mini Unit |
| `$spacing-04` | `0.75rem` | `12px` | `$carbon--spacing-04` | Compact element gap |
| `$spacing-05` | `1rem` | `16px` | `$carbon--layout-01` | 2x Mini Unit / standard padding |
| `$spacing-06` | `1.5rem` | `24px` | `$carbon--layout-02` | Component group gap |
| `$spacing-07` | `2rem` | `32px` | `$carbon--layout-03` | Wide gutter / form group separation |
| `$spacing-08` | `2.5rem` | `40px` | `$carbon--spacing-08` | Medium-large layout gap |
| `$spacing-09` | `3rem` | `48px` | `$carbon--layout-04` | Large layout / accessible target size |
| `$spacing-10` | `4rem` | `64px` | `$carbon--layout-05` | Major section separation |
| `$spacing-11` | `5rem` | `80px` | `$carbon--spacing-11` | Extra-large separation |
| `$spacing-12` | `6rem` | `96px` | `$carbon--layout-06` | Macro section separation |
| `$spacing-13` | `10rem` | `160px` | `$carbon--layout-07` | Maximum fixed layout step |

- **Fluid spacing tokens**: `$fluid-spacing-01` (`0`), `$fluid-spacing-02` (`2vw`), `$fluid-spacing-03` (`5vw`), `$fluid-spacing-04` (`10vw`).

## 2x Grid Breakpoints and Gutter Modes

### Breakpoints

| Breakpoint | Width (`px / rem`) | Columns | Column % | Base Column Width | Padding | Outer Margin |
| --- | --- | --- | --- | --- | --- | --- |
| Small (`sm`) | `320 / 20` | `4` | `25%` | `80px` | `16px` | `0` |
| Medium (`md`) | `672 / 42` | `8` | `12.5%` | `80px` | `16px` | `16px` |
| Large (`lg`) | `1056 / 66` | `16` | `6.25%` | `64px` | `16px` | `16px` |
| X-Large (`xlg`) | `1312 / 82` | `16` | `6.25%` | `80px` | `16px` | `16px` |
| Max (`max`) | `1584 / 99` | `16` | `6.25%` | `96px` | `16px` | `24px` |

Above `1584px`, either grow the outer margins (Editorial = centered; Product/Docs = left-aligned) or add columns in pairs (High-density interface model).

### Gutter Modes

| Mode | Gutter | Behavior | When to Use |
| --- | --- | --- | --- |
| **Wide** (default) | `32px` | Containers stay inside column edges | Long-form text, imagery, **mandatory for labeled form inputs and dropdowns** |
| **Narrow** | `16px` | Containers hang `16px` into gutter; text does not | Most product UIs balancing density with clean typographic alignment |
| **Condensed** | `1px` | Tiles separated by `1px` `$border-subtle` rule | Dashboards, overview portals, dense tile grids |

## Panels, Touch Targets, and Sass Implementation

- **Panels**: `Flexible panels` collapse/expand (fixed expanded width, non-resizable; compresses or pushes the grid); `Fixed panels` sit outside the responsive grid and never collapse.
- **Targets & Forms**: Use `Large (lg)` `48px / 3rem` for accessible touch targets (such as icon-only tabs). Separate checkboxes in forms from the next component by at least `32px` (`$spacing-07`), or `24px`/`16px` in tighter forms.
- **Sass (Dart Sass required; `node-sass` is unsupported in v11)**:

```scss
@use '@carbon/layout';

.card {
  padding: layout.$spacing-05;
  margin-bottom: layout.$spacing-07;
  min-height: layout.rem(48px);
}
```

Use Carbon's `Stack` component for vertical or horizontal token-driven spacing in React.

## Verification Checklist

- [ ] All spacing uses v11 `$spacing-01`..`$spacing-13` or `$fluid-spacing-01`..`04` (no deprecated `$carbon--layout-*`)
- [ ] Labeled form inputs and dropdowns use **Wide (`32px`)** gutter mode
- [ ] Typography never hangs into Narrow gutters
- [ ] Condensed grids include `1px` `$border-subtle` borders between adjacent tiles
- [ ] No percentage values used for component internal padding/margin (except 5% grid margin alignment)

## Gotchas

- **Do not use `%` for component padding or margin**: Percentage sizing is allowed for region splits (50%, 33%) and min/max widths, not internal component spacing.
- **Mix gutter modes deliberately**: Combine Narrow or Condensed regions with Wide regions on the same page so labeled inputs remain in Wide mode.
- **Legacy v10 imports fail in v11**: Replace `@import 'carbon-components/scss/globals/scss/spacing';` with `@use '@carbon/styles/scss/spacing';` or `@use '@carbon/layout';`.

## Primary Sources

- [Spacing - IBM Carbon Design System](https://www.carbondesignsystem.com/building-blocks/foundations/spacing)
- [Spacing Code - IBM Carbon Design System](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/code)
- [2x Grid - IBM Carbon Design System](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid)
- [2x Grid Guidelines - IBM Carbon Design System](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines)
- [Carbon v11 Migration Guide - GitHub](https://github.com/carbon-design-system/carbon/blob/main/docs/migration/v11.md)
