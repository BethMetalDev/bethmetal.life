# Bethmetal.life Originality Revision Plan

## Summary

The current implementation is too close to Strawberry.me in both copy and page architecture. This revision should keep only the broad lesson from Strawberry.me: a life coaching site can be clear, warm, direct, illustrated, and conversion-focused.

Everything else should move away from Strawberry.me:

- Do not use Strawberry-like headline phrasing.
- Do not use the same three-card "where do you want to grow?" entry pattern.
- Do not use a tabbed `Clarity / Confidence / Momentum` benefit panel.
- Do not use "Why choose coaching?" or "How it works" as primary section framing.
- Do not use a giant centered hero headline followed by category cards.
- Do not make the site feel like a coach-matching product.

The revised site should feel like a personal coaching practice: quieter, more reflective, more specific to Beth, and less like a coaching platform.

## Originality Guardrails

### Remove These Exact Or Near-Exact Phrases

Search and replace all instances of:

- `Own Your Next Chapter`
- `Where do you want to grow?`
- `My Career`
- `My Personal Life`
- `My Next Chapter`
- `Why choose coaching?`
- `Clarity in days, not months`
- `Stop waiting for the perfect epiphany`
- `Start With Clarity`
- `How it works`
- `Book a Discovery Call`
- `Request a Discovery Call`
- `Discover what is possible with a supportive coach by your side`
- `Cut through the noise`
- `Leave with a clearer picture, not more confusion`

### Avoid These Layout Patterns

- Top-of-page category cards with illustration + arrow.
- Three equal "career / personal life / business or next chapter" cards.
- A centered hero headline band that resembles a SaaS/platform landing page.
- Pill tabs for coaching outcomes.
- A large feature panel with illustration left and bullet list right.
- A comparison-table or marketplace-like persuasion section.
- Wavy dividers if they make the site feel too close to Strawberry.me. Use section spacing, subtle background shifts, or simple angled/organic blocks instead.

## Revised Brand Direction

### Voice

Beth Metal Life Coaching should sound like a thoughtful practitioner, not a platform.

Voice attributes:

- Grounded
- Conversational
- Specific
- Reassuring without being sugary
- Practical without sounding corporate
- Spacious without sounding vague

Use language around:

- finding your footing
- untangling decisions
- practicing self-trust
- making room for change
- choosing the next honest step
- staying with yourself while life changes

Avoid overused coaching-platform language:

- unlock your potential
- own your future
- transform your life
- discover what is possible
- move forward faster
- gain clarity in days
- overcome roadblocks
- get matched

### Visual Direction

Keep the Garden Calm palette, but reduce the Strawberry-like saturation and playful card system.

Recommended token adjustments:

```css
:root {
  --ink: #23312C;
  --text: #5D685F;
  --muted: #839087;
  --paper: #FFFCF6;
  --cream: #F8F1E6;
  --sage: #DFE9DD;
  --sage-deep: #607C68;
  --clay: #B97968;
  --clay-soft: #E8C8BE;
  --moss: #A7B89E;
  --blue-soft: #D7E8E7;
  --coral-pop: #E86F5C;
  --iris-pop: #7A6FF0;
  --white: #FFFFFF;
  --border: rgba(35, 49, 44, 0.14);
  --shadow-soft: 0 16px 36px rgba(35, 49, 44, 0.10);
}
```

Typography should also move away from Strawberry:

- Headings: `Fraunces` or `Newsreader`, 600-700 weight.
- Body/UI: `Nunito Sans` or `Source Sans 3`, 400-700 weight.
- Do not use Ubuntu.

Suggested import:

```css
@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Nunito+Sans:wght@400;500;600;700&display=swap');
```

Design character:

- Less cartoon-platform energy.
- More calm editorial coaching practice.
- Use illustrations as soft supporting visuals, not the main organizing grid.
- Prefer asymmetric sections, quote-like callouts, gentle checklists, and short text blocks.
- Use rounded corners, but less "big app card" styling.
- Use `--coral-pop` and `--iris-pop` only as small accents so the site gains energy without becoming loud or Strawberry-like.

