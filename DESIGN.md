---
name: Livestock Management Pro
colors:
  surface: '#f3faff'
  surface-dim: '#c7dde9'
  surface-bright: '#f3faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e6f6ff'
  surface-container: '#dbf1fe'
  surface-container-high: '#d5ecf8'
  surface-container-highest: '#cfe6f2'
  on-surface: '#071e27'
  on-surface-variant: '#43493e'
  inverse-surface: '#1e333c'
  inverse-on-surface: '#dff4ff'
  outline: '#73796d'
  outline-variant: '#c3c8bb'
  surface-tint: '#446733'
  primary: '#173809'
  on-primary: '#ffffff'
  primary-container: '#2d4f1e'
  on-primary-container: '#98c083'
  inverse-primary: '#a9d293'
  secondary: '#79564b'
  on-secondary: '#ffffff'
  secondary-container: '#fed0c1'
  on-secondary-container: '#79574c'
  tertiary: '#2f3300'
  on-tertiary: '#ffffff'
  tertiary-container: '#454b00'
  on-tertiary-container: '#b3bc63'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c5efad'
  primary-fixed-dim: '#a9d293'
  on-primary-fixed: '#062100'
  on-primary-fixed-variant: '#2d4f1e'
  secondary-fixed: '#ffdbcf'
  secondary-fixed-dim: '#e9bdae'
  on-secondary-fixed: '#2d150d'
  on-secondary-fixed-variant: '#5e3f35'
  tertiary-fixed: '#e1e98b'
  tertiary-fixed-dim: '#c4cd72'
  on-tertiary-fixed: '#1a1d00'
  on-tertiary-fixed-variant: '#444b00'
  background: '#f3faff'
  on-background: '#071e27'
  surface-variant: '#cfe6f2'
typography:
  display-lg:
    fontFamily: Public Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Public Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Public Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-en:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.1'
  label-es:
    fontFamily: Public Sans
    fontSize: 11px
    fontWeight: '400'
    lineHeight: '1.1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-padding: 24px
  gutter: 16px
  card-gap: 20px
  table-cell-padding: 12px 16px
---

## Brand & Style

This design system is built on the pillars of reliability, precision, and terrestrial grounding. It bridges the gap between traditional agricultural practices and modern data-driven management. The visual language conveys a "Farm-to-Data" philosophy, ensuring that users—from field hands to enterprise analysts—feel a sense of stability and professional oversight.

The chosen style is **Corporate / Modern** with a focus on functional minimalism. It prioritizes clarity over flourish, utilizing a structured layout that accommodates dense data without overwhelming the user. The aesthetic is clean and institutional, ensuring that critical information regarding animal health and inventory is never obscured by decorative elements.

## Colors

The palette is derived from the natural environment of the livestock industry. 

- **Primary (Forest Green):** Represents growth and vitality; used for primary actions and brand presence.
- **Secondary (Earth Brown):** Provides a grounded, stable foundation for secondary navigation and headers.
- **Tertiary (Sage):** Used for accents, informational badges, or subtle highlights.
- **Neutrals:** A range of cool grays and crisp whites ensure the interface remains "clean" and highly readable under various lighting conditions (e.g., outdoor tablets).

Semantic colors (Success, Warning, Danger) are strictly reserved for livestock health status and system alerts to ensure immediate cognitive recognition.

## Typography

This design system utilizes **Public Sans**, a highly legible, neutral, and institutional sans-serif. It is designed to perform exceptionally well in data-heavy environments such as inventory spreadsheets and health logs.

**Bilingual Strategy:**
A unique typographical hierarchy is established for bilingual support. 
- **English Labels:** Rendered in `label-en` (Bold, Uppercase) to serve as the primary structural anchor.
- **Spanish Labels:** Rendered in `label-es` (Regular, Italic) immediately below or beside the English text in a slightly muted color. This ensures that multi-lingual teams can navigate the same interface without visual clutter or confusion.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop (1280px max-width) and transitions to a fluid model on mobile devices to accommodate field use.

- **Grid:** A 12-column system with 16px gutters provides the structure for the card-based interface.
- **Rhythm:** An 8px linear scale governs all padding and margin decisions.
- **Density:** To handle large quantities of livestock data, a "High Density" table view is supported, reducing cell padding to 8px to maximize information density without sacrificing touch targets.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. This maintains a clean, professional look that performs well on screens with varying brightness.

- **Level 0 (Base):** The main background uses a very light parchment tint (`#FDFDFB`).
- **Level 1 (Cards/Tables):** Pure white surfaces with a 1px solid border (`#E0E0E0`).
- **Interactive State:** When a card is hovered or selected, a soft, ambient shadow (8px blur, 4% opacity) is applied to indicate lift.
- **Dividers:** Used sparingly within cards to separate data groups, utilizing a faint 1px line.

## Shapes

The design system adopts a **Soft** shape language. 

- **Components:** Standard buttons, input fields, and small cards use a 0.25rem (4px) corner radius. This provides a precision-engineered feel that is approachable but not overly "playful."
- **Containers:** Larger dashboard sections and primary cards use a 0.5rem (8px) radius.
- **Data Indicators:** Status indicators and tags use a full pill-shape (circular ends) to distinguish them from interactive buttons.

## Components

### Cards
Cards are the primary container for animal profiles and herd summaries. They must feature a header section with a minimalist icon representing the livestock type (Bovine, Porcine, etc.) and a clear identification number.

### Data Tables
Tables are designed for high readability. They include:
- Zebra striping (faint gray) for row tracking.
- Sticky headers for long inventory lists.
- Inline status chips for health (e.g., "Vaccinated," "Quarantine").

### Bilingual Labels
Every input field and table header must display both English and Spanish. The English term sits on top; the Spanish translation sits directly beneath in a secondary neutral color.

### Buttons
- **Primary:** Solid Forest Green with white text.
- **Secondary:** Earth Brown outline with Earth Brown text.
- **Tertiary:** Clean gray for "Cancel" or "Back" actions.

### Icons
Icons must be modern and minimalist. Use single-weight 2px strokes. Avoid complex illustrations. Focus on agricultural metaphors: ear tags, silhouettes of livestock, medical crosses, and geographic location pins.

### Input Fields
Fields should have a distinct focus state using the primary green. Placeholder text should be used sparingly, relying instead on the persistent bilingual labels.