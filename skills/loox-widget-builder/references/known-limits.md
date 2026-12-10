# Widget 2.0: known limits and build checklist

When a request needs something on this list, say so in the proposal, before building.

## Data the widget can't reach

- **Review Stories data** (key metric, "85% praised...", testimonials): no part shows it. Never write a
  number, a percentage or a quote from a picture into the code.
- **Category scores, review search**: no part exists.
- **The average as a number** ("4.6"): `lxrw-rating-average-text` with `rating` and `count` set; style it with `::part(value)`.
- **Product variant, video autoplay**: not in the docs. If no component page covers it, list it under "Left out".

## Behaviour Loox owns

- **A card tap always opens the Loox review popup.** Nothing inside a card can be clicked: no "Show more" link to your
  own page, no buy button. A "Show more" label is decoration only, so leave it out.
- **A page holds 1 to 50 reviews** (`reviews-limit`). Outside that range the store's setting applies (concepts.md, "Pages"). A filter that hides cards (no photo, for example) can leave a first page nearly empty: say so, and
  keep `lxrw-load-more` visible, or load at most 3 pages from a script (concepts.md, "Pages"). Never filter by
  rating: that's undecided (concepts.md).
- **Loox draws each review once.** The same card can't show twice, so a loop can't repeat the same cards side by
  side. A loop that looks endless still works: a script moves the card that leaves one edge to the other end
  (wrap-around), or the row glides back to the start. Say which one you'll build.

## Motion

Motion is the person's call; ask when unsure. Autoplay, drifting rows and loops are allowed when the person asks for them.

- A moving row needs **one shared clock for the whole row**, not one animation per card, or the cards drift apart.
- Choose start positions on purpose (staggered rows start at different offsets).

### Shopper basics: always, without asking

Anything that moves on its own or can be dragged gets all four.

1. **Stops when touched or hovered.** Motion pauses on `pointerenter` and `pointerdown`, and starts again after
   `pointerleave`, or a few seconds after the finger lifts. Also pause while the widget is off screen.
2. **A calm version for shoppers who turn motion off.** Inside `@media (prefers-reduced-motion: reduce)` (or
   `matchMedia` in a script) nothing moves on its own: the row stays still and scrolls by hand, fades replace slides.
3. **A swipe or drag never opens a review.** A card tap opens the Loox popup, so a drag that ends on a card opens it
   too. Catch the click on the container in the capture phase and cancel it if the pointer moved more than about
   6px since `pointerdown`. A plain tap, or Enter on a card from the keyboard, still opens the review:
   ```js
   let x0 = 0, y0 = 0, moved = false;
   box.addEventListener('pointerdown', e => { x0 = e.clientX; y0 = e.clientY; moved = false; });
   box.addEventListener('pointermove', e => { if (Math.hypot(e.clientX - x0, e.clientY - y0) > 6) moved = true; });
   box.addEventListener('click', e => { if (moved) { e.preventDefault(); e.stopPropagation(); moved = false; } }, true);
   ```
4. **No gaps with few reviews.** Count the cards after they draw: `lxrw-cards-changed` fires on `lxrw-reviews-list` and bubbles up, so listen on
   the widget or a wrapper around the list, not inside it. If they don't
   fill the row twice over, don't run the loop: show them still, centered. Never stretch 3 cards into a loop with
   empty space between them.

### Hover
- **Hover effects stay inside the card's box.** Loox clips the card, so a lift (`translateY`), a shadow that grows or
  a scale that passes the edge gets cut off. The docs' `lx-lift` hover clips in cards that fill their box: use a photo
  zoom inside the frame or a color change instead.
- CSS only where possible.

## Parts with traps

- **Sort button**: it can be icon-only. Give it a fixed size, about 44px.
- **Local page fonts**: it loads the merchant's Loox font when they picked one; otherwise it shows a system font, and
  the store shows its own. Check fonts on the hidden page.
- **Text size setting**: Loox's Small / Medium / Large reaches only Loox's own layouts. A custom card keeps 14px text;
  set sizes with `::part()`.
- **Reviewer name size**: the name sets its own 14px size and 20px line height, so `font-size` on a wrapper doesn't
  reach it. Use `lxrw-reviewer-name::part(name)` with `font-size` and `line-height`. A hover scale on the name also
  needs `display: inline-block`. Hover selectors start from the card: `lxrw-review-card:hover lxrw-reviewer-name::part(name)`.
- **No reviews**: design it in the store's look: a soft box in the card color, one line in the heading font
  ("No reviews yet"), and Loox's `lxrw-empty-state` inside it for the "be the first" link. Show it from the review
  count in Liquid, never from CSS like `:has(lxrw-review-card)`: the card template counts as a card, so it never shows.
- **No photo**: CSS alone (`:empty`, `:has()`) can't hide an empty photo frame; a script can (components/review-media.md, "Empty state").

- **Bento and mixed tile sizes**: Loox wraps each card in `lxrw-review-card-provider`, which has `display: contents`,
  so it takes no part in the grid. Count with the wrapper, size with the card:
  `lxrw-review-card-provider:nth-of-type(7n+1) > lxrw-review-card { grid-column: span 2; grid-row: span 2; }`.
  A span set on the wrapper itself does nothing.

## Checklist before showing a widget

Every item is checked on the screenshots, not assumed.

1. Store colors, unless the person chose the picture's colors. Fonts only through `var(--lxs-u-font-family, …)`.
2. No empty photo circles or frames.
3. The same spacing between all items.
4. Motion moves the way the person asked, with a staggered start if rows move, and has the four shopper basics.
5. No extra controls nobody asked for (Load more, arrows, dots).
6. Hover stays inside the card.
7. Phone (390px): 2 per row in a grid, the next card peeking in a carousel, no text cut off or overflowing.
8. Every card shows photo, stars and text, and the verified mark and the incentivized and rewarded labels sit next to the name.
9. Nothing made up: no numbers, quotes or names that don't come from the widget's own data.
10. One `widget-id` per widget, unchanged since the first round.
11. Every text reads clearly against what is behind it, in every state: names, stars, text, labels, buttons. Text on a photo needs a dark fade behind it.
12. Clean code before handover: no unused CSS rules, comments, repeated tokens or `!important` you don't need. Shorter code installs more reliably.

## Widget bugs we know about

- **The header's average stars can be invisible** (`lxrw-header-rate-average-icons`). In a Custom Liquid widget they take up space but
  show nothing; card stars work. Until it's fixed, say so in the hand-over instead of hiding the header.
- **A small widget leaves a big gap.** While it has reviews, the widget keeps about 335px of height (315px on
  phones). For a small button or badge, hold the root's height yourself:
  `loox-reviews-widget:has(.your-wrapper) { height: 44px; pointer-events: none; }` and `pointer-events: auto` on
  your wrapper.
- **A fixed-width popup runs off a narrow column.** Use `width: min(520px, 100%)` on the panel, inside a wrapper as
  wide as the column.
