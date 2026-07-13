---
name: Vibrant Cravings
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#5b403f'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#8f6f6e'
  outline-variant: '#e4bebc'
  surface-tint: '#bb162c'
  primary: '#b7122a'
  on-primary: '#ffffff'
  primary-container: '#db313f'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb3b1'
  secondary: '#7c5800'
  on-secondary: '#ffffff'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#954500'
  on-tertiary: '#ffffff'
  tertiary-container: '#bb5800'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3b1'
  on-primary-fixed: '#410007'
  on-primary-fixed-variant: '#92001c'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#ffdbc8'
  tertiary-fixed-dim: '#ffb68b'
  on-tertiary-fixed: '#321200'
  on-tertiary-fixed-variant: '#753400'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  price-display:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '800'
    lineHeight: 22px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 20px
  container-max: 1200px
---

## Brand & Style

The brand personality is energetic, appetizing, and approachable, designed to trigger an immediate sensory response to high-quality snacks. The target audience includes urban professionals and families looking for a premium yet quick dining experience. 

The design style is a blend of **Modern Minimalism** and **Tactile Pop**. It uses vast amounts of whitespace to let high-resolution food photography take center stage, while employing bold, high-contrast colors for interactive elements. The interface feels "plump" and friendly through the use of oversized rounded corners and soft shadows, creating an inviting digital environment that feels as fresh as the food served.

## Colors

This color palette is engineered to stimulate appetite and convey speed. 
- **Primary Red (#E23744):** Used for critical actions, price points, and brand accents. It provides the "heat" and urgency typical of snack bar environments.
- **Secondary Yellow/Orange (#FFB800):** Used for highlights, ratings, and dietary tags (e.g., "Best Seller"). It adds warmth and friendliness.
- **Backgrounds:** A crisp Off-White (#FAFAFA) keeps the interface feeling clean and sanitary, while pure White (#FFFFFF) is reserved for interactive "Surface" cards to create subtle depth.
- **Text:** Deep Charcoal (#1A1A1A) ensures high legibility without the harshness of pure black.

## Typography

The design system utilizes **Plus Jakarta Sans** across all levels to maintain a soft, rounded, and modern aesthetic. 

- **Headlines:** Use heavy weights (700-800) with tight letter-spacing to create a "bold" impact, mirroring the substantial nature of the snacks.
- **Body Text:** Kept clean and airy to ensure descriptions are easy to scan.
- **Price Display:** A specialized role for prices using the primary red and maximum font weight to ensure the value proposition is never missed.
- **Mobile scaling:** `headline-xl` should scale down to `32px` on mobile devices to prevent excessive line-breaking.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a 12-column structure for desktop and a 2-column or 1-column stack for mobile. 

- **Safe Areas:** Maintain a minimum 20px margin on mobile to ensure content doesn't bleed into screen edges.
- **Rhythm:** A 4px/8px baseline grid is used. Sections (like "Burgers" vs "Sides") should be separated by `lg` (40px) spacing.
- **Image Ratios:** Food photography should consistently use a 4:3 or 1:1 aspect ratio to maintain a structured gallery feel.
- **Padding:** Use generous internal padding (`md` - 24px) within cards to create the "premium" airy feel requested.

## Elevation & Depth

To achieve the "Modern" and "Appetizing" look, this design system uses **Tonal Layers** combined with **Soft Ambient Shadows**.

- **Level 0 (Background):** #FAFAFA.
- **Level 1 (Cards/Surfaces):** #FFFFFF with a very soft, diffused shadow (Offset: 0, 8px; Blur: 24px; Color: rgba(26, 26, 26, 0.06)).
- **Level 2 (Active/Hover):** When a user interacts with a menu item, the shadow deepens and the card shifts up slightly (2px) to provide tactile feedback.
- **Overlays:** Modals for item customization use a 40% opacity backdrop blur (Glassmorphism) to keep the context of the menu visible while focusing on the selection.

## Shapes

The shape language is defined by the **2xl (1.5rem / 24px)** radius. This extremely rounded aesthetic removes visual tension and makes the UI feel "soft" and approachable.

- **Primary Cards:** 24px corner radius.
- **Buttons:** Fully pill-shaped (999px) to contrast against the rectangular cards.
- **Input Fields:** 16px radius (slightly less than cards to maintain structural integrity).
- **Images:** Must inherit the 24px radius or be displayed as perfect circles for "Quick-Add" categories.

## Components

- **Buttons:** Primary buttons are pill-shaped, using the #E23744 background with white text. They should have a subtle "bounce" animation on press.
- **Food Cards:** Must feature a top-aligned image, followed by the title (`headline-sm`), a brief description (`body-md`), and a footer containing the `price-display` and a "+" add button.
- **Chips/Badges:** Use the secondary yellow (#FFB800) with dark text for "New," "Spicy," or "Vegetarian" indicators. These should have an 8px radius.
- **Quantity Selector:** A rounded horizontal bar with a minus/plus icon and the number in the center, using a light grey background to distinguish it from the primary action.
- **Category Navigation:** A horizontal scrolling list of circular icons with labels underneath, appearing at the top of the menu for quick filtering.
- **Input Fields:** Thick 2px borders in a light neutral color, which turn Primary Red when focused.