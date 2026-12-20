# Primepaw in Sirius (night sky)

A test skin: Primepaw's chat and factory screens redrawn in **Sirius**, a night-sky design system. The screen is a window onto a sky, the UI is dark glass in front of it, and light is only used to say something. It exists to see how the look feels next to the paper diorama in `../primepaw/`; the copy and the made-up data are taken from those boards.

Live canvas: https://claude.ai/artifact/JhjasdfCuoasDj6kMdQLLD
Design system: https://claude.ai/artifact/5vAF71yx5VsCEUqdMw4P7K (mirrored here under `design-system-sirius/`)

## Boards

Fifteen boards, each 1440 × 900, each a live demo: one board per page, with a page's states and its list and detail views folded into the one board. They render standalone from any static server (`support.js` is the DC runtime) and on the canvas. The rail links every page to every other.

| File | What |
|---|---|
| `Main.dc.html` | Chat: Home with Jarvis. The threads panel and the chat sheet are panes of dark glass; Jarvis speaks straight on the glass in Instrument Serif and your messages are cards. Try: move the pointer (the three star layers shift by depth), scroll a thread, switch threads, open a research card, press Open on a session (it shows in place with its trail and Allow / Don't allow), answer the workspace question in Onboarding banner, flip YOLO, send a message, start a New thread. The `open` tweak picks the thread it opens on. |
| `Factory.dc.html`, `FactoryOverview.dc.html` | The factory page, one file built twice with the `view` tweak defaulting to `tasks` or `overview`; keep the two in step. Tabs: Overview (four counts, the line of six steps as a star chart with each task a light above its step, the ledger), Tasks (the list with each task's step as a small constellation, its journey, chat and the question it waits on), Kanban (the line as six columns) and Settings (slots, steps, what to ask before, how often the curator wakes). |
| `Sessions.dc.html` | Sessions grouped by workspace, child sessions hung under the one that started them. One open: activity rows that unfold into a trail, a permission slip (Allow once, Allow for this session, Deny), and side panels for todos, pull requests, git changes and background tasks. |
| `ActionCenter.dc.html` | Everything that waits on you: the factories strip, then tabs for questions to answer (question sheets and permission slips), blocked tasks, PRs to approve and finish reports. Handling a card removes it and the counts follow. |
| `Workspaces.dc.html` | The list, one workspace open to edit (light, folders, extra context, board, agents, skills), and the New workspace sheet with a clone in progress. |
| `Memory.dc.html` | Global, workspace and agent facts in sections, with pinning, forgetting, adding, and the 4 KB budget. |
| `Settings.dc.html` | Agents, Skills and MCP servers, each with a detail panel: an agent's prompt and model, a skill's command and instructions, a server's tools, sign-in and recent calls. |
| `Notes.dc.html` | The notes repo: a file tree with git marks and tags, a note in Edit, Read and Source modes with outline, links and backlinks, and the graph drawn as a constellation. |
| `Artifacts.dc.html` | Pinned artifacts with thumbnails (markdown, web page, image) or a kind stamp, filters by kind, a full-size panel, Unpin and Undo. |
| `Workflows.dc.html` | The schedule: one row per workflow with past runs and the next run on a lane from Thursday to Monday, grouped by Needs you, Running now, On a schedule, Paused; the open workflow's switch, steps and run history. |
| `Tasks.dc.html` | One person's list as a tree: groups hold tasks, a task can wait on others (a count, done over total), and the open task's slip sets its status. |
| `Ideas.dc.html` | The idea board: notes you can drag, tied to the notes under them with a line, todos you can tick, three boards. |
| `Kanban.dc.html` | The boards list, one board open in three columns with a card panel, and a dependencies view as trails. |
| `Setup.dc.html` | The six-step checklist with Meet your Main Agent: a name (it shakes if left empty), five characters each drawn as a small constellation, the model, Create. |

Folded in or left out, against `../primepaw/`: dark twins (Sirius is night only); the study boards (Session top variations, Compacting, Loading, Jarvis, Pets); the factory Floor; the full workflow editor; the Notes setup screen. The PRs rail tile is inert because there is no PRs board to work from. Notes, Tasks, the Idea board, three workflows, the MCP servers beyond GitHub and a few sessions carry new made-up content in the same spirit; the rest reuses the diorama's.

## Files

- `DESIGN.md`: the system written out for agents and people: tokens in the front matter, then the rules.
- `design-system-sirius/`: the system itself. `tokens.json` is the source of truth, `tokens.css` is compiled from it, `README.md` is the brand book, `components/bundle.css` holds every `si-*` class, and each component has a `README.md` and a live `preview.html` (Starfield, Constellation, StatusStar, Button, Pane, Composer, plus the Cover). There is no script bundle: components are markup plus that stylesheet.
- `screens.css`: where the screens place those components (the shell, the thread, the factory, and the page patterns the other boards share). Every value is a Sirius token.
- `canvas.json`: the canvas index.
- `support.js`: the DC runtime.

## The published twin

The boards here load three stylesheets by path (`design-system-sirius/tokens.css`, `design-system-sirius/components/bundle.css`, `screens.css`). On the canvas the same three are joined into one uploaded stylesheet, and each board's one `<link>` points at it; nothing else differs. After editing a stylesheet here, re-join and re-upload it before republishing the boards.

## How the motion works

**Parallax.** Shared code at the top of each board's script builds the sky once from a seeded generator (170, 60 and 14 stars), so it is the same sky on every load. The pointer and the scroll position set three numbers on the root (`--px`, `--py`, `--sy`); the stylesheet moves each layer by `depth-far`, `depth-mid` and `depth-near`. Nothing re-renders and the panes never move.

**Transitions.** Patterns taken from transitions.dev and re-cut for Sirius, with every value a `pace` token: panes and side panels rise out of a slight blur (400ms), a dialog scales up from 96% (250ms), the selected tab is one pill that slides to the tab you pick (250ms), a state or count that changes in place swaps through a 4px rise and a 2px blur (150ms), buttons dip while held and fade in faster than they fade out, a thinking line carries a light sweeping across its words, and a refused field shakes once. Two small functions at the end of the shared script, `motionMount` and `motionSync`, run after each render to place the pill and to swap changed text; everything else is CSS. Only entrances animate: things leave at once.

Under Reduce Motion the sky is still and nothing arrives, slides, swaps, sweeps or pulses.
