# Bethmetal.life Life Coaching Rebrand Plan

## Summary

Turn the current Astro jewelry site into a warm, friendly life coaching site for `bethmetal.life`.

Use Strawberry.me as UX inspiration for bold clarity, rounded panels, playful illustrated cards, simple CTAs, and a clear coaching journey, while giving Beth Metal Life Coaching a distinct Garden Calm identity. The final site should feel approachable, grounded, optimistic, and human rather than luxury, dramatic, or jewelry-focused.

## Visual System

### Brand Direction

- Brand name: `Beth Metal Life Coaching`
- Tone: warm, practical, encouraging, direct, and non-clinical.
- Visual mood: soft garden calm, rounded, spacious, friendly, illustrated.
- Avoid: dark luxury styling, burgundy/gold palette, elegant serif jewelry styling, gem symbols, shimmer effects, dramatic photo crops, fake credentials, fake testimonials, therapy/medical claims, and guaranteed outcomes.

### Color Tokens

Replace the current black/burgundy/gold design tokens with a Garden Calm palette:

```css
:root {
  --ink: #24302B;
  --text: #59645D;
  --muted: #7A857D;
  --paper: #FFFCF6;
  --cream: #FFF8EC;
  --sage: #DCE8D4;
  --sage-deep: #6D8B74;
  --clay: #C98272;
  --apricot: #F3B36A;
  --sky: #B9D8D6;
  --coral-pop: #E86F5C;
  --iris-pop: #7A6FF0;
  --white: #FFFFFF;
  --border: rgba(36, 48, 43, 0.14);
  --shadow-soft: 0 18px 45px rgba(36, 48, 43, 0.12);
  --radius-card: 18px;
  --radius-panel: 28px;
  --radius-pill: 999px;
}
```

### Typography

- Use `Ubuntu` for both headings and body copy.
- Import from Google Fonts in `Layout.astro`:

```css
@import url('https://fonts.googleapis.com/css2?family=Ubuntu:wght@400;500;700;800&display=swap');
```

- Headings: 700 or 800 weight, rounded and confident.
- Body: 400 or 500 weight, relaxed line height.
- Buttons and card labels: 700 weight.
- Remove Playfair Display and luxury serif styling.

### Element Design

- Buttons:
  - Primary: clay or sage-deep filled pill, white text, subtle lift on hover.
  - Secondary: transparent pill with ink border and ink text.
  - Use `--coral-pop` for sparing CTA hover states, highlight marks, and active details.
  - Use `--iris-pop` for occasional secondary accents, focus rings, small icons, or one-off callout details.
  - Minimum height: 48px desktop, 44px mobile.
- Cards:
  - Rounded corners between 16px and 28px depending on size.
  - Soft shadow, no hard luxury borders.
  - Stable dimensions with `aspect-ratio`, `min-height`, or fixed padding.
- Section backgrounds:
  - Alternate `--paper`, `--cream`, and pale `--sage`.
  - Use subtle CSS wave dividers between major sections.
- Icons:
  - Use small inline SVG arrows/checks where needed.
  - Avoid gem icons and decorative jewelry marks.
- Animations:
  - Keep existing scroll reveal if it still feels subtle.
  - Remove shimmer, slow photo zoom, pulsing jewelry nodes, and dramatic hover effects.

## SVG Asset Plan

### Source

Use unDraw as the default illustration source because it provides downloadable SVGs with permissive commercial use. Store the files locally so the site is not dependent on third-party asset hosting.

### Directory

Create:

```text
public/illustrations/
```

### Required SVGs

Download or save six SVG illustrations:

- `hero-coaching.svg`
  - Search terms: `coaching`, `conversation`, `team goals`, `personal growth`
  - Usage: hero visual.
- `career.svg`
  - Search terms: `career progress`, `working`, `goals`
  - Usage: `My Career` growth card.
- `personal-life.svg`
  - Search terms: `mindfulness`, `personal goals`, `reflection`
  - Usage: `My Personal Life` growth card.
