# Loox AI features

AI summary, smart filters, highlights and review translations. They're paid: AI summary and smart filters come with the Convert, Unlimited and Enterprise plans; highlights and translations with those and Pro. Each has its own switch in Loox (Reviews Widget > AI features). `local_preview.py --settings-only` lists which are on as `ai_features` (translations can't be read).

**Offer them.** When one is on, use it in at least one of step 4's versions.

**When the request wants one that's off:** place it anyway; it draws nothing until it's on. Tell the person once, in plain words: "<Feature> is off on your store. Turn it on in Loox: Reviews Widget > AI features. If it isn't there, your plan may not include it: check Loox > Settings > Your plan." Never draw a stand-in with made-up text.

Loox's order inside `<loox-reviews-widget>`: header, smart filters, AI summary, reviews list. Smart filters and the summary show on the product tab only, and draw nothing when there are no reviews.

## Smart filters

A row of topic chips ("Comfort 15", with a photo) and a sort button. A tap filters the reviews to that topic and switches the AI summary to the topic's summary.

`<lxrw-smart-filters><lxrw-smart-filters-preset></lxrw-smart-filters-preset></lxrw-smart-filters>`

- The row carries the sort button, so leave `lxrw-header-sort-menu` out, or the widget shows two. Tell the person: if smart filters are turned off later, the sort goes with them.
- Tokens: `--loox-lxrw-u-smart-filters-text`, `--loox-lxrw-u-smart-filters-bg`, `--loox-lxrw-u-smart-filters-border`, `--loox-lxrw-u-smart-filters-active-text`, `--loox-lxrw-u-smart-filters-active-bg`, `--loox-lxrw-u-smart-filters-active-border`, `--loox-lxrw-u-smart-filters-radius`. Hooks on the preset: `::part(chip / chip-photo / chip-label / chip-count / divider / trigger)`.
- Chips show only in the store's language. On the local page a tap doesn't filter; check it on the hidden page.

## AI summary

A card: a title, the AI-written summary of the product's reviews, reviewer photos with an AI icon, and "Summarized by AI". It shows once Loox has written the summary, and only to shoppers who read the store's language. With `ai_summary_written` false, tell the person: "Loox hasn't written this product's summary yet. It shows up on its own, no code change."

`<lxrw-summary><lxrw-summary-preset></lxrw-summary-preset></lxrw-summary>`

- Tokens: `--loox-lxrw-u-summary-bg`, `--loox-lxrw-u-summary-text`, `--loox-lxrw-u-summary-shadow`, `--loox-lxrw-u-summary-ai-icon-bg`, `--loox-lxrw-u-summary-ai-icon-color`; corners follow `--loox-lxrw-u-card-radius`. Hooks on the preset: `::part(card / title / text / media / avatar / ai-icon / disclaimer)`.
- Own layout: `lxrw-summary-card` holding `lxrw-summary-title`, `-text`, `-media` and `-disclaimer`. Keep media and disclaimer inside the card: outside it they show "Summarized by AI" with no summary.

## Highlights

`lxrw-review-content` marks the AI-picked phrase itself: nothing to place. Style it with `::part(highlight)` or `--loox-lxrw-u-highlight-color`, `--loox-lxrw-u-highlight-background-color`, `--loox-lxrw-u-highlight-font-weight`, `--loox-lxrw-u-highlight-font-style`, `--loox-lxrw-u-highlight-text-decoration`, `--loox-lxrw-u-highlight-radius`. Product reviews only. Its sweep animation paints with `--loox-lxrw-u-review-background-color`: on text over a photo or a colored card, set that token to the card's color, or it leaves white blocks.
