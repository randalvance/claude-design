# Sirius

Sirius is a night-sky design system for agent tools: starlight on deep sky, depth by parallax, state by star. It is named for the Dog Star, the brightest in the sky, and was drawn first as a test skin for Primepaw's chat and factory screens.

The idea in one line: **the screen is a window onto a sky, the UI is dark glass in front of it, and light is only ever used to say something.**

## The four ideas

1. **A sky with depth.** Behind everything are three layers of stars. They move by different amounts when the pointer crosses the screen or the thread scrolls (`depth-far`, `depth-mid`, `depth-near`), so the sky reads as far away and the UI as close. Only the sky moves. See Starfield.
2. **Glass, not paper.** Surfaces are panes of dark glass (`pane`, `pane-raised`) with a 1px `line` edge. Stars show faintly through them. Panes sit `space-3` apart so a strip of open sky is always visible between them. There are no drop shadows; `pane-edge` is the only one, and it belongs to panes.
3. **Light is the accent.** Nothing is lit unless it means something. `sirius` is the primary light (the thing to press, the thing with focus, the thing working). `sol` is the only warm colour and always means "waiting on you". `antares` is failed or blocked, `aurora` is done, `comet` is planning. A glow (`glow-sirius`, `glow-sol`, …) marks the one lit thing in a pane, never a group.
4. **Constellations are progress.** Steps are stars and the lines between them are `constellation`. A pipeline, a task's journey, a session's trail are all drawn this way. See Constellation.

## Colour

One theme, Night. Grounds run `sky-000` (the void, the page) to `sky-400` (pressed). Text is `starlight`, `moonlight`, `dust`, in falling order of importance.

- Body text is `starlight` or `moonlight`. `dust` is for labels, times and hints, and fails on `sky-400`.
- A state is a light plus its wash: `sirius` on `sirius-wash`, `sol` on `sol-wash`, and so on. The wash is the pill's fill; the light is its text and star.
- Text on a lit fill is always `ink-on-light`.
- States that must be told apart also differ in shape (see StatusStar), so the palette does not carry meaning alone.
- No gradients except the single faint `sirius-wash` horizon glow built into the sky. No purple.

## Type

Three families, each with one job.

- **Instrument Serif** (`font-display`): titles, and the agent's own voice (`voice`, 19/28). If an agent said it, it is serif. If a person typed it, it never is.
- **DM Sans** (`font-sans`): everything a person reads to act: body, buttons, rows.
- **DM Mono** (`font-mono`): the atlas. `label` is 11px uppercase with 0.14em tracking, used for section names and step names the way a star chart labels its figures. `code` is for branches, keys, commands, paths and times.

All three are Google Fonts; load them with one `css2` link. There are no font files in this system.

## Writing

- Plain and specific. Say what happened and what is needed: "Waiting on you: may I run `pnpm install` to rewrite the lockfile?"
- Sentence case everywhere except `label`, which is uppercase by style, not by typing.
- States are named the same everywhere: Working, Waiting on you, Failed, Blocked, Done, Merged, Planning, Queued, Idle.
- No space puns in product copy. The sky is the look, not the vocabulary: a session is a session, not a "mission".

## Iconography

Line icons, 24px grid, 1.9px stroke, round caps and joins, drawn in `currentColor`. They sit at 16–20px. The status star is not an icon: it is a state and follows StatusStar. The Primepaw mark in this skin is a paw drawn as a five-star constellation; it is the only figure allowed outside the sky.

## Motion

Motion says what just changed, and stops. Every value is a `pace` token: `dur-quick` 150ms, `dur-base` 250ms, `dur-panel` 400ms, the `ease-out` curve for anything that enters or slides, `ease-swap` for text changing in place, `ease-spring` for the one overshoot, `move-sm` and `move-md` for travel, `blur-soft` for the blur things arrive out of.

- **Arriving.** A pane or side panel rises `move-md` out of `blur-soft` over `dur-panel`. A dialog scales up from 96% over `dur-base`. A new turn in a thread, an opened activity row or an unfolded step rises over `dur-base`. Things leave at once: nothing lingers on its way out.
- **Sliding.** The selected tab is marked by one pill that slides to the tab you pick over `dur-base`.
- **Swapping.** When a state or a count changes where it stands (Waiting on you becomes Working, 3 things become 2), the new text rises `move-sm` out of `blur-soft` over `dur-quick`.
- **Pressing.** Hover fades in over `dur-quick` and out over `dur-base`. A button dips to 97% while held. A switch knob lands with `ease-spring`; so does a badge popping in.
- **Working.** While an agent thinks, its status line carries a light sweeping across the words every 2s, and a working star pulses on 1.8s.
- **Refusing.** A field that will not accept its value shakes once, 320ms, and turns `antares`.
- **The sky.** It eases toward the pointer over 0.7s; about one star in seven twinkles on a 4.8s cycle, out of phase.

Only three things loop: twinkling stars, a working star, and the thinking sweep. Animate `transform`, `opacity` and `filter`, name the properties in every transition, and never use `transition: all`. Under Reduce Motion nothing arrives, slides, swaps, sweeps, twinkles or pulses: everything is simply where it ends up, and every state is still told by colour, shape and words.

## Building a screen

1. Root: `<div class="si-root">`, with a `.si-sky` holding the three `.si-layer`s as its first child (Starfield).
2. Lay panes (`.si-pane`) over it with `space-4` page margin and `space-3` gutters.
3. Inside a pane: the agent's words straight on the glass in `.si-voice`; everything else in `.si-card`s.
4. One `is-light` button per pane. Anything that waits on the person gets `sol`: a pill, a lit card edge, an `is-sol` button.
5. Draw every sequence as a constellation.

The classes live in `components/bundle.css` and use only the tokens in `tokens.json` (a token is `--<its name>`). There is no script bundle: components are markup plus that stylesheet. Each component's `README.md` has its rules.

## What is not here yet

A light theme, form controls beyond the search field and switch, tables, dialogs and menus. This is a first cut made to see how the look feels on two screens.