- `next-chapter.svg`
  - Search terms: `journey`, `adventure`, `new ideas`, `direction`
  - Usage: `My Next Chapter` growth card.
- `clarity.svg`
  - Search terms: `questions`, `thinking`, `focus`
  - Usage: clarity/approach feature panel.
- `support.svg`
  - Search terms: `team support`, `collaboration`, `conversation`
  - Usage: meet Beth or process section.

### Recoloring

Edit the SVG fill colors locally so the illustrations match the Garden Calm palette:

- Primary accent: `#6D8B74`
- Warm accent: `#C98272`
- Highlight: `#F3B36A`
- Background shapes: `#DCE8D4` or `#B9D8D6`
- Text/outline darks: `#24302B` where appropriate.

Do not use Strawberry.me assets or copy their exact strawberry/red/teal/yellow visual identity.

### Implementation

- Reference SVGs with normal public paths:

```astro
<img src="/illustrations/hero-coaching.svg" alt="A supportive coaching conversation" />
```

- Do not import these SVGs through `astro:assets`.
- Wrap each SVG in a stable container:

```css
.illustration-frame {
  aspect-ratio: 4 / 3;
  display: grid;
  place-items: center;
}

.illustration-frame img {
  width: 100%;
  max-height: 320px;
  object-fit: contain;
}
```

## Page Structure And Copy

### Layout And SEO

Update `src/layouts/Layout.astro`:

- Title: `Beth Metal Life Coaching | Clarity, Confidence, and Next Steps`
- Description: `Warm, practical life coaching for thoughtful people who are ready to move forward with more clarity, confidence, and support.`
- Keywords: `life coaching, personal coaching, career coaching, confidence coaching, life transitions, goal setting`
- Author/site name: `Beth Metal Life Coaching`
- Open Graph title: `Beth Metal Life Coaching`
- Open Graph description: `Supportive life coaching to help you clarify what matters, move through stuck places, and take your next step.`

### Header

Update `src/components/Header.astro`:

- Brand text: `Beth Metal Life Coaching`
- Logo link aria-label: `Beth Metal Life Coaching - Home`
- Navigation:
  - `About` -> `#about`
  - `Coaching` -> `#coaching`
  - `Approach` -> `#approach`
  - `Process` -> `#process`
  - `Contact` -> `#contact`
- Primary nav CTA: `Book a Call`

Design:

- Sticky or fixed header with `--paper` background.
- Light shadow after scroll.
- Desktop nav text in ink, not uppercase luxury lettering.
- CTA as a clay or sage-deep rounded pill.
- Mobile nav should keep the existing hamburger behavior but use the new palette.

### Hero

Update `src/components/Hero.astro`:

- Section id: `hero`
- Eyebrow: `Life coaching for real-life change`
- H1: `Own Your Next Chapter`
- Body:

```text
Discover what is possible with a supportive coach by your side. Together, we will sort through what feels stuck, name what matters, and choose a next step you can actually take.
```

- Primary CTA: `Book a Discovery Call`
- Secondary CTA: `Explore Coaching`
- Illustration: `/illustrations/hero-coaching.svg`
- Alt text: `A supportive coaching conversation`

Design:

- Hero background: warm cream.
- Large centered headline band inspired by Strawberry.me, but with Garden Calm colors.
- Desktop: text and illustration in a two-column layout below/alongside the headline.
- Mobile: centered text, illustration below, buttons stacked or wrapped cleanly.
- Add a subtle wave divider at the bottom.

### Growth Areas

Repurpose `src/components/Occasions.astro` as the coaching entry-point section.

- Section id: `coaching`
- H2: `Where do you want to grow?`
- Intro:

```text
Coaching gives you a steady place to think clearly, practice new choices, and move toward the life you want with support.
```

Cards:

1. `My Career`
   - Copy: `Make clearer decisions about work, direction, leadership, or what comes next.`
   - SVG: `/illustrations/career.svg`
   - Color: sage/deep sage.
