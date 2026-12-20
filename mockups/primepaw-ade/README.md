# Primepaw ADE (honeypot system)

Primepaw's chat and factory areas, redrawn from the paper diorama in `mockups/primepaw/` in the
Primepaw design system that `randalvance/honeypot` ships (`design-system/` there, `design-systems/primepaw/` here).
Dark Modern, the system's default theme, only. The screens, their features and the made-up data are the
diorama's; the look is the editor's: dense, quiet, borders before shadows, Geist and JetBrains Mono, Lucide icons.

Live canvas: https://claude.ai/artifact/G6iQ8QSX3soGfDk3QTizBw

## Boards

| File | Diorama source | What |
|---|---|---|
| `Main.dc.html` | `Diorama.dc.html` | The chat shell: a 48px icon rail (the twelve areas, with the Action Center, Sessions and PRs counts), the sessions list grouped by workspace with child sessions on a stem, and the open session, ORB-272: header with the agent, harness, linked task and the side-panel icons, a thread with two turn capsules, the agent's note, a tool approval, and the composer (model and effort, context gauge, YOLO, folder, branch, mic, send). Capsules fold, the approval can be answered and undone, and YOLO approves a waiting approval. |
| `Factory.dc.html` | `DioramaFactory.dc.html` | Every factory at a glance: Pause all factories, one card per factory (name, board link, state, its switch, five counts, the steps that are on) and New factory with the boards that have none. The switches work and change each state badge. |
| `FactoryTasks.dc.html` | `DioramaFactoryPage.dc.html` | One factory, Tasks view: the factory selector and the Overview, Tasks and Kanban views in the bar; the tasks at work as cards with a step track, then Queue and Done; the picked task's session beside it with a question card and the session's composer. The question's options can be picked. |
| `FactoryOverview.dc.html` | `DioramaFactoryOverview.dc.html` | One factory, Overview: four count cards, the Factory ledger and the Tasks table. Static. |
| `atoms.css` | | The look of the `@primepaw/ui` parts the boards use (button, badge, status dot, avatar, entity icon, input, switch, tabs, section, row, rail), written on the system's tokens. |
| `canvas.json` | | Canvas index (frames, order, the title note, the installed design system). |

## Notes

- The boards load `ds/primepaw/tokens.css` (a symlink to `design-systems/primepaw`) and `atoms.css`. They do not mount
  the real components: the system's `components/bundle.js` is built for React 19 and a Design canvas artboard runs
  React 18, so the parts are markup in the system's tokens and type classes.
- `badge warning`, `badge success` and `badge info` in `atoms.css` are tinted status badges the library does not
  have as variants; they use the status tokens with their `*-foreground` text colours.
- Not done yet: the session's side panel, Home, the Action Center, the factory's Factory view, Kanban view and
  Settings, the empty, paused and Blocked factory scenes, and the other four themes.
- Serve the folder from any static server to open a board on its own (`support.js` is the DC runtime).