## Revised Page Outline

Keep the current Astro component files if convenient, but change what each one represents.

### 1. Header

File: `src/components/Header.astro`

Navigation:

- `Start`
- `For You`
- `About Beth`
- `Practice`
- `Contact`

CTA:

- `Start a Conversation`

Design:

- Paper background with a thin sage border.
- Brand text left: `Beth Metal`
- Small descriptor under or beside brand on desktop: `Life Coaching`
- Nav should feel like a personal-practice site, not a platform header.
- CTA should be a calm clay outline or filled sage button, not a bright platform pill.

### 2. Hero: A Personal Invitation

File: `src/components/Hero.astro`

Replace the current hero with a left-aligned editorial layout.

Copy:

- Eyebrow: `Beth Metal Life Coaching`
- H1: `Find your footing in the middle of change.`
- Body:

```text
Coaching with Beth is a steady place to sort through what is changing, what is asking for your attention, and what next step feels honest enough to take.
```

- Primary CTA: `Start a Conversation`
- Secondary CTA: `See What We Can Work On`

Add a small note card beside or below the hero:

```text
For thoughtful people navigating transition, decisions, boundaries, identity, or a season that no longer fits.
```

Design:

- No giant centered headline.
- No "discover what is possible" phrasing.
- Use one abstract/supportive illustration as a quiet side visual.
- Use a soft irregular background shape or offset panel instead of a wave divider.
- Hero should feel like a personal invitation, not a product landing page.

### 3. For You: Situations, Not Categories

File: repurpose `src/components/Occasions.astro`

Rename the section conceptually to `ForYou` if desired, but file rename is optional.

Section id: `for-you`

Copy:

- Eyebrow: `For You`
- H2: `You do not need to have it all figured out to begin.`
- Intro:

```text
Most people come to coaching with a knot: a decision, a pattern, a transition, or a quiet sense that something needs to shift. We can start there.
```

Use 5 situation rows or compact text cards, not three illustrated category cards:

1. `A decision keeps looping`
   - `You have thought it through from every angle, but still do not feel settled.`
2. `Your life looks fine, but feels tight`
   - `You are functioning, but the way you are living is asking for a more honest conversation.`
3. `A transition changed the rules`
   - `Work, relationships, family, identity, or location shifted, and you are finding your bearings again.`
4. `Boundaries feel complicated`
   - `You want more honest yeses and nos without losing your warmth.`
5. `You are ready to practice self-trust`
   - `You want to stop outsourcing every decision and build a steadier relationship with your own voice.`

Design:

- Use a vertical list with numbered markers or small organic icons.
- Avoid three colorful cards.
- Optional: place one small illustration in the section margin, not one illustration per card.
- Cards should be calm text surfaces, not large app tiles.

### 4. About Beth: Practitioner Presence

File: `src/components/About.astro`

Copy:

- Eyebrow: `About Beth`
- H2: `Warm, honest coaching for people who are ready to listen inward and move outward.`
- Body:

```text
Beth offers coaching for people who are in conversation with change. Her work is reflective and practical: enough room to tell the truth, enough structure to turn that truth into choices.
```

```text
Sessions are collaborative. You bring the real material of your life. Beth brings careful questions, grounded reflection, and support for the practices that help your next chapter become livable, not just imaginable.
```

Small values list:

- `Room for complexity`
- `No pressure to perform clarity`
- `Honest questions`
- `Small steps you can actually live with`

Design:

- Use a "letter" or "profile note" layout.
- If there is no real Beth photo, use a soft abstract SVG or no portrait at all.
- Avoid coach-marketplace credibility claims.
- Avoid generic "Meet Beth" platform-style section if it feels too templated; `About Beth` is fine.

### 5. Practice: What Sessions Feel Like

File: repurpose `src/components/Approach.astro`

Remove the tabs entirely.

Section id: `practice`

