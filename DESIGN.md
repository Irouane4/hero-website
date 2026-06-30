---
name: HydroLogic Industrial
colors:
  surface: '#f7fafc'
  surface-dim: '#d7dadc'
  surface-bright: '#f7fafc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f6'
  surface-container: '#ebeef0'
  surface-container-high: '#e5e9eb'
  surface-container-highest: '#e0e3e5'
  on-surface: '#181c1e'
  on-surface-variant: '#45464f'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f3'
  outline: '#767680'
  outline-variant: '#c6c6d0'
  surface-tint: '#505c8b'
  primary: '#00092e'
  on-primary: '#ffffff'
  primary-container: '#12204b'
  on-primary-container: '#7c88b9'
  inverse-primary: '#b8c4f9'
  secondary: '#00629f'
  on-secondary: '#ffffff'
  secondary-container: '#70b8ff'
  on-secondary-container: '#004877'
  tertiary: '#041100'
  on-tertiary: '#ffffff'
  tertiary-container: '#0f2900'
  on-tertiary-container: '#4d9c00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b8c4f9'
  on-primary-fixed: '#091843'
  on-primary-fixed-variant: '#384571'
  secondary-fixed: '#d0e4ff'
  secondary-fixed-dim: '#9bcbff'
  on-secondary-fixed: '#001d34'
  on-secondary-fixed-variant: '#004a79'
  tertiary-fixed: '#a0f960'
  tertiary-fixed-dim: '#86dc47'
  on-tertiary-fixed: '#0b2000'
  on-tertiary-fixed-variant: '#255100'
  background: '#f7fafc'
  on-background: '#181c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin: 48px
  container-max: 1440px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is engineered to bridge the gap between heavy infrastructure and ecological stewardship. The brand personality is authoritative, technical, and regenerative. It avoids the fluff of typical "green" branding in favor of a precision-engineered aesthetic that signals reliability to municipal and industrial stakeholders.

The visual style is **Corporate Modern** with **Technical Minimalism**. It utilizes high-contrast structural elements to represent industrial strength, balanced by fluid transitions and clear data density to represent smart technology. The interface should feel like a high-end control room: calm, intentional, and undeniably professional. We prioritize legibility and rapid data scanning, ensuring that the "smart" aspect of stormwater management is reflected through systematic layouts and sophisticated color application.

## Colors

The palette is anchored by **Deep Navy (#12204B)**, representing the stability of civil engineering and the depth of water bodies. This is our primary structural color. **Hydro Blue (#1C74B6)** serves as the active brand color, used for primary actions and technical highlights.

To reflect the ecological mission, **Vibrant Leaf (#81D742)** is used sparingly as a tertiary accent to denote sustainability, health, and positive "system-go" statuses. The background infrastructure utilizes **Cool Slate (#F2F5F7)** to provide a clean, non-distracting canvas that reduces eye strain during long-term monitoring. White (#FFFFFF) is reserved for elevated surface cards to create a clear visual hierarchy.

## Typography

This design system employs a dual-typeface strategy to signal both innovation and utility. **Space Grotesk** (serving as a contemporary alternative to Exo's geometric technicality) is used for headlines. Its rhythmic, almost mechanical letterforms echo the precision of engineering schematics.

**Inter** is used for all functional text, data displays, and body copy. Chosen for its exceptional legibility in dashboard environments, Inter provides a systematic, neutral tone that balances the more expressive headlines. Label styles utilize uppercase transformations and increased letter spacing to differentiate metadata from actionable content.

## Layout & Spacing

The layout follows a **Fixed-Width Grid** for primary content containers, ensuring that complex data visualizations remain consistent across devices. We utilize a 12-column grid system with 24px gutters.

The spacing rhythm is strictly based on a 4px baseline unit. This "Industrial Grid" approach ensures that every element feels locked into place, echoing the structural integrity of physical infrastructure. Large 48px margins on the screen edges provide necessary "breathing room" to keep the technical density from feeling overwhelming. Horizontal spacing is generous to facilitate easy reading of sensor data rows.

## Elevation & Depth

To maintain an industrial feel, the design system avoids heavy shadows, opting instead for **Tonal Layering** and **Low-Contrast Outlines**. Depth is communicated through color-value shifts rather than physical metaphors.

1.  **Level 0 (Floor):** Cool Slate (#F2F5F7) for the main application background.
2.  **Level 1 (Surface):** White (#FFFFFF) for primary content cards, featuring a subtle 1px border in a slightly darker gray.
3.  **Level 2 (Interaction):** Very soft, diffused ambient shadows (4% opacity Navy) are used only for floating elements like dropdowns or active modals to separate them from the grid.

Backdrop blurs are used in navigation headers to provide a "fluid" glassmorphism effect, subtly reminding the user of the aquatic nature of the industry while maintaining high-tech sophistication.

## Shapes

The shape language is **Soft (0.25rem)**. We deliberately avoid fully rounded "pill" shapes for buttons and containers to maintain a serious, industrial tone. Sharp corners are avoided to ensure the UI feels modern and accessible, but the 4px radius (0.25rem) keeps the profile crisp and technical.

Icons should follow a medium-stroke weight (2px) with slight rounding on terminals, matching the corner radius of our buttons and input fields for a cohesive visual language.

## Components

### Buttons
Primary buttons use the Hydro Blue (#1C74B6) with white text. Secondary buttons use the Navy (#12204B) outline. For sustainability-focused actions, a tertiary button using Leaf Green (#81D742) is permitted. Button shapes must remain "Soft" (4px radius).

### Input Fields & Selectors
Inputs use the White (#FFFFFF) surface with a subtle slate border. Focus states are indicated by a 2px Hydro Blue stroke. Labels are always positioned above the field in the `label-sm` style for clarity.

### Data Cards
The core component of this system. Cards have white backgrounds, a 4px corner radius, and use `headline-md` for titles. They should feature "Status Indicators" in the top right corner—a small colored dot (Leaf Green for optimal, Orange for warning, Red for critical) to provide instant system health feedback.

### Chips & Badges
Used for sensor tags and status filtering. These should be rectangular with a 2px radius and use low-saturation background tints of the primary colors to keep them subordinate to main actions.

### Technical Elements
Include "Sparklines" within data cards to show 24-hour water level trends and "Metric Clusters" which group 3-4 related sensor readings into a single visual block using the `label-md` and `headline-lg` typography.