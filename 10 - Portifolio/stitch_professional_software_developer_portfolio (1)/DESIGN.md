---
name: Kinetic Terminal
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#383939'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#292a2a'
  surface-container-highest: '#343535'
  on-surface: '#e3e2e2'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e3e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8b90a0'
  outline-variant: '#414754'
  surface-tint: '#aec6ff'
  primary: '#aec6ff'
  on-primary: '#002e6b'
  primary-container: '#0070f3'
  on-primary-container: '#ffffff'
  inverse-primary: '#0059c5'
  secondary: '#d7ffc5'
  on-secondary: '#053900'
  secondary-container: '#2ff801'
  on-secondary-container: '#0f6d00'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#757676'
  on-tertiary-container: '#ffffff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#aec6ff'
  on-primary-fixed: '#001a43'
  on-primary-fixed-variant: '#004397'
  secondary-fixed: '#79ff5b'
  secondary-fixed-dim: '#2ae500'
  on-secondary-fixed: '#022100'
  on-secondary-fixed-variant: '#095300'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#121414'
  on-background: '#e3e2e2'
  surface-variant: '#343535'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Geist
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 80px
---

## Brand & Style

The design system is engineered for high-performance software engineering portfolios. It embodies a **technical minimalist** aesthetic, blending the precision of developer tools with the elegance of modern SaaS interfaces. The personality is authoritative, sophisticated, and focused, stripping away unnecessary ornamentation to let the technical work take center stage.

The style leverages **Dark Mode Minimalism** with a **Tactile Tech** twist. It utilizes deep blacks to create infinite depth, punctuated by high-energy accents that signify interactivity and "live" code states. Visual interest is generated through subtle light-leaks, hairline borders, and intentional use of whitespace, evoking the feel of a premium IDE or a high-end workstation.

## Colors

The palette is anchored in a true-black foundation to maximize contrast and reduce eye strain.

- **Primary (Electric Blue):** Used for primary actions, active states, and critical brand moments. It represents logic and stability.
- **Secondary (Neon Green):** Reserved for "Success" states, deployment indicators, and terminal-style accents. It represents growth and "online" status.
- **Neutral/Surface:** A tiered system of grays (#121212, #1a1a1a) used to define depth and hierarchy without relying on heavy shadows.
- **Typography:** Headlines utilize pure white (#ffffff) for maximum impact, while body text uses a muted Silver (#a0a0a0) to maintain readability and visual hierarchy.

## Typography

This design system uses a triple-font approach to balance personality and utility:

1.  **Geist (Headlines):** A precise, high-contrast sans-serif that provides a modern, developer-centric feel for large displays.
2.  **Inter (Body):** The industry standard for legibility in digital interfaces, ensuring that long-form project descriptions remain highly readable.
3.  **JetBrains Mono (Labels/Code):** Used for tags, technical metadata, and snippets to reinforce the "software developer" identity.

Typography should follow a strict hierarchy. Large displays use tight letter spacing and heavy weights, while labels use slightly increased letter spacing and uppercase styling for a technical, "instrument panel" look.

## Layout & Spacing

The layout is built on a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The philosophy is "Generous Breathing Room," using large vertical stacks to separate distinct projects and sections.

- **Grid:** Columns are separated by 24px gutters. Use asymmetrical layouts (e.g., a 4-column sidebar with an 8-column content area) to create a sophisticated, editorial feel.
- **Rhythm:** An 8px base unit governs all dimensions. Vertical rhythm is consistent, with 80px - 120px gaps between major sections to prevent visual clutter.
- **Responsive:** On mobile, margins shrink to 20px, and grid columns collapse into a single-column stack. Content padding within cards should increase slightly on larger screens to maintain the feeling of luxury.

## Elevation & Depth

Depth is conveyed through **Tonal Layering** and **Hairline Outlines** rather than heavy drop shadows.

- **Surfaces:** The base background is #0a0a0a. Secondary surfaces (cards, modals) use #121212.
- **Borders:** Use 1px solid borders (#1f1f1f) for all containers. This creates a crisp, architectural structure.
- **Accented Glows:** For interactive elements or featured projects, use a very subtle `box-shadow` using the Primary color with 10% opacity and a large blur radius (30px+) to simulate a "soft screen glow."
- **Active States:** When a card is hovered, the border color transitions from #1f1f1f to the Primary Electric Blue, creating a "wake up" effect.

## Shapes

The shape language is **Soft-Geometric**. We avoid aggressive "pill" shapes to maintain a professional, structural aesthetic. 

- **Cards & Inputs:** Use a 4px (0.25rem) radius for a sharp, modern look.
- **Buttons:** May use 4px or 6px to slightly distinguish them from structural containers.
- **Decorative Elements:** Use perfectly square or circular icons to maintain the mathematical precision of the system.

## Components

### Buttons
- **Primary:** Solid Electric Blue background with White text. No border. On hover, apply a 20px blur glow.
- **Secondary (Ghost):** 1px Electric Blue border, transparent background. Text is Electric Blue.
- **Tertiary:** Pure text with an arrow icon (→), transitioning to a Neon Green color on hover.

### Cards
- Background: #121212.
- Border: 1px #1f1f1f.
- Behavior: Subtle scale-up (1.02x) on hover with the border changing to the Primary color.
- Content: Project title in Geist, description in Inter, and tech stack tags at the bottom.

### Tech Tags
- Typography: JetBrains Mono (Uppercase).
- Style: Small, 1px border (#333), muted text. 
- Highlight: Tags representing "Primary Skills" can use a subtle Neon Green text color with a 10% opacity Green background.

### Input Fields
- Dark background (#050505), 1px border. 
- Focus state: Border turns Electric Blue with a sharp 2px "ring" of the same color but 20% opacity.

### Navigation
- Sticky top bar with a glassmorphism effect (Backdrop-filter: blur(12px)) and a 1px bottom border.
- Link items use mono-labels with an "active" state indicated by a Neon Green dot.