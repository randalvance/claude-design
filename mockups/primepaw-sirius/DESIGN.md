---
name: Sirius
description: "Primepaw under a night sky: three layers of stars behind panes of dark glass, where light is only ever used to say something."
colors:
  sky-000: "#05070d"
  sky-100: "#0a0e19"
  sky-200: "#111727"
  sky-300: "#1a2237"
  sky-400: "#28324d"
  pane: "rgba(15, 20, 35, 0.66)"
  pane-raised: "rgba(26, 34, 55, 0.78)"
  veil: "rgba(5, 7, 13, 0.62)"
  line: "rgba(190, 205, 255, 0.13)"
  line-strong: "rgba(190, 205, 255, 0.26)"
  constellation: "rgba(200, 214, 255, 0.42)"
  starlight: "#eef2ff"
  moonlight: "#b9c3de"
  dust: "#8a95b3"
  sirius: "#a9c8ff"
  sirius-bright: "#d6e4ff"
  sirius-wash: "rgba(169, 200, 255, 0.11)"
  sol: "#ffd27a"
  sol-wash: "rgba(255, 210, 122, 0.12)"
  antares: "#ff7d6b"
  antares-wash: "rgba(255, 125, 107, 0.12)"
  aurora: "#62d6a6"
  aurora-wash: "rgba(98, 214, 166, 0.11)"
  comet: "#86d6ea"
  comet-wash: "rgba(134, 214, 234, 0.11)"
  ink-on-light: "#0a0e19"
typography:
  display-xl:
    fontFamily: '"Instrument Serif", "Iowan Old Style", Georgia, serif'
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.01em"
  display:
    fontFamily: '"Instrument Serif", "Iowan Old Style", Georgia, serif'
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.05
  title:
    fontFamily: '"Instrument Serif", "Iowan Old Style", Georgia, serif'
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.15
  voice:
    fontFamily: '"Instrument Serif", "Iowan Old Style", Georgia, serif'
    fontSize: "19px"
    fontWeight: 400
    lineHeight: "28px"
  heading:
    fontFamily: '"DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif'
    fontSize: "16px"
    fontWeight: 600
    lineHeight: "22px"
  body:
    fontFamily: '"DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif'
    fontSize: "15px"
    fontWeight: 400
    lineHeight: "23px"
  body-sm:
    fontFamily: '"DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif'
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "19px"
  label:
    fontFamily: '"DM Mono", ui-monospace, "SF Mono", Menlo, monospace'
    fontSize: "11px"
    fontWeight: 500
    lineHeight: "16px"
    letterSpacing: "0.14em"
  code:
    fontFamily: '"DM Mono", ui-monospace, "SF Mono", Menlo, monospace'
    fontSize: "12.5px"
    fontWeight: 400
    lineHeight: "18px"
rounded:
  radius-sm: "6px"
  radius-md: "10px"
  radius-lg: "16px"
  radius-xl: "22px"
  radius-pill: "999px"
spacing:
  space-1: "4px"
  space-2: "8px"
  space-3: "12px"
  space-4: "16px"
  space-5: "24px"
  space-6: "32px"
  space-7: "48px"
  space-8: "72px"
