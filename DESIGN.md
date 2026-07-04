---
name: Luz Esencial Yoga
colors:
  surface: '#faf9f7'
  surface-dim: '#dadad8'
  surface-bright: '#faf9f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeec'
  surface-container-high: '#e9e8e6'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1b'
  on-surface-variant: '#434842'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f1ef'
  outline: '#737971'
  outline-variant: '#c3c8bf'
  surface-tint: '#4a654d'
  primary: '#47614a'
  on-primary: '#ffffff'
  primary-container: '#5f7a61'
  on-primary-container: '#efffec'
  inverse-primary: '#b1ceb1'
  secondary: '#685972'
  on-secondary: '#ffffff'
  secondary-container: '#f0dbfa'
  on-secondary-container: '#6e5f78'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca830'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cceacc'
  primary-fixed-dim: '#b1ceb1'
  on-primary-fixed: '#07200e'
  on-primary-fixed-variant: '#334d36'
  secondary-fixed: '#f0dbfa'
  secondary-fixed-dim: '#d3c0dd'
  on-secondary-fixed: '#23162c'
  on-secondary-fixed-variant: '#504159'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#faf9f7'
  on-background: '#1a1c1b'
  surface-variant: '#e3e2e0'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 42px
  headline-md:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-sm:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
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
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  section-gap: 120px
---

## Brand & Style
The design system is built on the philosophy of **Warm Minimalism**. It aims to evoke an immediate sense of serenity, breath, and spiritual grounding while remaining modern and accessible to the community of San Agustín del Guadalix. 

The aesthetic prioritizes "aire" (air)—expansive white space that allows content to breathe, mirroring the practice of pranayama. By blending organic shapes with a disciplined minimalist structure, the interface feels both professional and deeply human. The emotional response should be one of "essential light": a feeling of clarity, warmth, and quiet invitation.

## Colors
The palette is inspired by the natural transitions of light and the earthy tones of a yoga sanctuary. 

- **Primary (Verde Suave):** Used for grounding elements, primary actions, and representing growth and serenity.
- **Secondary (Lila Espiritual):** Reserved for secondary interactions, meditative callouts, and soft accents that bridge the physical and spiritual.
- **Tertiary (Dorado Tenue):** An accent of "light" used sparingly for highlights, icons, or subtle borders to suggest quality and enlightenment.
- **Neutral (Warm White):** The foundation of the design system. Unlike a cold digital white, this "Bone" white (#F9F8F6) provides a soft, organic canvas that reduces eye strain and feels more tactile.

## Typography
This design system utilizes a high-contrast typographic pairing to balance tradition with modernity. 

**Literata** serves as the headline face. Its organic, bookish serifs provide an authoritative yet warm editorial feel, perfect for expressing the philosophical depth of yoga. **Plus Jakarta Sans** is used for all functional text; its soft, rounded terminals maintain the "approachable" brand personality while ensuring maximum legibility for class schedules and descriptions. 

Headlines should use slightly tighter letter-spacing for a sophisticated look, while labels and small caps should be tracked out to ensure clarity and a premium feel.

## Layout & Spacing
The layout follows a **fluid grid** model with generous margins to enforce the "warm minimalism" aesthetic. 

- **The Breath (Section Spacing):** Vertical spacing between major sections is intentionally large (120px+) to prevent information density and encourage a calm browsing experience.
- **Grid:** A 12-column grid is used for desktop, collapsing to 4 columns for mobile. 
- **Alignment:** Content is primarily centered or left-aligned with significant inset padding to create a "contained" feel within the expansive white background.

## Elevation & Depth
Depth is created through **Tonal Layers** and **Ambient Shadows** rather than harsh borders.

- **Surfaces:** Cards and containers use a subtle color shift (e.g., a slightly warmer or cooler white) against the main background to define boundaries.
- **Shadows:** Use extremely diffused, low-opacity shadows (Blur: 40px, Opacity: 4%) with a hint of the primary green or secondary lila in the shadow color. This creates a "levitating" effect that feels light and ethereal.
- **Glassmorphism:** Navigation bars and overlays should use a subtle backdrop blur (8px to 12px) with a semi-transparent Bone white background to maintain a sense of place and continuity.

## Shapes
The shape language is **Rounded**, reflecting the fluidity of movement and the absence of sharp "edges" in a yoga practice. 

Standard components use a 0.5rem (8px) radius. Larger container elements like imagery and feature cards should use `rounded-xl` (1.5rem/24px) to emphasize the organic and welcoming nature of the brand. Divisores (dividers) should avoid straight lines where possible, instead using subtle, low-amplitude SVG waves to separate sections.

## Components
- **Buttons:** Primary buttons use a solid primary green with a soft transition to a darker tint on hover. Secondary buttons should be "ghost" style with a lila border and a gentle lila tint on hover.
- **Cards:** Yoga class or instructor cards use the `rounded-xl` shape, a very soft ambient shadow, and generous internal padding (32px). Imagery within cards should always have a slight rounded corner.
- **Chips/Badges:** Used for class levels (e.g., "Principiante," "Avanzado"). These are pill-shaped with low-saturation background tints of the secondary or tertiary colors.
- **Inputs:** Text fields are minimal with only a bottom border or a very light-shaded background, moving away from "boxy" forms to feel more like an open journal.
- **Lists:** Use custom icons for bullets—ideally a small "sun" or "dot" in the tertiary gold—to reinforce the brand's attention to detail and light.
- **Transitions:** All hover states and page transitions must use a `cubic-bezier(0.4, 0, 0.2, 1)` easing with a duration of 300ms-500ms to ensure a "liquid" and calm feel.