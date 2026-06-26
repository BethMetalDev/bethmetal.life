# Bethmetal.life — Design Polish Plan

Goal: take the site from "getting there but raw/janky" to **polished and professional**.
Bug fixes are top priority (mostly done — see below); the bulk of this doc is concrete,
implementable design upgrades to fix the "inconsistent / amateurish / boring" feel.

> Scope notes from the client:
> - **Keep the unDraw illustrations** for now (don't replace with photography yet).
> - **Iris (`--iris-pop`, `#7A6FF0`) is the intended primary accent.** The coral/iris
>   split is *intentional*, not a bug — we just need to make it consistent (see §2).

---

## 1. Critical bugs

### 1.1 Hero "note" collapsed to an unreadable vertical sliver — ✅ FIXED
At ≥768px `.hero-lower` flipped to `flex-direction: row`, putting the two CTA buttons and
the italic note in the same row. The buttons took ~444px and the note was crushed to **43px**
(text wrapped one word per line). Fix: keep `.hero-lower` stacked (column) and give the note
its own width (`max-width: 46ch`). Measured after fix: note is now 442px wide.
File: [Hero.astro](../src/components/Hero.astro).

### 1.2 Whole page invisible without JS / before scroll / to crawlers — ✅ FIXED
Every section except the hero defaulted to `opacity: 0` via the scroll-reveal classes and was
only shown by an IntersectionObserver. JS-disabled users, slow loads, and SEO/social crawlers
saw **blank colored bands**. Fix in [Layout.astro](../src/layouts/Layout.astro):
- Added a head `<script is:inline>` that sets `document.documentElement.classList.add('js')`
  before first paint.
- Scoped the hidden initial states to `.js` (`.js .animate-on-scroll { opacity:0 }` etc.), so
  with no JS everything renders normally.
- Added a `@media (prefers-reduced-motion: reduce)` block that forces all reveal targets to
  `opacity:1; transform:none; transition:none`.

Verified: with the `js` class removed, below-fold elements compute `opacity:1`.

### 1.3 Remaining smaller robustness items (not yet done)
- Add `:focus-visible` outlines globally (currently only form inputs have focus states).
- Re-check contrast of `--muted` (`#839087`) on `--cream` for small text (likely below AA).

---

## 2. Color system — make the iris/coral relationship intentional

Today iris and coral are used almost interchangeably, which reads as indecision. Give each a
**job** and apply it consistently:

| Token | Role | Used for |
|---|---|---|
| `--iris-pop` (`#7A6FF0`) | **Primary accent / "voice"** | eyebrows, section numbers/markers, list dots, link hover, focus rings, illustration accents |
| `--coral-pop` (`#E86F5C`) | **Action only** | primary CTA buttons, the single most important conversion moment |

Concretely:
- Links currently default to `--sage-deep` and hover to iris — fine, keep.
- The numbered/markers/dots are already iris — good, keep.
- **Stop** using coral for decorative left-borders on cards (Hero note, situation cards). Those
  decorative accents should be **iris**, reserving coral for buttons so the CTA stays the loudest
  thing on the page. This single change removes most of the "two random colors" feeling.

Add a couple of derived tokens so we stop hardcoding rgba()s inline:
```css
:root {
  --iris-tint: rgba(122, 111, 240, 0.10);   /* hover fills, soft backgrounds */
  --iris-tint-strong: rgba(122, 111, 240, 0.16);
  --coral-press: #d46252;                    /* button :hover/:active */
}
```

---

## 3. Concrete section redesigns

The core "boring" problem: six sections share the identical rhythm
(iris eyebrow → serif title → intro → grid of hairline cards with a coral left-border) and four
different lists that all *look* the same. The fixes below introduce **rhythm, scale contrast, and
one genuine focal moment.**

### 3.1 "For You" → big editorial index numerals
Right now the situations are small cards with `01`–`05` markers. Make the **numerals the design**:
oversized Fraunces numbers in a soft iris, hairline rules between rows instead of boxed cards.
This reads as an editorial magazine list, not a SaaS feature grid.

```astro
<!-- Occasions.astro : replace .situation-list / .situation-card -->
<ol class="situation-list">
  {situations.map((item, i) => (
    <li class="situation-row">
      <span class="situation-index" aria-hidden="true">{String(i + 1).padStart(2, '0')}</span>
      <div class="situation-content">
        <h3 class="situation-title">{item.title}</h3>
        <p class="situation-copy">{item.copy}</p>
      </div>
    </li>
  ))}
</ol>
```
```css
.situation-list { list-style: none; display: flex; flex-direction: column; }
.situation-row {
  display: grid;
  grid-template-columns: minmax(64px, 88px) 1fr;
  gap: 24px;
  align-items: baseline;
  padding: 28px 0;
  border-top: 1px solid var(--border);
  transition: padding-left 0.3s ease;
}
.situation-row:last-child { border-bottom: 1px solid var(--border); }
.situation-index {
  font-family: var(--font-serif);
  font-size: clamp(2.25rem, 5vw, 3.25rem);
  font-weight: 600;
  line-height: 1;
  color: var(--iris-pop);
  opacity: 0.45;
  font-variant-numeric: tabular-nums;
  transition: opacity 0.3s ease;
}
.situation-row:hover { padding-left: 8px; }          /* subtle, not boxy */
.situation-row:hover .situation-index { opacity: 1; }
.situation-title { font-size: 1.2rem; margin-bottom: 6px; }
```
Why it helps: replaces the boxed-card monotony with confident negative space and a typographic
hook, and the hover is a refined nudge rather than a color swap.

### 3.2 NEW focal moment — a full-bleed statement band
The page has no "pause." Insert one **full-width statement section** between About and The Practice
(or reuse for the existing pull-quote). Large Fraunces, generous air, deep sage background, one
line of coral as the only saturated accent. This is the single highest-impact "this looks designed"
move.

```astro
<!-- new component: Statement.astro -->
<section class="statement">
  <div class="container">
    <p class="statement-kicker">The work, in one sentence</p>
    <blockquote class="statement-quote">
      “Coaching is not advice from above. It is a structured conversation that helps you
      hear <em>yourself</em> more clearly.”
    </blockquote>
  </div>
</section>
```
```css
.statement {
  background: var(--sage-deep);
  padding: clamp(96px, 14vw, 180px) 0;
  text-align: center;
}
.statement-kicker {
  font-size: 0.8125rem; font-weight: 600; letter-spacing: 0.08em;
  text-transform: uppercase; color: var(--clay-soft); margin-bottom: 28px;
}
.statement-quote {
  font-family: var(--font-serif);
  font-size: clamp(1.75rem, 4.2vw, 3rem);
  font-weight: 600; line-height: 1.2; letter-spacing: -0.01em;
  color: var(--paper); max-width: 18ch; margin: 0 auto;
}
.statement-quote em { color: var(--clay-soft); font-style: italic; }
```
Why it helps: breaks the cream/sage/cream rhythm with a dark, confident interlude; gives the eye
a rest and the brand a voice.

### 3.3 "The Practice" → offset (masonry-style) bento
The 2×2 grid of equal blue/paper boxes is flat. Stagger the cards vertically and vary their
fill so it reads as a composed arrangement, not a table.

```css
@media (min-width: 768px) {
  .practice-bento {
    grid-template-columns: 1fr 1fr;
    align-items: start;
    gap: 24px;
  }
  /* push the 2nd column down to create an editorial offset */
  .practice-card:nth-child(2),
  .practice-card:nth-child(4) { margin-top: 40px; }
  .practice-card {
    border: none;                       /* drop the hairline */
    box-shadow: var(--shadow-soft);     /* depth instead of outline */
    border-radius: var(--radius-panel);
    padding: 32px 28px;
  }
  .practice-card--paper { background: var(--paper); }
  .practice-card--blue  { background: var(--blue-soft); }
}
```
Optionally make card #1 a "tall" feature spanning two rows with a short intro line. Why it helps:
asymmetry + soft elevation (vs. hairline borders) instantly looks more crafted.

### 3.4 "Areas We Can Explore" → sticky heading + refined two-column list
The dotted two-column list is fine but generic. Make the left heading **sticky** while the list
scrolls (same trick already used in "For You" sidebar), and turn each item into a quiet
hover-reveal where the iris dot grows and a hairline draws in.

```css
@media (min-width: 980px) {
  .explore .container { display: grid; grid-template-columns: 360px 1fr; gap: 72px; }
  .explore-header { position: sticky; top: 120px; align-self: start; }
}
.explore-item { position: relative; padding: 26px 0 26px 22px; border-bottom: 1px solid var(--border); }
.explore-dot {
  position: absolute; left: 0; top: 32px; width: 8px; height: 8px; border-radius: 50%;
  background: var(--iris-pop); transition: transform 0.3s ease;
}
.explore-item:hover .explore-dot { transform: scale(1.6); }
.explore-item:hover .explore-item-title { color: var(--iris-pop); }
```
Why it helps: turns a static list into something that responds, and the sticky heading creates a
deliberate scroll relationship.

### 3.5 Footer → structured, weightier close
The footer is a thin centered stack of tiny text. Give it a 3-column structure on desktop, a
larger brand lockup, and a real top divider so the page *ends* rather than trails off.

```css
@media (min-width: 768px) {
  .footer-content {
    flex-direction: row; text-align: left; align-items: flex-start;
    justify-content: space-between; gap: 48px;
  }
}
.footer-name { font-size: 1.5rem; }
.site-footer { padding: 72px 0 40px; }
```
Add a small nav (Start / For You / About / Practice / Contact) in the middle column so the footer
does navigational work too.

---

## 4. Two techniques to make it feel genuinely professional

### 4.1 A subtle paper-grain / noise texture overlay
Flat color fields are the #1 reason warm "editorial" palettes look cheap on screen. A barely-there
grain adds tactility and reads as premium print. Apply a fixed, low-opacity SVG-noise layer over
the whole page (behind content, above backgrounds).

```css
/* in Layout global styles */
body::before {
  content: "";
  position: fixed; inset: 0; z-index: 0; pointer-events: none;
  opacity: 0.035;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
body > * { position: relative; z-index: 1; }
```
Tune opacity 0.025–0.05. Cost: ~0 bytes (inline), huge perceived-quality gain.

### 4.2 A unified elevation + micro-interaction system (replace hairlines)
Right now nearly every surface is a `1px rgba(ink,.14)` outline → flat and wireframe-y, and radii
are inconsistent (6 / 12 / 16 / 50%). Standardize:

```css
:root {
  --radius-sm: 8px;    /* buttons, inputs, chips */
  --radius-md: 14px;   /* cards */
  --radius-lg: 20px;   /* panels, form, feature blocks */
  --shadow-1: 0 1px 2px rgba(35,49,44,.06), 0 4px 12px rgba(35,49,44,.06);
  --shadow-2: 0 8px 28px rgba(35,49,44,.10);
  --ease: cubic-bezier(.22,.61,.36,1);
}
```
Then, project-wide:
- Cards: drop most hairline borders; use `--shadow-1`, lift to `--shadow-2` + `translateY(-2px)`
  on hover (`transition: transform .3s var(--ease), box-shadow .3s var(--ease)`).
- Buttons: add an active press (`:active { transform: translateY(1px) }`) and consistent
  `--radius-sm`.
- Links: animated underline (background-size trick) instead of a color-only hover.
- Global `:focus-visible { outline: 2px solid var(--iris-pop); outline-offset: 2px; }`.

Consistent easing + elevation across every interactive element is what separates "template" from
"designed."

> Bonus (optional): we already load Fraunces with the `opsz` axis. Add
> `font-optical-sizing: auto` and tighten display tracking (`letter-spacing: -0.02em` on the hero/
> section titles) for proper editorial type.

---

## 5. Suggested implementation order

1. ✅ Bugs 1.1 + 1.2 (done).
2. Color roles (§2) + token additions (§4.2) — foundational, touches everything.
3. Grain overlay (§4.1) — one file, instant lift.
4. Section redesigns in impact order: Statement band (3.2) → For You numerals (3.1) →
   Practice offset bento (3.3) → Explore sticky (3.4) → Footer (3.5).
5. Remaining a11y items (1.3).

Each step is independently shippable and visually verifiable in the browser.
