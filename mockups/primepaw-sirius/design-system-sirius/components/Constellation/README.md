# Constellation

Progress drawn as stars joined by lines: a step that is done is a lit star, the current step glows, and steps to come are hollow.

## Parts

- `.si-const`: an inline row of `.si-node` stars with a `.si-link` between each pair. Use it on a task row, one per task.
- `.si-node`: hollow by default. `is-past` fills it with `moonlight`. `is-now` makes it the current step, lit in `sirius`; add `is-wait`, `is-fail`, `is-plan` or `is-done` to light it in that state's colour instead.
- `.si-link`: add `is-past` to every link up to and including the one that reaches the current star.
- `.si-trail`: the same idea turned vertical, for a list of what a session did. Each `<li>` is a star, a verb in the label style, the detail in `code`, and a time.

## Rules

- A constellation is never decoration over content: in the UI it always encodes real steps. Free-standing figures belong to the Starfield.
- Give the row a text alternative: `role="img"` and an `aria-label` such as "Step 3 of 6: Implementation".
- At full size, offset alternate stars vertically so the figure reads as a constellation and not a progress bar, and label each star in the `label` style.
- Links are 1px `constellation`. Never thicken them, never dash them.