Copy:

- Eyebrow: `The Practice`
- H2: `A session is part reflection, part rehearsal, part next step.`
- Intro:

```text
The work is not about forcing a breakthrough. It is about noticing what is true, choosing what is yours to practice, and returning with support as life responds.
```

Use four process-like practice blocks:

1. `Name what is present`
   - `We slow the story down enough to hear what is actually happening.`
2. `Find the honest question`
   - `Instead of chasing every possible answer, we identify the question that matters now.`
3. `Choose a practice`
   - `You leave with something concrete to try, observe, or say differently.`
4. `Return and refine`
   - `We use what happened in real life as material, not as a pass/fail test.`

Design:

- Four uneven cards or an offset grid.
- No segmented tabs.
- No "Clarity / Confidence / Momentum" labels.
- Could use one small sticky note style callout:

```text
Coaching is not advice from above. It is a structured conversation that helps you hear yourself more clearly.
```

### 6. Areas We Can Explore

File: repurpose `src/components/Gallery.astro`

Section id: `explore`

Copy:

- Eyebrow: `Areas We Can Explore`
- H2: `Bring the real questions. We will make room for them.`
- Intro:

```text
You do not have to turn your life into a tidy goal before you reach out. Coaching can hold practical decisions, emotional patterns, and the tender work of becoming more honest with yourself.
```

Cards:

- `Work and direction`
  - `What you want your work to ask of you, and what you no longer want to trade away.`
- `Transitions`
  - `The space between what was working and what has not taken shape yet.`
- `Boundaries`
  - `The places where resentment, overgiving, or silence are trying to tell you something.`
- `Identity`
  - `Who you are becoming when old roles, labels, or expectations loosen.`
- `Relationships`
  - `How to stay connected without abandoning yourself.`
- `Daily steadiness`
  - `Small rhythms that make change less theoretical and more livable.`

Design:

- Use a calm editorial grid or two-column list.
- Avoid checkmark-heavy cards if they feel too SaaS.
- Use subtle left borders or small line icons.
- No gallery/photo behavior.

### 7. Working Together

File: `src/components/Process.astro`

Replace "How it works" with a more personal-practice framing.

Copy:

- Eyebrow: `Working Together`
- H2: `A simple rhythm for thoughtful change.`
- Intro:

```text
The first step is not a commitment to have everything solved. It is a conversation about what is happening, what support might help, and whether this kind of coaching feels like a fit.
```

Steps:

1. `Reach out`
   - `Send a note about what is bringing you here. A few honest sentences are enough.`
2. `Begin with a fit conversation`
   - `We talk about what you are carrying, what you want from coaching, and what working together could look like.`
3. `Set a rhythm`
   - `If it feels aligned, we choose a session rhythm and a starting focus.`
4. `Practice between sessions`
   - `The work continues in small choices, conversations, pauses, and experiments in your actual life.`

CTA:

- `Send Beth a Note`

Design:

- Four horizontal/stacked steps with generous whitespace.
- No large red/clay numbered circles if they look like Strawberry.
- Use small text numerals, rule lines, or calendar-like blocks.

### 8. Contact

File: `src/components/Contact.astro`

Copy:

- Eyebrow: `Contact`
- H2: `Start with what is true right now.`
- Body:

```text
You do not need the perfect words. Share a little about what is changing, what feels tangled, or what you are hoping coaching might help you practice.
```

Email: `hello@bethmetal.life`

Submit button:

- `Send Your Note`

Form fields:

- `Name`
- `Email`
- `What is bringing you here?`
  - Options:
    - `A decision or transition`
    - `Boundaries or relationships`
    - `Work or direction`
    - `Self-trust or confidence`
    - `I am not sure yet`
- `What kind of pace feels supportive?`
  - Options:
    - `A first conversation`
    - `A short coaching arc`
    - `Ongoing support`
    - `I would like to talk it through`
- `Message`
  - Placeholder:

```text
Tell me what feels important to name before we begin.
```