components:
  pane:
    backgroundColor: "{colors.pane}"
    textColor: "{colors.starlight}"
    rounded: "{rounded.radius-xl}"
  card:
    backgroundColor: "{colors.pane-raised}"
    textColor: "{colors.starlight}"
    rounded: "{rounded.radius-lg}"
    padding: "14px"
  button:
    textColor: "{colors.starlight}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.radius-md}"
    padding: "0 14px"
    height: "36px"
  button-light:
    backgroundColor: "{colors.sirius}"
    textColor: "{colors.ink-on-light}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.radius-md}"
    padding: "0 14px"
    height: "36px"
  button-sol:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.ink-on-light}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.radius-md}"
    padding: "0 14px"
    height: "36px"
  button-danger:
    textColor: "{colors.antares}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.radius-md}"
    padding: "0 14px"
    height: "36px"
  button-sm:
    textColor: "{colors.starlight}"
    rounded: "{rounded.radius-md}"
    padding: "0 10px"
    height: "30px"
  icon-button:
    textColor: "{colors.moonlight}"
    rounded: "{rounded.radius-pill}"
    width: "36px"
    height: "36px"
  pill-working:
    backgroundColor: "{colors.sirius-wash}"
    textColor: "{colors.sirius}"
    rounded: "{rounded.radius-pill}"
    padding: "0 10px 0 8px"
    height: "24px"
  pill-waiting:
    backgroundColor: "{colors.sol-wash}"
    textColor: "{colors.sol}"
    rounded: "{rounded.radius-pill}"
    padding: "0 10px 0 8px"
    height: "24px"
  pill-failed:
    backgroundColor: "{colors.antares-wash}"
    textColor: "{colors.antares}"
    rounded: "{rounded.radius-pill}"
    padding: "0 10px 0 8px"
    height: "24px"
  pill-done:
    backgroundColor: "{colors.aurora-wash}"
    textColor: "{colors.aurora}"
    rounded: "{rounded.radius-pill}"
    padding: "0 10px 0 8px"
    height: "24px"
  pill-planning:
    backgroundColor: "{colors.comet-wash}"
    textColor: "{colors.comet}"
    rounded: "{rounded.radius-pill}"
    padding: "0 10px 0 8px"
    height: "24px"
  badge:
    backgroundColor: "{colors.sol}"
    textColor: "{colors.ink-on-light}"
    rounded: "{rounded.radius-pill}"
    height: "18px"
  chip:
    backgroundColor: "{colors.sky-200}"
    textColor: "{colors.moonlight}"
    typography: "{typography.code}"
    rounded: "{rounded.radius-sm}"
    padding: "1px 7px"
  field:
    backgroundColor: "{colors.sky-100}"
    textColor: "{colors.starlight}"
    rounded: "{rounded.radius-md}"
    padding: "0 12px"
    height: "36px"
  row-selected:
    backgroundColor: "{colors.sirius-wash}"
    textColor: "{colors.starlight}"
    rounded: "{rounded.radius-md}"
    padding: "10px 12px"
  composer:
    backgroundColor: "{colors.pane-raised}"
    textColor: "{colors.starlight}"
    typography: "{typography.body}"
    rounded: "{rounded.radius-xl}"
    padding: "12px 12px 10px"
  voice:
    textColor: "{colors.starlight}"
    typography: "{typography.voice}"
  title:
    textColor: "{colors.starlight}"
    typography: "{typography.title}"
  label:
    textColor: "{colors.dust}"
    typography: "{typography.label}"
---

# Design System: Sirius

Mirrors `design-system-sirius/tokens.json` (Sirius v1), which has one theme, Night. When this file and the token file disagree, regenerate this file from the tokens. In the boards the tokens are CSS variables (`--sky-000`, `--sirius`, `--depth-far` and so on) from `design-system-sirius/tokens.css`; the component classes are the `si-*` rules in `design-system-sirius/components/bundle.css`; `screens.css` only places them. The front matter leaves out what its shape cannot hold: the glow and edge shadows and the three parallax depths, which are listed under Elevation & Depth.

## Overview

**Creative North Star: "A Window onto the Night Sky"**

The screen is a window, and behind it is a sky with real depth: three layers of stars that move by different amounts as the pointer crosses the screen or a thread scrolls. In front of the sky the UI is dark glass, panes with a hairline edge that the stars show faintly through. On the glass, light is the only accent, and nothing is lit unless it means something: the thing to press, the thing with focus, the thing working, the thing that waits on you. Anything that happens in steps is drawn the way a star chart draws a figure, as stars joined by lines.

The mood is quiet, deep and exact. Quiet: most of the screen is near-black and most text is a soft blue-white; at rest there is one lit thing per pane. Deep: the sky is far and the glass is near, and the gap between them is felt every time the pointer moves. Exact: labels are set like an atlas, in spaced uppercase mono; times, keys and branches are mono; every state has one name, one colour and one shape.

Sirius is explicitly not a space-themed toy (no rockets, planets, "missions" or "launches" in the copy; the sky is the look, not the vocabulary), not dark-mode neon (no purple, no blue-to-purple gradient, no glow used as decoration), and not flat dark SaaS (opaque grey cards, a drop shadow under everything, one sans for every voice).

**Key Characteristics:**
- A sky in three layers behind everything; only the sky moves, the glass never does.
- Glass, not paper: translucent panes `space-3` apart, so open sky always shows between and through them.
- Light means something: `sirius` for primary, focus and working; `sol` only ever for "waiting on you"; `antares` failed; `aurora` done; `comet` planning.
- State by star: every state differs in shape as well as colour.
- Constellations are progress: steps are stars, the links between them 1px lines.
- Three voices: Instrument Serif when an agent speaks and for titles, DM Sans for what a person reads to act, DM Mono for the atlas.

