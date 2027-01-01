# This Machine Learning Business

A self-contained HTML5 slide deck for an introduction to machine learning.

Open `index.html` in a modern browser. Use the on-screen arrows, the left and
right arrow keys, or Page Up and Page Down to reveal slide content and
captions one step at a time. Go back to revisit the previous step; Home and
End jump to the first and last slides. Slides are also available as a
vertically scrolling page. Without JavaScript, all captions are visible.

Slides use a 16:9 frame that fits the screen, with letterboxing on other
aspect ratios. If slide content exceeds the frame, scroll within the slide to
read it.

The deck uses only local images and browser-native HTML, CSS and JavaScript.
There is no build step or third-party runtime dependency.

## Building and migrating HTML5 decks

Use `index.html` as a working reference when converting a Reveal.js deck or
starting a new browser-native deck. This approach trades framework features
for a portable document that can be opened locally without a build or network
access. It is not a general replacement for every Reveal.js feature: inventory
the source deck's content and interactions first, and explicitly decide what
to preserve or adapt.

### Structure and captions

- Keep slides in a `<main class="slides">`, with one `<section class="slide">`
  per slide, a unique stable `id`, and an accessible name via
  `aria-labelledby` or `aria-label`. Preserve slide order, text, images, links,
  attribution and meaningful image `alt` text when migrating. Keep assets
  local if offline use is required.
- Put supplemental narration in short paragraphs within a `.captions` container
  on each slide. Mark each paragraph `class="fragment"` to reveal it one step
  at a time. These are manually advanced explanatory captions, not timed
  captions for recorded audio. Retain the original message and clearly label
  later updates rather than silently presenting them as original material.
- The script reveals *all* `.fragment` elements on the current slide in
  document order and hides them in reverse order. Thus slide-content fragments
  before the caption container appear before its captions, not in alternating
  pairs. The caption CSS overlays paragraphs and displays only the most
  recently revealed caption. Keep the markup and intended reveal order aligned.
- Content is visible by default; only the `.js` class added by the script hides
  unrevealed fragments. Preserve this progressive enhancement and the print
  rules that show every fragment and caption, so the document remains readable
  without JavaScript and on paper.

### Layout and navigation

- The CSS fits a 16:9 frame into the viewport, letterboxes other aspect ratios,
  uses container-relative sizing, and lets an overflowing slide scroll. Slides
  remain a vertically scrollable document rather than a fixed overlay.
- The labelled navigation buttons and keyboard controls reveal or hide
  fragments before moving between slides. Home and End go to the first and
  last slide; Space also advances. The intersection observer tracks the visible
  slide and updates the count and URL hash, allowing slide links and scrolling
  to work together. Keep slide IDs unique and stable when changing the deck.
- Use semantic headings and controls, descriptive links and image alternatives,
  and preserve reduced-motion and print support. Test keyboard interactions
  with links and buttons as well as slide navigation.

### Verify a new or migrated deck

1. Compare every slide, asset, link, attribution and intended reveal sequence
   against the source; check the explanatory captions for accuracy.
2. Open the file directly in a modern browser. Exercise arrows, Page Up/Down,
   Space, Home/End, on-screen buttons, scrolling, and a slide URL hash; check
   forward and backward fragment steps and the first/last-slide controls.
3. Check narrow, wide and short viewports, including overflow within a slide;
   verify keyboard access, readable text and reduced-motion behavior.
4. Disable JavaScript and check that all content and captions remain visible.
   Check print preview for all slides and captions without navigation controls.

There is no automated deck test suite or build step in this repository; repeat
these checks after changes instead of assuming another deck has the same
behavior.
