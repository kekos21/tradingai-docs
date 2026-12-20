---
name: Художник — Рынок Нарисован
description: Mobile Telegram trading companion with pencil-paper and dark themes.
colors:
  charcoal: "#0D1012"
  dark-surface: "#15191D"
  dark-elevated: "#1B2127"
  dark-input: "#111518"
  dark-primary-text: "#F1F4F6"
  dark-secondary-text: "#9AA5AF"
  dark-muted-text: "#6C7782"
  dark-green: "#26C281"
  dark-ochre: "#E09F3E"
  dark-carmine: "#E05252"
  paper: "#F3EFE6"
  paper-surface: "#FAF7F0"
  paper-elevated: "#EFECE4"
  paper-input: "#F6F2E8"
  graphite: "#1F1E1B"
  graphite-secondary: "#5C5852"
  graphite-muted: "#7C766D"
  pencil-green: "#3F6E52"
  pencil-ochre: "#C47626"
  pencil-carmine: "#C8524B"
typography:
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 1.2
  numeric:
    fontFamily: "JetBrains Mono, ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 400
rounded:
  sm: "12px"
  card: "16px"
spacing:
  content-inline: "14px"
  card: "14px"
components:
  app-header:
    height: "56px"
  tab-bar:
    height: "64px"
---
# Design System: Художник — Рынок Нарисован

## Overview
**Creative North Star: «Рынок в полях блокнота трейдера»**

The interface pairs a compact market tool with the tactile visual language of a trader's sketchbook. Its default «Карандашная» theme uses warm paper, graphite outlines and restrained pencil accents; «Тёмная» retains the same information hierarchy on layered charcoal surfaces. The north-star phrasing is a descriptive label derived from the established product name and stylesheet, not a newly approved campaign.

The app is designed for one-handed mobile use in Telegram. The three destinations remain stable and ordered: «Главная», «Дневник», «Радар». Financial figures use a dedicated monospace stack and tabular numerals to support scanning.

**Key Characteristics:** warm paper and graphite; layered dark surfaces; compact, data-oriented mobile layout; restrained green, ochre and carmine status colors.

## Colors
Two theme palettes are defined in the linked files under `webapp/css/`. Text and semantic colors are documented as declared tokens; color contrast has not yet been measured for every foreground/background pairing.

### Primary
- **Graphite / Dark charcoal** (#0D1012): dark-theme app background and text color counterpart.
- **Paper** (#F3EFE6): pencil-theme app background.
- **Graphite ink** (#1F1E1B): primary text on paper.

### Secondary
- **Surface charcoal** (#15191D) and **elevated charcoal** (#1B2127): dark-theme surface hierarchy.
- **Paper surface** (#FAF7F0) and **paper elevation** (#EFECE4): pencil-theme cards and raised surfaces.
- **Input charcoal** (#111518) and **paper input** (#F6F2E8): input surfaces.

### Tertiary
- **Market green** (#26C281 dark / #3F6E52 pencil): positive state.
- **Pencil ochre** (#E09F3E dark / #C47626 pencil): primary accent and attention.
- **Carmine** (#E05252 dark / #C8524B pencil): negative or error state.

### Neutral
- Dark text: primary #F1F4F6, secondary #9AA5AF, muted #6C7782.
- Pencil text: primary #1F1E1B, secondary #5C5852, muted #7C766D.
- Borders are translucent white/graphite in dark/pencil themes respectively; use the existing border tokens.

## Typography
**Display / Body / Label-Mono Fonts:** Inter with system sans-serif fallbacks for UI; JetBrains Mono with system monospace fallbacks for figures. Numeric elements use `font-variant-numeric: tabular-nums`.

### Hierarchy
- **Body** (400, 14px, 1.45): default UI copy.
- **Labels** (500, commonly 10–12px): compact navigation, metadata and table headings.
- **Numeric** (400, commonly 12px): prices and data labels use the mono stack and tabular numerals.
- **Headings** use component-specific sizes (observed 15–26px); do not infer a single global display scale.

## Layout
Mobile-first single-column application. Main content uses 14px inline gutters and leaves space for a 64px tab bar plus safe-area inset. Header is 56px. Journal tables use horizontal scrolling; radar filter strips may scroll horizontally. CSS includes wider-layout rules at 480px, 520px and 580px; the primary use range is 360–414px. Preserve the Telegram viewport-height variable and keyboard-specific layout behavior.

## Elevation & Depth
Cards use tonal surfaces, borders and shadows; the dark base card shadow is `0 8px 24px rgba(0, 0, 0, 0.28)`. Pencil surfaces add crisp graphite outlines and subtle paper texture. Keep shadows subordinate to data readability.

## Shapes
Cards use 16px radius; smaller controls commonly use 9–12px, with pill radii for status chips. Borders range from subtle hairlines to stronger graphite outlines in pencil mode. Preserve existing shapes where the theme-specific overrides differ.

## Components
- **Navigation:** fixed three-tab order «Главная · Дневник · Радар»; 64px tab bar, compact 11px labels, active state indicated by color and a visual indicator.
- **Cards:** 14px padding, 16px radius and theme-specific tonal surface; some signature cards use a stronger border or sketch treatment.
- **Buttons and chips:** compact controls with 9–12px radii or pill shapes, using primary ochre, graphite, and semantic status tokens according to the existing CSS.
- **Modal sheets:** bottom-sheet pattern with a 520px responsive breakpoint and theme-specific sheet surface.

## Do's and Don'ts
### Do:
- **Do** preserve the required pencil (`data-theme="pencil"`) and dark themes.
- **Do** keep the exact three tabs in the order «Главная», «Дневник», «Радар».
- **Do** retain Inter UI, JetBrains Mono numeric styling, and tabular figures where already applied.
- **Do** preserve all existing behavior and selectors while making presentation changes.
### Don't:
- **Don't** rename or remove working `id` or `data-*` attributes.
- **Don't** weaken keyboard, access-lock, viewport-height or overscroll protections.
- **Don't** configure Impeccable live mode in a way that bypasses Content Security Policy.
