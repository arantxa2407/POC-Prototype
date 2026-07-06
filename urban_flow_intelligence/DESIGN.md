---
name: Urban Flow Intelligence
colors:
  surface: '#13121b'
  surface-dim: '#13121b'
  surface-bright: '#393842'
  surface-container-lowest: '#0e0d16'
  surface-container-low: '#1b1b24'
  surface-container: '#1f1f28'
  surface-container-high: '#2a2933'
  surface-container-highest: '#35343e'
  on-surface: '#e4e1ee'
  on-surface-variant: '#c7c4d8'
  inverse-surface: '#e4e1ee'
  inverse-on-surface: '#302f39'
  outline: '#918fa1'
  outline-variant: '#464555'
  surface-tint: '#c3c0ff'
  primary: '#c3c0ff'
  on-primary: '#1d00a5'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#4d44e3'
  secondary: '#89ceff'
  on-secondary: '#00344d'
  secondary-container: '#00a2e6'
  on-secondary-container: '#00344e'
  tertiary: '#ffb695'
  on-tertiary: '#571f00'
  tertiary-container: '#a44100'
  on-tertiary-container: '#ffd2be'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#c9e6ff'
  secondary-fixed-dim: '#89ceff'
  on-secondary-fixed: '#001e2f'
  on-secondary-fixed-variant: '#004c6e'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb695'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7b2f00'
  background: '#13121b'
  on-background: '#e4e1ee'
  surface-variant: '#35343e'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.01em
  mono-label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  container-max: 1440px
---

## Brand & Style

This design system is engineered for the high-stakes environment of a Smart City control center. It balances the high-density information requirements of observability platforms like Datadog with the refined, focused user experience of modern developer tools like Linear. 

The aesthetic is **Corporate Modern with Technical Precision**. It prioritizes clarity, rapid scanability, and professional reliability. The interface uses a systematic layout to manage complex real-time data streams from Barcelona's traffic infrastructure, ensuring that operators can distinguish between "system noise" and "critical incidents" at a glance. The emotional response is one of calm control, authoritative data visualization, and technological sophistication.

## Colors

The palette is anchored by a professional **Slate Blue** primary, which provides a neutral yet distinct brand presence. The system utilizes a dark-first approach (though fully supporting light mode) to reduce eye strain in control center environments.

- **Primary:** Slate Blue (#4F46E5) for primary actions and active states.
- **Surface Palette:** Employs the Slate/Zinc scale. In dark mode, surfaces utilize deep charcoal tones (#0F172A) to provide depth, while light mode uses clean, high-contrast whites and light grays (#F8FAFC).
- **Semantic Status:** These are the most critical colors in the system. They are never used for decoration and are reserved strictly for system health indicators.
- **Accessibility:** All text/background combinations are audited to ensure a minimum 4.5:1 contrast ratio (WCAG AA), particularly for status indicators.

## Typography

**Inter** is utilized across all levels to ensure maximum legibility and a systematic, neutral feel. 

For data-heavy tables and traffic coordinates, the `mono-label` style utilizes Inter’s tabular lining features to ensure numbers align vertically, facilitating easier comparison of traffic counts and timestamps. Headlines use tighter letter spacing and heavier weights to create a strong visual hierarchy, while labels are optimized for small-scale readability on status badges and tooltips.

## Layout & Spacing

The system employs a **12-column fluid grid** for dashboard views, transitioning to a focused single-column or sidebar layout for detailed node analysis.

- **Rhythm:** A 4px baseline grid governs all padding and margins (4, 8, 12, 16, 24, 32, 48, 64).
- **Density:** Despite the enterprise nature, we use "Large Spacing" (24px+ gutters) between major card components to prevent cognitive overload.
- **Breakpoints:**
    - **Desktop (1280px+):** 12 columns, 32px margins.
    - **Tablet (768px - 1279px):** 6 columns, 24px margins.
    - **Mobile (< 767px):** 2 columns or stacked, 16px margins.

## Elevation & Depth

This design system uses **Tonal Layers** combined with **Glassmorphism** for temporary surfaces.

1.  **Background (Level 0):** The primary canvas color.
2.  **Surface (Level 1):** Main dashboard cards. Use a subtle 1px border (20% opacity of the primary text color) instead of heavy shadows to define edges.
3.  **Raised (Level 2):** Hover states and active selections. Subtle ambient shadow (12% opacity, 8px blur, 4px Y-offset).
4.  **Overlay (Level 3):** Modals and Tooltips. These utilize a **Backdrop Blur (12px)** and 80% surface opacity to create a "glass" effect, allowing the operator to maintain spatial awareness of the data underneath while focusing on the detail.

## Shapes

The shape language is modern and approachable without being "playful." 

- **Standard Cards:** 12px (`rounded-lg`) corner radius for a refined, modern software look.
- **Interactive Elements:** Buttons and Input fields use 8px (`rounded-md`) to appear more precise and "clickable."
- **Status Indicators:** Small dots use full rounding (pill), while status tags use a 4px radius to feel more structured and official.

## Components

- **Buttons:** Primary buttons use a solid Slate Blue background. Secondary buttons use a subtle ghost style with a 1px border. All interaction states (hover/active) should have a 150ms ease-in-out transition.
- **KPI Cards:** Feature a subtle top-to-bottom gradient (Primary Color at 5% opacity to 0%) to draw the eye to the metric. 
- **Status Badges:** Use a "Soft" style—a low-opacity background of the status color (e.g., 10% Emerald) with high-contrast text and a leading 6px "dot" to indicate status.
- **Input Fields:** Dark mode inputs use a subtle inset shadow to appear recessed; focus states use a 2px Primary Slate Blue outer ring.
- **Data Tables:** Row hover states use a 5% primary color tint. Use clean line icons (20px) for actions like "View Node" or "Edit Schedule."
- **Traffic Light Indicators:** A custom component representing the physical hardware. Uses semi-flat icons with high-glow "on" states to mimic real-world luminosity.