Success:

- Title: `Your note has been sent`
- Body: `Beth will read your message and reply within two business days.`

Design:

- The form can remain a rounded panel, but reduce app-like styling.
- Use softer borders, less saturated CTA treatment, and more whitespace.

### 9. Footer And Thank You

Footer copy:

- Brand: `Beth Metal`
- Descriptor: `Life Coaching`
- Tagline: `A steady place for honest change.`
- Email: `hello@bethmetal.life`

Thank-you page:

- H1: `Your note has been sent`
- Body:

```text
Thank you for reaching out. Beth will read your message and reply within two business days.
```

```text
For now, let this be enough: you named that something matters.
```

- Link: `Return Home`

## SVG And Image Revision

Keep the existing unDraw SVGs only if they do not reinforce the Strawberry-like layout. The bigger issue is not SVG source; it is how the SVGs are used.

Revision rules:

- Use fewer illustrations.
- Do not pair every card with an illustration.
- Do not use illustrations as category-card thumbnails.
- Use one hero illustration and one supporting illustration at most.
- Prefer abstract or quiet illustrations over business/platform scenes.
- Recolor SVGs in muted Garden Calm tones with less saturation.

Recommended usage:

- Hero: one large supportive/abstract illustration.
- About or Practice: one smaller illustration or none.
- All other sections: text, rules, callouts, small line icons.

If replacing SVGs:

- Search unDraw for `reflection`, `mindfulness`, `conversation`, `questions`, `walking`, `notebook`, `growth`.
- Avoid illustrations that look like platform cards, dashboards, businesspeople presenting charts, or coach-matching software.
- Store replacements in `public/illustrations/`.
- Update alt text to describe the illustration without overclaiming.

## Component Mapping

Implementation can keep current filenames to avoid churn:

- `Hero.astro`: rewrite as "personal invitation" hero.
- `Occasions.astro`: rewrite as `For You` situation list.
- `About.astro`: rewrite into practitioner/profile note.
- `Approach.astro`: remove tabs; rewrite as `The Practice`.
- `Gallery.astro`: rewrite as `Areas We Can Explore`.
- `Process.astro`: rewrite as `Working Together` with four steps.
- `Contact.astro`: revise language and form labels.
- `Header.astro`, `Footer.astro`, `thank-you.astro`, `Layout.astro`: update copy, nav labels, fonts, and metadata.

Optionally rename components later, but the first originality pass should prioritize visible behavior and copy over file-name cleanup.

## Acceptance Criteria

The revised site should pass these checks:

- No visible phrase from the "Remove These Exact Or Near-Exact Phrases" list remains.
- The first viewport does not visually resemble Strawberry.me's hero and card layout.
- There is no three-card "where do you want to grow" section.
- There is no `Clarity / Confidence / Momentum` tab panel.
- Section headings sound like a personal practice, not a coaching marketplace.
- The CTA language centers a note/conversation, not a platform-style discovery call funnel.
- Illustrations support the page quietly rather than defining every section.
- The page still clearly communicates life coaching, who it is for, what sessions feel like, and how to reach out.

## Test Plan

Run:

```bash
npm run build
```

Search for Strawberry-like terms:

```bash
rg -i "Own Your|Where do you want|My Career|My Personal Life|My Next Chapter|Why choose coaching|Clarity in days|Stop waiting|Start With Clarity|How it works|Book a Discovery|Request a Discovery|Discover what is possible|Cut through the noise|clearer picture"
```

Search for old jewelry terms:

```bash
rg -i "jewel|jewelry|necklace|ring|adornment|occasion|thejewelzbethmetal|bespoke|bridal"
```

Manual review:

- Compare the homepage screenshot against Strawberry.me's first two viewports.
- Confirm the silhouette, section sequence, and copy are meaningfully different.
- Check mobile layout for calm readability, not stacked Strawberry-like category cards.
- Confirm form submission behavior still works with Netlify.
- Confirm `/thank-you` reflects the revised "note" language.
