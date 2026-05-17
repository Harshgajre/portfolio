---
name: Neo-Cyber Portfolio
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#ebb2ff'
  on-secondary: '#520072'
  secondary-container: '#b600f8'
  on-secondary-container: '#fff6fc'
  tertiary: '#faf6f6'
  on-tertiary: '#313030'
  tertiary-container: '#dddad9'
  on-tertiary-container: '#615f5f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#f8d8ff'
  secondary-fixed-dim: '#ebb2ff'
  on-secondary-fixed: '#320047'
  on-secondary-fixed-variant: '#74009f'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c9c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-xl:
    fontFamily: Syne
    fontSize: 96px
    fontWeight: '800'
    lineHeight: 100px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Syne
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Syne
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-md:
    fontFamily: Syne
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 2rem
  margin-mobile: 1.25rem
  margin-desktop: 5rem
  section-gap: 10rem
---

## Brand & Style

This design system is engineered for high-end developer portfolios that demand a cinematic, immersive presence. It targets a sophisticated audience within the tech and creative industries, evoking a sense of "digital mastery" and "future-proof engineering."

The aesthetic is a fusion of **Glassmorphism** and **Futuristic Minimalism**. It relies on deep atmospheric depth, created through layering semi-transparent surfaces over a textured cosmic void. The emotional response is one of premium quality—evoking the feeling of a high-tech terminal or a luxury digital cockpit. Visual interest is driven by light-emissive accents (glowing borders) and motion, rather than heavy illustrative content.

## Colors

The palette is rooted in "Cosmic Black" (#050505), providing an infinite canvas for light-based accents.
- **Foundation:** The deepest blacks are used for the primary background, while #0a0a0a creates subtle structural separation for containers.
- **Accents:** Cyber Blue (#00f2ff) is the primary action color, used for high-priority calls to action and technical highlights. Neon Purple (#bc13fe) serves as a secondary accent for depth and personality.
- **Emissive Effects:** Both accent colors should be treated as light sources. When used as borders or text, they should carry a soft outer glow (drop-shadow) using their respective hex codes at lower opacities.

## Typography

This design system utilizes a high-contrast typographic pairing to balance artistic flair with technical precision.
- **Headlines:** Syne is used for its avant-garde, ultra-bold character. It should be set with tight letter-spacing to create a "blocky," impactful look. For display sizes, use a subtle gradient from white to a light gray to enhance the cinematic feel.
- **Body & Technical Info:** JetBrains Mono provides the "developer-centric" soul of the portfolio. Its fixed-width nature reinforces the futuristic, coded aesthetic while maintaining exceptional readability for long-form project descriptions.
- **Labels:** Use uppercase JetBrains Mono with generous letter spacing for categorizations, dates, and small tags to create an organized, metadata-heavy feel.

## Layout & Spacing

The layout philosophy is built on a **Fluid Grid** with wide margins to create a sense of premium "breathing room."
- **Grid System:** A 12-column grid is used for desktop, shifting to a 4-column grid for mobile. Elements should often span 6 or 8 columns centered to avoid clutter.
- **Rhythm:** Vertical spacing is intentionally aggressive. Section gaps should be large (160px+) to ensure each project or "experience" feels like a distinct cinematic beat.
- **Texture:** A subtle, fixed grain overlay (5-10% opacity) should sit on the top layer of the entire viewport to unify the digital surfaces and prevent banding in color gradients.

## Elevation & Depth

Depth is not communicated through traditional shadows, but through **light transmission and blur**.
- **Tier 1 (Background):** The solid #050505 base with a faint noise texture.
- **Tier 2 (Glass Surfaces):** Semi-transparent layers using `backdrop-filter: blur(20px)`. These surfaces should have a 1px border that is semi-transparent white (10%) at the top and transitions to total transparency at the bottom.
- **Tier 3 (Interactive Glow):** Elements like active cards or buttons emit a glow. This is achieved using a "Box Glow"—a drop shadow with 0px offset, 15px-20px blur, using the Cyber Blue or Neon Purple colors at 30% opacity.

## Shapes

The shape language is primarily **Soft Geometric**. While the aesthetic is futuristic, sharp corners are avoided to maintain the "premium" feel. Use a consistent 0.25rem (4px) radius for smaller UI elements like inputs and tags, and 0.5rem (8px) for larger cards. This subtle rounding suggests precision engineering without the aggressive industrial feel of sharp 0px corners.

## Components

### Buttons
Primary buttons use a "Magnetic" hover effect where the text and background subtly follow the cursor position within the button area. They should feature a solid Cyber Blue background that transitions to a Neon Purple gradient on hover. The button label is always JetBrains Mono Bold.

### Cards (Project Showcase)
Cards are the centerpiece of the portfolio. They feature a 20px backdrop blur and a "Dynamic Border." The border should be a thin 1px line that glows brighter when hovered. Content inside cards should be staggered with slight entrance animations as the user scrolls.

### Inputs & Forms
Input fields are "Ghost" style—transparent backgrounds with only a bottom border (1px). Upon focus, the bottom border glows Cyber Blue, and the label floats upward using a small `label-caps` style.

### Navigation
The navigation bar should be a "Floating Glass Dock" at the bottom or top of the screen. It uses a high blur (40px) and a subtle 1px border to separate it from the content behind it.

### Micro-Interactions
- **Cursor:** A custom circular cursor that expands when hovering over interactive elements.
- **Transitions:** Page transitions should use "Cinematic Fades"—slow, 600ms ease-in-out opacity and scale transforms.