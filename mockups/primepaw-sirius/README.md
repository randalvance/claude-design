# Primepaw in Sirius (night sky)

A test skin: Primepaw's chat and factory screens redrawn in **Sirius**, a night-sky design system. The screen is a window onto a sky, the UI is dark glass in front of it, and light is only used to say something. It exists to see how the look feels next to the paper diorama in `../primepaw/`; the copy and the made-up data are taken from those boards.

Live canvas: https://claude.ai/artifact/JhjasdfCuoasDj6kMdQLLD
Design system: https://claude.ai/artifact/5vAF71yx5VsCEUqdMw4P7K (mirrored here under `design-system-sirius/`)

## Boards

Three boards, each 1440 × 900, each a live demo. They render standalone from any static server (`support.js` is the DC runtime) and on the canvas.

| File | What |
|---|---|
| `Main.dc.html` | Chat: Home with Jarvis. The rail floats on open sky; the threads panel and the chat sheet are panes of dark glass. Jarvis speaks straight on the glass in Instrument Serif; your messages are cards. Session cards carry a workspace light, the branch, the model and a status pill, and the one that waits on you has its whole edge lit gold. Try: move the pointer (the three star layers shift by depth), scroll a thread (the sky drifts with it), switch threads, open a research card, press Open on a session (it shows in place with its trail as a vertical constellation, and Allow / Don't allow on the lockfile question), answer the workspace question in Onboarding banner, flip YOLO, send a message, start a New thread. The `open` tweak picks the thread it opens on. |
| `Factory.dc.html` | Factory page, Tasks. A top strip with the factory, the Overview / Tasks tabs, the slots as six lights and Stop factory. The task list shows each task's step as a small constellation, lit in its state's colour, then the queue and what merged. The open task shows its journey (one star per session it has been through), the ticket, what the agent did, and the question it waits on. Try: pick a task, filter the list, expand the activity row, press Use A or Use B (the task moves on to Implementation), Retry the blocked task, switch to Overview. |
| `FactoryOverview.dc.html` | The same page opened on Overview: four counts, the line of six steps drawn as a star chart with each task as a light above its step, and the factory ledger. Pressing a task on the chart opens it under Tasks. Same file as `Factory.dc.html` with the `view` tweak defaulting to `overview`; keep the two in step. |

Not redone here: the factory's Kanban, Floor and Settings views, and every other Primepaw page. The rail's other tiles are inert. Jarvis's portrait is a paw drawn as a five-star constellation instead of the paper pet.

## Files

- `DESIGN.md`: the system written out for agents and people: tokens in the front matter, then the rules.
- `design-system-sirius/`: the system itself. `tokens.json` is the source of truth, `tokens.css` is compiled from it, `README.md` is the brand book, `components/bundle.css` holds every `si-*` class, and each component has a `README.md` and a live `preview.html` (Starfield, Constellation, StatusStar, Button, Pane, Composer, plus the Cover). There is no script bundle: components are markup plus that stylesheet.
- `screens.css`: where the two screens place those components (the shell, the thread, the factory). Layout only; every value is a Sirius token.
- `canvas.json`: the canvas index.
- `support.js`: the DC runtime.

## The published twin

The boards here load three stylesheets by path (`design-system-sirius/tokens.css`, `design-system-sirius/components/bundle.css`, `screens.css`). On the canvas the same three are joined into one uploaded stylesheet, and each board's one `<link>` points at it; nothing else differs. After editing a stylesheet here, re-join and re-upload it before republishing the boards.

## How the parallax works

`shared` code at the top of each board's script builds the sky once from a seeded generator (170, 60 and 14 stars), so it is the same sky on every load. The pointer and the scroll position set three numbers on the root (`--px`, `--py`, `--sy`); the stylesheet moves each layer by `depth-far`, `depth-mid` and `depth-near`. Nothing re-renders, the panes never move, and under Reduce Motion the sky is still.