2. `My Personal Life`
   - Copy: `Build confidence, boundaries, and steadier rhythms for the life you are living now.`
   - SVG: `/illustrations/personal-life.svg`
   - Color: clay.
3. `My Next Chapter`
   - Copy: `Move through transition with more self-trust and less spinning.`
   - SVG: `/illustrations/next-chapter.svg`
   - Color: apricot.

Design:

- On desktop, three rounded cards in a row.
- On mobile, full-width stacked touch targets.
- Each card has illustration on the left/top, text, and a simple arrow icon.
- No photo crops or portfolio-style layout.

### About

Update `src/components/About.astro`:

- Section id: `about`
- Eyebrow: `Meet Beth`
- H2: `Support that feels practical, honest, and human`
- Body:

```text
Beth works with thoughtful people who are ready to stop circling the same questions and start moving with more clarity. Her coaching style is warm, direct, and collaborative: part reflection, part strategy, part steady accountability.

This is a space to slow down, tell the truth, and turn insight into choices you can practice in real life.
```

- Optional checklist heading: `A good fit if you are ready to:`
- Checklist items:
  - `Name what you want without judging it first`
  - `Make decisions with more self-trust`
  - `Build habits and boundaries that support your life`
  - `Stay accountable without being pushed or shamed`

Design:

- Use `/illustrations/support.svg` or a simple rounded text panel.
- Soft sage background or paper background with sage card.
- No fabricated credentials, headshots, or testimonials.

### Approach

Update `src/components/Approach.astro`:

- Section id: `approach`
- H2: `Why choose coaching?`
- Intro:

```text
Whether you are looking for change, feeling stuck, facing a big decision, or ready to grow faster, coaching helps you gain clarity, build confidence, move through roadblocks, set goals, and take action.
```

Feature panel tabs:

- `Clarity`
- `Confidence`
- `Momentum`

Initial/visible tab content can be static for v1:

- H3: `Clarity in days, not months`
- Subhead: `Stop waiting for the perfect epiphany.`
- Bullets:
  - `Cut through the noise and figure out what you actually want`
  - `Ask the questions you have been avoiding`
  - `Leave with a clearer picture, not more confusion`
- CTA: `Start With Clarity`
- SVG: `/illustrations/clarity.svg`

Design:

- Large rounded pale sage panel.
- Segmented tabs at the top, styled as pills.
- Illustration left, copy right on desktop; stacked on mobile.
- Use check icons in sage-deep circles.

### Coaching Focus

Repurpose `src/components/Gallery.astro` away from a photo gallery.

- Section id: `focus`
- Eyebrow: `Coaching Focus`
- H2: `Bring the stuck places into the open`
- Intro:

```text
You do not need a perfect plan before you begin. Coaching can start with the questions, patterns, and decisions that already have your attention.
```

Cards:

- `Big decisions`
  - `Sort through options and choose with more calm.`
- `Burnout recovery`
  - `Notice what is draining you and rebuild sustainable rhythms.`
- `Boundaries`
  - `Practice honest yeses, clearer nos, and less resentment.`
- `Purpose and identity`
  - `Reconnect with what matters as your life changes.`
- `Daily habits`
  - `Turn intentions into simple, repeatable practices.`
- `Self-trust`
  - `Learn to hear yourself and act from grounded confidence.`

Design:

- Six rounded cards in a responsive grid.
- Use small inline check/arrow icons.
- Use muted cream/sage/sky card backgrounds.
- No image cascade, captions, overlays, or hover-reveal gallery behavior.

### Process

Update `src/components/Process.astro`:

- Section id: `process`
- H2: `How it works`
- Steps:

1. `Start with a conversation`
   - `We begin with a discovery call about what is bringing you to coaching and what kind of support would help.`
2. `Choose your focus`
   - `Together we choose focus areas, session rhythm, and simple goals so the work feels grounded from the beginning.`
3. `Build momentum with support`
   - `In sessions, we reflect, plan, practice, and keep returning to the life you are trying to build.`

- CTA after timeline: `Book a Discovery Call`

Design:

