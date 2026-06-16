---
name: Royal Galaxy
colors:
  surface: '#1a0b2e'
  surface-dim: '#1a0b2e'
  surface-bright: '#413257'
  surface-container-lowest: '#150629'
  surface-container-low: '#231437'
  surface-container: '#27183b'
  surface-container-high: '#322346'
  surface-container-highest: '#3d2e52'
  on-surface: '#eddcff'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#eddcff'
  inverse-on-surface: '#38294d'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#ffb0cd'
  on-secondary: '#640039'
  secondary-container: '#aa0266'
  on-secondary-container: '#ffbad3'
  tertiary: '#ffb95f'
  on-tertiary: '#472a00'
  tertiary-container: '#ca8100'
  on-tertiary-container: '#3e2400'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#ffd9e4'
  secondary-fixed-dim: '#ffb0cd'
  on-secondary-fixed: '#3e0022'
  on-secondary-fixed-variant: '#8c0053'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#1a0b2e'
  on-background: '#eddcff'
  surface-variant: '#3d2e52'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 56px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.5'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system embodies a "Royal Galaxy" aesthetic—a fusion of majestic elegance and high-octane gaming energy. It is designed for an audience that seeks both the prestige of a sovereign and the immersion of a cinematic space odyssey. The brand personality is powerful, magical, and emotionally resonant, balancing the grace of a "Queen" with the vibrant edge of a "Pro Gamer."

The visual style is **Cinematic Glassmorphism**. It utilizes deep, infinite backgrounds layered with translucent, frosted surfaces. Elements should feel like they are floating in a zero-gravity environment, anchored by glowing borders and subtle 3D depth. Crown motifs and royal badges act as status symbols throughout the UI, reinforcing a sense of hierarchy and achievement.

## Colors
The palette is rooted in the "Deep Space" spectrum. The foundation is `bg_deep_black`, providing infinite depth, while `neutral` (Dark Purple) creates the surface containers. 

- **Royal Purple (Primary):** Used for primary actions and royal branding.
- **Emotional Pink (Secondary):** Used for highlights, expressive moments, and notifications.
- **Highlight Gold (Tertiary):** Reserved for "Crown" status elements, rare achievements, and premium borders.
- **Gaming Neon Cyan:** Used sparingly for interactive states, "Online" indicators, and high-tech UI accents.
- **Soft Lavender:** Used for secondary text and subtle glows to maintain readability against dark backgrounds.

## Typography
The typography strategy contrasts traditional authority with modern precision. 

- **Headlines:** Use **Playfair Display**. Its high-contrast serifs evoke a "Royal" and "Classic" feeling. Use larger sizes for display text with tighter letter spacing to create a cinematic impact.
- **Body:** Use **Plus Jakarta Sans**. This font provides a friendly yet clean and modern feel, ensuring long-form content is legible amidst the complex visual style.
- **Labels/Technical:** Use **JetBrains Mono** for small metadata, gaming stats, and "System" messages to lean into the tech/gaming energy.

## Layout & Spacing
The layout follows a **Fluid Grid** model with generous breathing room to allow "floating particles" and background blurs to shine.

- **Desktop:** 12-column grid with 24px gutters. Content is centered with wide 64px margins to emphasize a "Stage" or "Cinematic" view.
- **Mobile:** 4-column grid with 16px gutters and 20px margins. 
- **Rhythm:** Use an 8px base unit. Component padding should be generous (typically 16px or 24px) to support the "Glass" container aesthetic.

## Elevation & Depth
Depth is achieved through **Optical Layering** rather than traditional drop shadows.

1.  **Background:** A gradient from `#0a0a0c` to `#1a0b2e` with a noise texture and "Floating Particle" assets.
2.  **Base Layer:** Solid dark purple surfaces for standard sections.
3.  **Glass Layer:** Surfaces use a background blur (32px+) and a semi-transparent fill of the primary color (5-10% opacity).
4.  **Glowing Borders:** High-elevation elements (like active cards or buttons) feature a 1px inner stroke using a "Neon Cyan" to "Royal Purple" gradient.
5.  **Outer Glow:** Critical elements use a "Bloom" effect—a soft, diffused outer shadow that matches the element's primary color to simulate light emission.

## Shapes
The shape language is **Rounded and Sophisticated**. 

- **Containers:** Use `rounded-lg` (1rem) for standard cards and `rounded-xl` (1.5rem) for main modal containers.
- **Interactive Elements:** Buttons and input fields should use `rounded-lg` to feel premium but modern.
- **Badges:** Small "Royal Badges" or status indicators can use pill-shaped (rounded-full) geometry to stand out against the more structured rectangular layout.
- **Motifs:** Incorporate vector crown icons and star-burst shapes as decorative flourishes on the corners of elevated containers.

## Components
- **Buttons:** Primary buttons feature a vibrant `Primary Purple` to `Emotional Pink` gradient with a 1px `Gold` border for "Legendary" actions. On hover, increase the bloom/glow intensity.
- **Cards:** Use the Glassmorphism style. Background blur is mandatory. Add a subtle "Starfield" texture overlay inside the card background at 5% opacity.
- **Input Fields:** Dark, recessed backgrounds with a `Neon Cyan` bottom-border that glows when focused.
- **Chips/Badges:** Use "Royal Badges" for rankings. These should have a `Gold` metallic sheen (linear gradient) and use the `label-sm` monospace font.
- **Lists:** Items should be separated by soft, 1px dividers using the `Soft Lavender` color at 10% opacity.
- **Progress Bars:** Use a glowing "Energy" bar style. The fill should be a gradient of `Cyan` to `Purple` with a trailing light effect.
- **Crown Motif:** A specific component for user avatars or headings that signifies "Queen" or "VIP" status, rendered in `Highlight Gold`.