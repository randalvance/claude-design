# Starfield

The sky behind every Sirius screen: three layers of stars that move by depth when the pointer crosses the screen or the main column scrolls.

## Anatomy

```html
<div class="si-root">            <!-- owns --px, --py (pointer, -1 to 1) and --sy (scroll, 0 to 1) -->
  <div class="si-sky" aria-hidden="true">
    <div class="si-layer far">…<i class="si-s"></i>…</div>     <!-- about 150 stars, 1px -->
    <div class="si-layer mid">…<i class="si-s"></i>… <svg class="si-fig">lines</svg></div>  <!-- about 50 stars, 2px, plus faint figures -->
    <div class="si-layer near">…<i class="si-s"></i>…</div>    <!-- about 12 stars, 3px, haloed -->
  </div>
  … panes …
</div>
```

Each star is an `<i class="si-s">` placed with `left` and `top` in percent. Add `warm`, `cool` or `red` to about one star in six, `b` (brighter) to a third of the far layer, and `tw` (twinkle) to about one in seven with a negative `animation-delay` so they do not blink together.

## Rules

- You provide the stars (a seeded generator, so the sky is the same on every load) and the two numbers: set `--px` and `--py` on `.si-root` from the pointer, and `--sy` from the scroll position of the main column.
- Travel comes from `depth-far`, `depth-mid` and `depth-near`. Far moves least. Never move a pane, a card or text: only the sky has depth.
- Leave a `space-3` gutter of open sky between panes, and keep panes on `pane` (glass), so the sky is seen both between and through them.
- At most two sky figures per screen, drawn with `constellation` lines in the mid layer, placed where a pane does not hold text.
- Under Reduce Motion the layers stay where they are and nothing twinkles. Stop setting the variables while it is on.