- Use a clean vertical timeline.
- Oversized clay step numbers.
- Thin sage line.
- No pulsing circles or luxury timeline nodes.

### Contact

Update `src/components/Contact.astro`:

- Section id: `contact`
- Eyebrow: `Start here`
- H2: `Ready for a clearer next step?`
- Body:

```text
Tell me what you are navigating. I will reply within two business days with next steps for scheduling a discovery call.
```

- Email: `hello@bethmetal.life`
- Form name: keep `consultation` unless there is a strong reason to change it.
- Submit button: `Request a Discovery Call`
- Success title: `Thanks for reaching out`
- Success body: `Your message has been received. Beth will review it and reply within two business days.`

Fields:

- `name`
  - Label: `Name`
  - Placeholder: `Your name`
- `email`
  - Label: `Email`
  - Placeholder: `you@example.com`
- `focus_area`
  - Label: `What would you like support with?`
  - Options:
    - `Career direction`
    - `Life transition`
    - `Confidence and boundaries`
    - `Goal follow-through`
    - `Not sure yet`
- `preferred_support`
  - Label: `What kind of support sounds helpful?`
  - Options:
    - `A discovery call`
    - `Ongoing coaching`
    - `Help clarifying what I need`
- `message`
  - Label: `Message`
  - Placeholder: `Share a little about what is feeling stuck, changing, or ready for attention.`

Design:

- Contact section background: sage or cream.
- Form card: white/paper with soft shadow and rounded panel corners.
- Inputs: white background, ink text, sage focus ring.
- Labels: sentence case, not uppercase luxury labels.

### Footer

Update `src/components/Footer.astro`:

- Brand: `Beth Metal Life Coaching`
- Tagline: `Clarity, confidence, and next steps.`
- Email: `hello@bethmetal.life`
- Copyright: `© Beth Metal Life Coaching. All rights reserved.`

Design:

- Simple paper or ink-on-cream footer.
- No gold accent line.

### Thank You Page

Update `src/pages/thank-you.astro`:

- H1: `Thanks for reaching out`
- Body:

```text
Your message has been received. Beth will review it and reply within two business days.
```

```text
In the meantime, take a breath. Reaching out is already a meaningful first step.
```

- Link: `Return Home`

## Implementation Notes

- Keep the existing one-page Astro architecture.
- Keep Netlify form behavior and `/thank-you` redirect.
- Remove `astro:assets` imports from sections that no longer use jewelry PNGs.
- It is acceptable to leave old jewelry image files in `src/assets/images` unless cleanup is explicitly requested.
- Update `src/pages/index.astro` only if component naming/imports change.
- Prefer behavior-preserving component rewrites over broad file restructuring.
- Keep CSS local to each component unless a token/global reset belongs in `Layout.astro`.

## Accessibility And Responsive Requirements

- All buttons/links must have clear text labels.
- All form labels must be associated with controls.
- SVG illustrations need useful alt text unless decorative.
- Text must not overlap illustrations or cards at mobile widths.
- Tap targets should be at least 44px tall.
- Color contrast should remain readable on sage, clay, apricot, and sky backgrounds.
- Mobile nav must open/close and close when a link is selected.

## Test Plan

Run:

```bash
npm run build
```

Search for old terms:

```bash
rg -i "jewel|jewelry|necklace|ring|adornment|occasion|thejewelzbethmetal|bespoke|bridal"
```

Manual checks:

- Homepage renders without missing assets.
- `/thank-you` renders with coaching copy.
- All SVGs load from `/illustrations/...`.
- Header nav scrolls to correct section ids.
- Netlify form includes the correct hidden `form-name`.
- Desktop layout has no oversized empty gaps or clipped SVGs.
- Mobile layout has no overlapping text, squeezed buttons, or horizontal scroll.

## Assumptions

- The site remains a single-page Astro marketing site.
- Beth is the coach/brand, but no credentials are claimed until supplied.
- `hello@bethmetal.life` is the public contact email unless changed later.
- unDraw is the default SVG source.
- Strawberry.me is used for interaction/content inspiration only, not brand replication.