## Colors

A near-black sky in five steps, two glass fills, three text tones, and five lights each with a wash. The grounds and text carry the hierarchy; the lights carry meaning and nothing else.

### Primary
The primary light, the blue-white of the Dog Star.
- **Sirius** (`sirius`, #a9c8ff): the primary button's fill, the focus ring, links, the working state, the active rail item, the current step star.
- **Sirius Bright** (`sirius-bright`, #d6e4ff): Sirius on hover or pressed, and the core of a lit star.
- **Sirius Wash** (`sirius-wash`, rgba(169, 200, 255, 0.11)): the fill behind a working pill, the selected row and the selected tab, and the one faint horizon glow built into the sky.

### Secondary
The one warm colour on screen.
- **Sol** (`sol`, #ffd27a): waiting on you. Badges, the attention count, the edge of a card that waits, the Answer and Allow buttons, a switch that hands decisions over (YOLO) when it is on.
- **Sol Wash** (`sol-wash`, rgba(255, 210, 122, 0.12)): the fill behind a waiting pill and a chosen option.

### Tertiary
The other states.
- **Antares** (`antares`, #ff7d6b) on **Antares Wash**: failed and blocked; the label of a destructive button.
- **Aurora** (`aurora`, #62d6a6) on **Aurora Wash**: done, merged, checks pass.
- **Comet** (`comet`, #86d6ea) on **Comet Wash**: planning and informational states; the second workspace colour.
- **Ink on Light** (`ink-on-light`, #0a0e19): text and icons on any lit fill. 7:1 or better on each.

### Neutral
- **The sky** (`sky-000` #05070d, `sky-100` #0a0e19, `sky-200` #111727, `sky-300` #1a2237, `sky-400` #28324d): the void behind the stars, then opaque grounds for fields and menus, raised surfaces and chips, hover, and pressed or unlit tracks.
- **Glass** (`pane` rgba(15, 20, 35, 0.66), `pane-raised` rgba(26, 34, 55, 0.78)): every pane, and every card on a pane. `veil` rgba(5, 7, 13, 0.62) is the scrim behind a dialog.
- **Lines** (`line` 13%, `line-strong` 26%, `constellation` 42%, all of a pale blue-white): the hairline, the stronger edge, and the line that joins two stars.
- **Text** (`starlight` #eef2ff, `moonlight` #b9c3de, `dust` #8a95b3): primary, secondary, muted. 16:1, 10:1 and 6:1 on `sky-200`.

### Named Rules
**The Lit Thing Rule.** A colour that is not a ground, a line or a text tone is a light, and a light always means a state or the one primary action. If it means nothing, it is `starlight`, `moonlight` or `dust`.

**The Sol Rule.** `sol` appears only on what is yours to act on. Never as decoration, never as a brand colour, never for a warning that needs no answer.

**The Wash Rule.** A state is its light plus its wash: the wash fills, the light is the text, the star and (at about a third strength) the border.

**The Dust Rule.** `dust` is for labels, times and hints on `sky-000` to `sky-300` and on glass. It fails on `sky-400` (4.3:1); use `moonlight` there.

## Typography

**Display Font:** Instrument Serif (with Iowan Old Style, Georgia, serif)
**Body Font:** DM Sans (with system-ui, sans-serif)
**Label/Mono Font:** DM Mono (with ui-monospace, SF Mono, Menlo, monospace)

**Character:** Three faces with one job each. The serif is the agent's voice and the titles: tall, light and a little formal against the dark. The sans is everything a person reads to act on. The mono is the atlas: small spaced capitals that label things the way a star chart labels its figures, and plain mono for anything literal. All three are Google Fonts loaded with one `css2` link; the system ships no font files.

### Hierarchy
- **Display XL** (Instrument Serif 400, 64px, line-height 1, -0.01em): the empty-state greeting and the cover. One per screen.
- **Display** (Instrument Serif 400, 40px, line-height 1.05): the headline of an overview page.
- **Title** (Instrument Serif 400, 26px, line-height 1.15): sheet titles: the open thread, the open task.
- **Voice** (Instrument Serif 400, 19px on 28px): an agent speaking. Italic at the same size for "thinking".
- **Heading** (DM Sans 600, 16px on 22px): card and section headings.
- **Body** (DM Sans 400, 15px on 23px): what a person wrote, and running copy.
- **Body small** (DM Sans 400, 13px on 19px; 600 for button labels and row titles at 14px): second lines, summaries, buttons.
- **Label** (DM Mono 500, 11px on 16px, uppercase, 0.14em): section names, step names, column heads; `dust` or a light.
- **Code** (DM Mono 400, 12.5px on 18px): branches, ticket keys, commands, paths, times.

### Named Rules
**The Voice Rule.** If an agent said it, it is serif and sits straight on the glass with no bubble. If a person typed it, it is never serif and it sits in a card.

**The Atlas Rule.** Uppercase exists only in the `label` style, by style and not by typing. Everything else is sentence case, verb first on buttons.

**The Literal Rule.** Anything that could be pasted into a terminal or a tracker (a branch, a key, a command, a path, a time) is mono.

**The Plain Words Rule.** No space puns in product copy. A session is a session. States are named the same everywhere: Working, Waiting on you, Failed, Blocked, Done, Merged, Planning, Queued, Idle.

## Layout

The page is the sky with panes laid over it. `space-4` (16px) of open sky runs around the panes on three sides; on the left a `space-8` (72px) rail of 44px icon tiles floats directly on the sky with no pane under it, its active tile marked by a small lit dot at the edge. Beside it sit a 312px side pane (336px on the factory) and the main sheet filling the rest, `space-3` (12px) apart so a strip of sky is always visible between them. Each pane scrolls on its own; the page does not.

Inside the main sheet: a header row (`space-4` by `space-5`) with a serif title, then the thread in one column at most 780px wide, centred, with 44px kept at its left for the agent's portrait, turns `space-4` apart; then the composer pinned at the foot, the same width. An overview page uses a wider column (1000px) with `space-3` between cards.

Density is compact but not tight: rows pad 10px by 12px, cards 14px, buttons are 36px tall (30px small), icon buttons 36px round, pills 24px, fields 36px. Rail tiles are 44px.

Under 900px the rail turns into a strip across the top, the side pane stacks above the sheet, the four overview cards go two by two, and the portrait gutter goes.

## Elevation & Depth

Depth is not shadow. It comes from two things: the parallax of the sky, and translucency. There are exactly three planes.

1. **The sky.** Three star layers on `sky-000`, each travelling at most its depth as the pointer goes edge to edge: `depth-far` 8px (about 170 stars, 1.5px, the dimmest), `depth-mid` 20px (about 60 stars, 2.5px, plus at most two faint sky figures drawn in `constellation`), `depth-near` 44px (about 14 stars, 3.5px, each with a `halo`). Far moves least, so it reads as furthest. Scrolling the main column drifts the layers the same way. The layers ease toward their place over 0.7s.
2. **Glass.** Panes (`pane`) and the cards on them (`pane-raised`). Two levels only. They never move and are never blurred or made opaque, because the stars moving underneath them are the depth.
3. **Light.** Glows on the glass, which mark a state and cast nothing.

### Shadow Vocabulary
- **Pane edge** (`pane-edge`, `inset 0 1px 0 rgba(214, 228, 255, 0.07), 0 24px 60px rgba(0, 0, 0, 0.45)`): the one shadow in the system. A faint lit top edge and a soft fall-off so glass separates from the sky. Panes only.
- **Sirius glow** (`glow-sirius`, `0 0 0 1px rgba(169, 200, 255, 0.5), 0 0 22px rgba(169, 200, 255, 0.32)`): the primary button on hover, the composer with focus, the current step star.
- **Sol glow** (`glow-sol`, `0 0 0 1px rgba(255, 210, 122, 0.5), 0 0 22px rgba(255, 210, 122, 0.28)`): a card or button that waits on you.
- **Antares glow** (`glow-antares`, `0 0 0 1px rgba(255, 125, 107, 0.45), 0 0 18px rgba(255, 125, 107, 0.22)`): a failed or blocked card, on hover only.
- **Aurora glow** (`glow-aurora`, `0 0 0 1px rgba(98, 214, 166, 0.45), 0 0 18px rgba(98, 214, 166, 0.2)`): a finish report.
- **Halo** (`halo`, `0 0 6px rgba(238, 242, 255, 0.8)`): a near-layer star. Never on UI.

### Named Rules
**The Still Glass Rule.** Only the sky has parallax. A pane, a card, text or an icon never moves with the pointer.

**The One Glow Rule.** At rest a pane has at most one glowing thing. A glow marks the single lit item, never a group, and never decorates.

**The Edge Not Bar Rule.** A card takes a state by lighting its whole edge (`is-wait`, `is-done`, `is-fail`), never by a coloured bar down one side.

## Shapes

Soft rectangles and true circles. Corners grow with the surface: `radius-sm` 6px on chips and tags, `radius-md` 10px on buttons, rows and inputs, `radius-lg` 16px on cards, `radius-xl` 22px on panes and the composer, `radius-pill` on pills, badges and round icon buttons. A person's own message is a card with three `radius-lg` corners and a `radius-sm` corner at the bottom right. Every line is 1px: hairlines, borders and constellation links alike.

The star is the system's one drawn shape, and it changes with state:

| State | Light | Shape |
|---|---|---|
| Working, in flight | `sirius` | four-point star, pulsing |
| Waiting on you | `sol` | four-point star in a ring |
| Failed, blocked | `antares` | the star turned 45°, a cross |
| Done, merged | `aurora` | a settled disc |
| Planning, to plan | `comet` | a diamond |
| Idle, queued, off | `dust` | a hollow ring |

### Named Rules
**The Shape and Colour Rule.** No state is told by colour alone. The star is `aria-hidden` and the state is always also written in words beside it.

**The Hairline Rule.** Never thicken a line and never dash one. Emphasis comes from light, not weight.

## Components

### Buttons
`.si-btn` is a hairline outline on glass with a `starlight` label, 36px tall, `radius-md`; hover fills `sky-300`. `is-light` is the primary action, filled `sirius` with `ink-on-light`, one per pane at most, and it gains `glow-sirius` on hover. `is-sol` answers something that waits on you (Answer, Allow, Open on a waiting session) and lives only inside or beside a waiting card. `is-on` is a selected tab or filter (`sirius-wash`, `sirius` edge). `is-danger` is an `antares` label on an outline, never filled. `is-sm` is 30px for toolbars inside a card.

### Icon Buttons
`.si-ibtn` is 36px round with a `line` edge and a `moonlight` icon; `is-light` for send, dimmed to 55% until there is text. Always labelled for assistive tech.

### Toggles
`.si-switch` is a labelled pill (`role="switch"`): a 22px track, an 8px knob, the name in spaced mono. On, it lights `sol` when it hands a decision over (YOLO, an ask-me-before gate); add `is-calm` for an ordinary on/off, which lights `sirius`.

### Panes and Cards
`.si-pane` is the outer sheet: `pane` fill, `line` edge, `radius-xl`, `pane-edge`. `.si-card` is glass on glass: `pane-raised`, `radius-lg`, no shadow. A card never holds a card. A card header is one row: a workspace light (an 8px glowing dot), the workspace name, the branch in a chip, the model in `dust`, and the state pill pushed right.

### Status
`.si-star` alone where space is tight (a list row), `.si-pill` (star plus word on the state's wash, 24px) where the state is the point. `.si-badge` is an 18px `sol` count of things waiting on you and nothing else. `.si-slots` shows capacity as a row of 8px lights: lit `sirius-bright` in use, `sol` waiting, `sky-400` free.

### Constellation
`.si-const` is an inline row of `.si-node` stars with a `.si-link` between each pair: hollow to come, filled `moonlight` when past, lit and haloed when current (in `sirius`, or in the state's colour). `.si-trail` is the same idea turned vertical: a star, a verb in `label`, the detail in `code`, a time, with a spine between stars. At full size (the factory line) alternate stars sit higher and lower so the figure reads as a constellation and not a progress bar, each labelled in `label`, with tasks as small lights above their step. A constellation in the UI always encodes real steps and carries a text alternative.

### Inputs and Fields
`.si-field` is a 36px opaque field on `sky-100` with a `line` edge; with focus the edge turns `sirius` over a `sirius-wash` ring. The composer is a pane of its own at the foot of the sheet: the textarea has no border, the whole pane takes `glow-sirius` with focus, and one row of tools sits under the text (model with effort bars, context left as a chip, the YOLO switch, a hint in mono, mic, send). Placeholders are `dust` and say who is listening.

### Navigation
The rail is icons on open sky, 44px tiles, `dust` at rest and `starlight` on hover; the active tile is `sirius-bright` with a 5px lit dot at the screen edge. `.si-row` is a list row: clear at rest, `sky-300` on hover, `sirius-wash` with a `sirius` edge when selected. Tabs are `si-btn` without a border until selected.

### Signature pieces
- **Starfield** (`.si-sky`, `.si-layer.far|mid|near`, `.si-s`): the sky itself. Stars come from a seeded generator so the sky is the same on every load; about one in six is tinted `sol`, `sirius` or `antares`, and about one in seven twinkles, out of phase.
- **The paw**: the Primepaw mark in this skin, a paw drawn as a five-star constellation. It is Jarvis's portrait and the only figure allowed outside the sky.
- **The question card**: a waiting card with a `sol` edge, the question as a heading, options as radio rows (the chosen one on `sol-wash`), and one `is-sol` button.

### Motion
Motion says what just changed, and stops. Every value is a token in the `pace` family of `tokens.json` (the front matter has no place for them): `dur-quick` 150ms, `dur-base` 250ms, `dur-panel` 400ms, `ease-out` cubic-bezier(0.22, 1, 0.36, 1), `ease-swap` ease-in-out, `ease-spring` cubic-bezier(0.34, 1.56, 0.64, 1), `move-sm` 4px, `move-md` 8px, `blur-soft` 2px.

- **Arriving.** A pane or side panel rises `move-md` out of `blur-soft` over `dur-panel` on `ease-out`. A dialog scales up from 96% over `dur-base`. A new turn, an unfolded activity row or step rises over `dur-base`. Things leave at once.
- **Sliding.** The selected tab is one pill (`.tabpill`) that slides under the tab you pick over `dur-base`.
- **Swapping.** A state or count that changes where it stands (`.si-swap-in`) rises `move-sm` out of `blur-soft` over `dur-quick` on `ease-swap`.
- **Pressing.** Hover fades in over `dur-quick` and out over `dur-base`; a button dips to 97% while held; a switch knob and a badge land with `ease-spring`.
- **Working.** A thinking line (`.si-shimmer`) carries a light sweeping across its words every 2s; a working star pulses on 1.8s.
- **Refusing.** A field that will not take its value shakes once over 320ms and turns `antares`.
- **The sky.** It eases over 0.7s on cubic-bezier(.2, .7, .2, 1); stars twinkle on a 4.8s cycle.

Three things loop and nothing else: twinkling stars, a working star, the thinking sweep. Animate `transform`, `opacity` and `filter`, name the properties in every transition, never `transition: all`. Under `prefers-reduced-motion` nothing arrives, slides, swaps, sweeps, twinkles or pulses, and the pointer and scroll stop setting the parallax variables.

## Do's and Don'ts

### Do:
- **Do** start every screen with `.si-root` and a `.si-sky` holding the three layers, then lay panes over it with `space-4` around and `space-3` between.
- **Do** keep panes on `pane` and cards on `pane-raised`, so the stars show through and the parallax is visible under the UI.
- **Do** use one `is-light` button per pane, and reserve `sol` (pill, lit edge, `is-sol` button, badge) for what waits on the person.
- **Do** pair every state colour with its star shape and its word.
- **Do** draw every sequence (a pipeline, a task's journey, what a session did) as a constellation, with a text alternative.
- **Do** set an agent's words in the serif straight on the glass, a person's words in a card in the sans, and anything literal in mono.
- **Do** label sections in the `label` style and keep everything else sentence case.
- **Do** keep text at 4.5:1: `starlight` or `moonlight` for copy, `dust` only for labels, times and hints and never on `sky-400`.
- **Do** respect `prefers-reduced-motion`: a still sky, no twinkle, no pulse, every state still readable.

### Don't:
- **Don't** move a pane, a card, text or an icon with the pointer; only the sky has depth.
- **Don't** blur what is behind a pane or make a pane opaque.
- **Don't** add a drop shadow to anything but a pane, and don't use a glow as decoration or on more than one thing in a pane.
- **Don't** mark a card's state with a coloured bar down one side; light its edge.
- **Don't** use `sol` for anything that is not the person's to act on, and don't introduce purple or a blue-to-purple gradient.
- **Don't** put a card inside a card, or the agent's words inside a bubble.
- **Don't** draw a constellation over content for effect; free-standing figures belong in the sky, at most two per screen, where a pane holds no text.
- **Don't** thicken or dash a line, and don't type labels in capitals.
- **Don't** write space puns into product copy: no missions, launches or orbits for sessions and tasks.
- **Don't** rely on colour alone, and don't let anything loop except a twinkling star, a working star and the thinking sweep.
- **Don't** animate an exit, use `transition: all`, or hard-code a duration or curve outside the `pace` tokens.
