---
name: Heritage Modernity
colors:
  surface: '#fdf9f4'
  surface-dim: '#ddd9d5'
  surface-bright: '#fdf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ee'
  surface-container: '#f1ede8'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e6e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#444748'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0eb'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#a13c3f'
  on-secondary: '#ffffff'
  secondary-container: '#ff8484'
  on-secondary-container: '#751c22'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#261900'
  on-tertiary-container: '#a17f3b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdad8'
  secondary-fixed-dim: '#ffb3b1'
  on-secondary-fixed: '#410007'
  on-secondary-fixed-variant: '#82252a'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#fdf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e6e2dd'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max-width: 1440px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
  section-gap: 120px
---

## Brand & Style

This design system embodies the intersection of ancestral Punjabi craftsmanship and global luxury fashion. It is designed to evoke a sense of "cultural pride without borders"—appealing to an audience that values artisanal depth as much as contemporary minimalism. 

The visual style is **Cinematic Luxury**. It leverages a high-fashion editorial approach characterized by:
- **Rich Minimalism:** Large, immersive photography paired with disciplined, sparse UI elements.
- **Modern Heritage:** A fusion of classical high-contrast typography and sleek, functional layouts.
- **Tactile Digitality:** Using subtle glassmorphism and soft shadows to give digital surfaces the weight and texture of premium physical packaging.
- **Stately Motion:** Transitions should be slow, easing in and out with a "weighted" feel, mimicking the drape of heavy silk or the slow reveal of a gallery exhibition.

## Colors

The palette is rooted in the earthy and royal tones of the Punjab region, refined for a global luxury market.

- **Primary (Deep Black):** Used for primary text, borders, and high-impact structural elements to provide a sharp, modern contrast.
- **Secondary (Royal Maroon):** An accent of heritage and passion. Used sparingly for interactive highlights, specialized collections, or call-to-actions that require emotional resonance.
- **Tertiary (Muted Gold):** Reserved for luxury indicators, small icons, or "Seal of Quality" elements. It should never be used for large backgrounds to maintain its status as a precious metal accent.
- **Neutral (Warm Ivory):** The canvas of the design system. This replaces stark white to provide a warmer, more organic, and premium feel.
- **Accent (Earthy Beige):** Used for secondary containers, disabled states, or subtle section dividers to maintain a low-contrast, calming flow.

## Typography

Typography in this design system is the primary driver of the "Editorial" feel. 

**Playfair Display** provides the high-contrast serif look typical of premium fashion publications. It should be used for all storytelling elements, product titles, and major section headings. Tighten the letter spacing on larger display sizes to increase the "couture" aesthetic.

**Hanken Grotesk** serves as the utilitarian counterpart. It is highly legible, modern, and spacious. Use it for descriptions, navigation, and technical specifications. For labels and buttons, use the `label-sm` style with wide letter spacing and uppercase styling to evoke a contemporary streetwear vibe.

## Layout & Spacing

This design system utilizes a **Fixed Grid** philosophy to maintain the "framed" look of a luxury catalog.

- **Desktop:** 12-column grid with a maximum width of 1440px. Large margins (80px+) are essential to create the "Generous Whitespace" that signals premium positioning.
- **Section Gaps:** Use significant vertical padding (120px+) between major home page sections to allow the content to "breathe" and the user to focus on one piece of the narrative at a time.
- **Asymmetry:** Occasionally break the grid with large image placements or offset text blocks to mimic the layout of a physical high-end coffee table book.
- **Reflow:** On mobile, collapse to a single column with 20px margins, prioritizing high-resolution vertical imagery.

## Elevation & Depth

To balance "Minimalism" with "Richness," this design system employs a layered approach to depth:

1.  **Background (Level 0):** Solid Warm Ivory (#F9F5F0).
2.  **Glassmorphism (Level 1):** Floating navigation bars and modal overlays use a semi-transparent Ivory backdrop (80% opacity) with a high-intensity backdrop blur (20px). This creates a "frosted glass" effect that feels ethereal.
3.  **Soft Ambient Shadows:** For product cards and elevated containers, use extremely soft, diffuse shadows tinted with the primary color (#1A1A1A at 4% opacity). The shadow should have a wide spread and minimal offset to feel natural rather than digital.
4.  **Tonal Borders:** Instead of shadows, prefer 1px solid borders in Earthy Beige (#D9C5B2) for structural elements like input fields or list dividers to maintain a clean, architectural look.

## Shapes

The shape language is "Softly Architectural." 

- **Primary Roundedness:** 0.5rem (8px). This is applied to buttons, input fields, and smaller UI cards. It is enough to feel modern and friendly but sharp enough to remain sophisticated.
- **Large Containers:** Use 1.5rem (24px) for featured collection cards or modal windows to create a distinct, high-end "product packaging" feel.
- **Interactive Elements:** Buttons follow a "Rounded Pill" or "Standard Rounded" hybrid—avoiding fully sharp corners to ensure the brand feels approachable and elegant.

## Components

### Buttons
- **Primary:** Deep Black background, Warm Ivory text, 0.5rem radius. Subtle hover state: slight lift with a soft shadow and 90% opacity.
- **Ghost:** 1px border in Deep Black or Muted Gold. Typography in `label-sm` style.

### Input Fields
- Underlined style or softly rounded borders in Earthy Beige. When focused, the border transitions to Deep Black or Royal Maroon with a 1px weight.

### Cards
- **Product Card:** No visible border. Image fills the top 80%, followed by typography in Ivory space. On hover, the image subtly scales up (1.05x) within its container.
- **Editorial Card:** Large typography overlaid on a glassmorphic pane sitting atop a cinematic image.

### Chips & Tags
- Used for "Limited Edition" or "Handcrafted" labels. Use the `label-sm` typography with a Muted Gold border and no background fill.

### Navigation
- A floating header utilizing the glassmorphism effect defined in the Elevation section. Icons should be thin-stroke (1px) and minimal.

### Additional Elements
- **Micro-interactions:** Page transitions should use a "fade-and-slide" effect. Hovering over a product should trigger a subtle change to a secondary "lifestyle" photograph.