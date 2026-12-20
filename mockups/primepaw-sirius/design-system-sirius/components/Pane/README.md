# Pane

Dark glass over the sky: the surface everything in Sirius sits on.

- `.si-pane` is the outer sheet (rail panel, list, chat sheet, composer): `pane` fill, a `line` hairline, `radius-xl`, and the `pane-edge` shadow. Panes sit `space-3` apart so open sky shows between them.
- `.si-card` is glass on glass, for things inside a pane (a session card, a helper card, your own message): `pane-raised`, `radius-lg`, no shadow.
- A card takes a state by its edge, not by a coloured side bar: `is-wait` lights the whole edge in `sol`, `is-done` in `aurora`, `is-fail` tints the hairline `antares`.

## Rules

- Two levels only: a card never holds another card.
- Never make a pane opaque and never blur what is behind it: the stars showing through, moving, is the depth.
- The agent speaks directly on the pane in the `voice` style, with no bubble. What a person wrote goes in a card, right-aligned, in `body`.
- A card header is one row: a workspace light (an 8px dot in that workspace's colour), its name, a branch in a chip, the model in `dust`, and the state pill pushed to the right.
