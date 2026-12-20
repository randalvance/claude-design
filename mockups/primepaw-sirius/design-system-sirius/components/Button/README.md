# Button

Buttons are quiet outlines until one of them is the thing to do: then it is a light.

- `.si-btn`: the default. A hairline outline on glass, `starlight` label.
- `.si-btn.is-light`: the primary action, filled `sirius` with `ink-on-light`. One per pane at most. It gains `glow-sirius` on hover.
- `.si-btn.is-sol`: the action that answers something waiting on you (Answer, Allow). Only inside a card that is itself `is-wait`.
- `.si-btn.is-on`: a selected tab or filter.
- `.si-btn.is-danger`: destructive, an `antares` label on an outline. Never filled.
- `.si-btn.is-sm`: 30px high, for toolbars inside a card.
- `.si-ibtn`: a round icon button, 36px; `is-light` for send. Always give it an `aria-label`.
- `.si-switch`: a labelled switch (`role="switch"`, `aria-checked`). On, it lights in `sol`, because the switches that exist here (YOLO) hand decisions over.

Labels are sentence case, a verb first, two words where one will not do. No icons inside text buttons unless the icon is the state (a spinner star).
