---
name: Lumina Health
colors:
  surface: '#f8faf8'
  surface-dim: '#d9dad9'
  surface-bright: '#f8faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f2'
  surface-container: '#edeeed'
  surface-container-high: '#e7e8e7'
  surface-container-highest: '#e1e3e1'
  on-surface: '#191c1c'
  on-surface-variant: '#404847'
  inverse-surface: '#2e3130'
  inverse-on-surface: '#f0f1f0'
  outline: '#707977'
  outline-variant: '#bfc8c6'
  surface-tint: '#336762'
  primary: '#003633'
  on-primary: '#ffffff'
  primary-container: '#164e4a'
  on-primary-container: '#89beb8'
  inverse-primary: '#9bd1cb'
  secondary: '#7c5723'
  on-secondary: '#ffffff'
  secondary-container: '#fecc8c'
  on-secondary-container: '#795420'
  tertiary: '#4c2513'
  on-tertiary: '#ffffff'
  tertiary-container: '#673b27'
  on-tertiary-container: '#e4a68c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b7ede7'
  primary-fixed-dim: '#9bd1cb'
  on-primary-fixed: '#00201e'
  on-primary-fixed-variant: '#174f4b'
  secondary-fixed: '#ffddb5'
  secondary-fixed-dim: '#efbe80'
  on-secondary-fixed: '#2a1800'
  on-secondary-fixed-variant: '#61400d'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#f8b89d'
  on-tertiary-fixed: '#331203'
  on-tertiary-fixed-variant: '#683b27'
  background: '#f8faf8'
  on-background: '#191c1c'
  surface-variant: '#e1e3e1'
typography:
  display-lg:
    fontFamily: Source Serif 4
    fontSize: 56px
    fontWeight: '600'
    lineHeight: 64px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Source Serif 4
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Source Serif 4
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Source Serif 4
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 36px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  section-padding: 80px
---

## Brand & Style
The design system is built on the philosophy of "Premium Modern Medical." It balances the rigor of metabolic science with the holistic warmth of homoeopathy. The visual language moves away from clinical sterility toward a "sanctuary" aesthetic—evoking feelings of calm, specialized care, and high-end wellness.

The style is **Minimalist with Tactile accents**, utilizing generous whitespace and a sophisticated editorial layout to establish Dr. Gadiwadd’s authority. It targets health-conscious individuals seeking a bespoke, science-aware approach to metabolic health. The emotional response should be one of immediate relief and professional trust.

## Colors
The palette intentionally avoids standard medical blues in favor of a **Deep Teal (#164E4A)**, which suggests depth and growth. 

- **Primary & Dark Primary:** Used for brand identifiers, primary actions, and deep-section backgrounds.
- **Muted Gold (#C99C61):** Reserved for accents, highlighting specialized services, or subtle call-to-actions to convey a "premium" service tier.
- **Soft Mint White & Warm Surface:** These two neutrals are used to differentiate content. Use `background` for the main page canvas and `surface_warm` for inset sections like testimonials or metabolic data insights.
- **Typography:** Text is never pure black; `text_primary` is a very dark charcoal-green to maintain softness while ensuring WCAG AAA legibility.

## Typography
This design system employs a classic pairing: **Source Serif 4** for headlines to provide a literary, authoritative physician's voice, and **Hanken Grotesk** for body copy to ensure modern, technical readability.

- **Headlines:** Use optical sizing where available. Large displays should have slight negative letter spacing to feel "locked in" and premium.
- **Body:** Use `body-lg` for introductory paragraphs and metabolic explainers to reduce eye strain.
- **Labels:** Always use Hanken Grotesk in semibold or bold for metadata, categories, or small captions to provide a functional contrast to the serif headings.

## Layout & Spacing
The layout follows a **Fluid Grid** system within a max-width container. 

- **Information Density:** Low to Medium. Prioritize readability over content volume.
- **Rhythm:** Use a strict 8px baseline grid. Section vertical padding should be generous (80px–120px) to allow the "calm" brand personality to breathe.
- **Desktop:** 12-column grid with 24px gutters.
- **Mobile:** Single column with 20px side margins. Large serif headlines should scale down to 32px to ensure no awkward word-breaks.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Soft Diffusion** rather than heavy shadows.

- **Surface Tiers:** Use `surface_hex` for the primary content cards against the `background_hex`.
- **Shadows:** Shadows should be barely perceptible. Use a Y-offset of 4px, a blur of 20px, and a very low opacity (5-8%) primary-tinted color (`#164E4A`) to keep the shadow feeling "organic" rather than "grey/dirty."
- **Borders:** Every card and interactive container must feature a 1px solid border using a slightly darker tint of the background (approx 10% darkness) to define the edge clearly without adding visual weight.

## Shapes
The shape language is "Approachable Geometric." 

- **Cards:** An 18px radius is the standard for all primary content containers. This high degree of roundedness promotes a friendly, "safe" feeling.
- **Interactive Elements:** Buttons use a slightly sharper 10px radius to denote "action" and "precision."
- **Small Elements:** Icons and tags should follow the 8px or 4px rounding rules to maintain a cohesive softness throughout the UI.

## Components
- **Buttons:** Primary buttons are 52px tall, using the Deep Teal background and white text. They should feel substantial. Secondary buttons use a 1px Teal border with a transparent background.
- **Cards:** Cards are the primary vehicle for metabolic data and treatment plans. They must include the 18px corner radius and the soft 1px border.
- **Input Fields:** Fields should be 48px tall with an 8px radius. Use the `surface_warm` hex for the fill color to make the input feel "inviting" rather than a blank white void.
- **Chips/Badges:** Used for health tags (e.g., "Metabolic," "Homoeopathic"). Use `secondary_color_hex` at 10% opacity for the background and 100% opacity for the text.
- **Lists:** Use custom bullet points featuring a small Gold/Tan dot or a subtle Teal checkmark to reinforce the premium medical theme.
- **Appointment Widget:** A specialized component using a calendar view with high contrast between "Available" (Primary Teal) and "Booked" (Neutral) states.