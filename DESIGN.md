---
name: Artisanal Taproom & Bakery
colors:
  surface: '#fff8f8'
  surface-dim: '#e1d8d9'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf1f2'
  surface-container: '#f5eced'
  surface-container-high: '#efe6e7'
  surface-container-highest: '#e9e0e1'
  on-surface: '#1e1b1c'
  on-surface-variant: '#4d444b'
  inverse-surface: '#342f30'
  inverse-on-surface: '#f8eeef'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#22221e'
  on-tertiary: '#ffffff'
  tertiary-container: '#383733'
  on-tertiary-container: '#a2a09b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#e6e2dc'
  tertiary-fixed-dim: '#c9c6c0'
  on-tertiary-fixed: '#1c1c18'
  on-tertiary-fixed-variant: '#484743'
  background: '#fff8f8'
  on-background: '#1e1b1c'
  surface-variant: '#e9e0e1'
  surface-cream: '#FAF6F0'
  deep-fig: '#4A2C4D'
  amber-glow: '#D9A441'
  ink-black: '#221E1F'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  body-lg:
    fontFamily: Source Sans 3
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
  price-tag:
    fontFamily: Playfair Display
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-margin-mobile: 20px
  container-margin-desktop: 40px
  gutter: 24px
  section-gap: 64px
---

## Brand & Style

The design system embodies a **Sophisticated Gastropub** aesthetic, blending the communal warmth of a neighborhood bakery with the refined edge of a craft taproom. It targets a discerning local audience—commuters looking for a morning pastry and beer enthusiasts seeking a quiet evening pint.

The style is **Modern-Organic Minimalism**. It avoids the sterility of modern SaaS design in favor of a "human-touched" feel. Key visual hallmarks include:
- **Rich, tactile color blocks:** Using the deep fig purple as a grounding force rather than an accent.
- **Typographic character:** Leveraging high-contrast serifs to evoke the heritage of traditional print menus.
- **Editorial spacing:** Generous negative space that makes the content feel curated and unhurried.
- **Purposeful "Imperfections":** Subtle use of texture or slightly heavier borders that suggest hand-crafted quality.

The emotional response should be one of "effortless quality"—reliable, grounded, and welcoming, without being overly decorative.

## Colors

The palette is driven by high-contrast, natural tones that mimic the ingredients of the business: roasted malt, rich figs, and golden grains.

- **Primary (Deep Fig):** Used for primary UI actions, navigation backgrounds, and high-impact headlines. It provides a sense of depth and luxury.
- **Secondary (Warm Amber):** Reserved strictly for "flavors"—status indicators, dietary markers (V/VG/GF), and subtle decorative accents. It should never be used for long-form text.
- **Tertiary (Warm Off-White):** This is the foundation. It serves as the global background color, providing a softer, more inviting alternative to pure white.
- **Neutral (Near-Black):** Used for all body copy and structural elements like dividers and borders to ensure maximum legibility and a classic "printed menu" feel.

## Typography

The typography strategy relies on the tension between the elegant, high-contrast **Playfair Display** and the utilitarian, clean **Source Sans 3**.

- **Headlines:** Use Playfair Display for all headings. It carries the "character" requested, feeling both academic and artisanal.
- **Body:** Source Sans 3 is used for all descriptive text and menu items. Its high legibility ensures that "plainspoken" voice is clearly communicated.
- **Utility & Data:** **JetBrains Mono** is introduced for meta-data like dietary markers, timestamps, and address details. This adds a "dry-humoured" and technical precision to the "Poured/Roasted" ethos.
- **Scale:** On mobile, headlines should slightly reduce in size but increase in weight to maintain visual impact without breaking words awkwardly.

## Layout & Spacing

This design system uses a **Fluid-Fixed Hybrid** model. While the layout is mobile-first and primarily single-column, desktop views utilize a centered max-width container (1100px) to maintain focus.

- **The Column Rule:** On mobile, everything lives in a single, generous column. On desktop, content never exceeds two columns (specifically for Menu and About pages) to mimic the feel of a physical hand-held menu.
- **Rhythm:** A 4px baseline grid governs all spacing.
- **The "Breathe" Rule:** Vertical spacing between sections is intentionally large (64px+) to prevent the mobile experience from feeling cluttered and to allow the "Warm Off-White" background to act as a visual palate cleanser.
- **Breakpoints:**
  - Mobile: < 768px (Single column, 20px margins)
  - Desktop: 768px+ (Max 2-column, 40px margins)

## Elevation & Depth

To maintain the "Modern-Organic" feel, this design system avoids heavy shadows and synthetic blurs.

- **Tonal Layering:** Hierarchy is created through color blocks. For example, the footer and navigation use **Deep Fig** to "sandwich" the **Warm Off-White** content area.
- **Low-Contrast Outlines:** Instead of shadows, cards and menu sections are defined by 1px solid borders in **Near-Black** with very low opacity (10-15%) or subtle "Ink-Black" dividers.
- **Interactive Depth:** Buttons use a solid "block-shadow" approach (a 2px offset solid border) rather than a soft shadow to feel more tactile and graphic.
- **Photography:** Images are treated as windows into the space—full-bleed or contained within high-contrast frames with no rounding, emphasizing the architectural nature of the shop.

## Shapes

The shape language is **Soft (0.25rem)**. While the overall design leans toward a structured, grid-based look, the slight rounding on buttons and image containers prevents the interface from feeling "brutal" or overly corporate. 

- **Primary Buttons:** Subtle rounding (4px) to suggest a human, approachable touch.
- **Menu Chips:** Used for dietary markers (V, VG, GF), these are fully rounded (pill-shaped) to distinguish them from functional UI elements.
- **Dividers:** Use thin (1px) horizontal lines to separate menu categories, keeping the layout airy.

## Components

- **Primary Buttons:** Solid **Deep Fig** background with **Warm Off-White** text. High-contrast, no shadow, 4px corner radius.
- **Secondary Links:** Text-only, underlined in **Near-Black**, with a hover state that shifts the underline to **Warm Amber**.
- **Menu Items:** Name and price on a single line with a dotted leader or simple spacing. Dietary markers (V, VG, GF) appear as small, **Warm Amber** pill-shaped tags to the right of the item name.
- **Catering Cards:** Large, high-contrast blocks with a 1px **Near-Black** border. The price is displayed in **Playfair Display** (price-tag style) to denote value.
- **Input Fields (Contact):** Minimalist design—bottom border only (1px Near-Black) to maintain the "etched" look.
- **Navigation:** A sticky top bar in **Deep Fig** with the logo centered. Mobile navigation uses a simple text-based list (no icons) to stay "plainspoken."
- **Opening Hours Table:** Monospaced (JetBrains Mono) for numerical data to ensure perfect alignment and readability at a glance.