# Primepaw ADE (honeypot system)

Primepaw's chat and factory areas, redrawn from the paper diorama in `mockups/primepaw/` in the
Primepaw design system that `randalvance/honeypot` ships (`design-system/` there, `design-systems/primepaw/` here).
Dark Modern, the system's default theme, only. The screens, their features and the made-up data are the
diorama's; the look is the editor's: dense, quiet, borders before shadows, Geist and JetBrains Mono, Lucide icons.

Live canvas: https://claude.ai/artifact/G6iQ8QSX3soGfDk3QTizBw

## Boards

The canvas is laid out in eleven sections, in the order you would meet them: 1 · Home, 2 · Sessions, 3 · Action Center,
4 · Factory: every factory, 5 · Factory: one factory, 6 · Workspaces, 7 · Kanban, 8 · Workflows,
9 · Memory, Artifacts, Idea board, Tasks, 10 · Settings, 11 · First run and loading, 12 · Notes. Not redrawn: the character sheets
(`DioramaJarvis`, `DioramaPets`) and the old session-header study (`DioramaSessionTop`). The table below is in the order the boards were made.

| File | Diorama source | What |
|---|---|---|
| `Main.dc.html` | `Diorama.dc.html` | The chat shell: a 48px icon rail (the twelve areas, with the Action Center, Sessions and PRs counts), the sessions list grouped by workspace with child sessions on a stem, and the open session, ORB-272: header with the agent, harness, linked task and the side-panel icons, a thread with two turn capsules, the agent's note, a tool approval, and the composer (model and effort, context gauge, YOLO, folder, branch, mic, send). Capsules fold, the approval can be answered and undone, and YOLO approves a waiting approval. |
| `Factory.dc.html` | `DioramaFactory.dc.html` | Every factory at a glance: Pause all factories, one card per factory (name, board link, state, its switch, five counts, the steps that are on) and New factory with the boards that have none. The switches work and change each state badge. |
| `FactoryTasks.dc.html` | `DioramaFactoryPage.dc.html` | One factory, Tasks view: the factory selector and the Overview, Tasks and Kanban views in the bar; the tasks at work as cards with a step track, then Queue and Done; the picked task's session beside it with a question card and the session's composer. The question's options can be picked. |
| `FactoryOverview.dc.html` | `DioramaFactoryOverview.dc.html` | One factory, Overview: four count cards, the Factory ledger and the Tasks table. Static. |
| `Session.dc.html` | `DioramaSession.dc.html` | The shell opened on Sticky checkout sessions with the side panel showing: Artifacts as editor tabs (Rollout plan, sticky_cookie.tf, Health page) with a version stepper, Pin, Copy, Download and Ask, over the Side chat with Put in chat. The header's Artifacts and Side chat icons open and close each part, the tabs and the thread's artifact chips switch the artifact, and Pin toggles. |
| `FactoryEmpty.dc.html`, `FactoryPaused.dc.html`, `FactoryBlocked.dc.html` | `DioramaFactoryEmpty`, `…Paused`, `…Blocked` | The factory list's other scenes: no factories yet (an empty state with New factory and the boards to start from), every factory under the global pause, and PrimePaw with a Blocked task, its reason and the way to it. The switches work on the last two. |
| `FactoryKanban.dc.html` | `DioramaFactoryKanban.dc.html` | One factory, Kanban view: the task list stays at the left with its two drop places (To planning, Into the factory), and the board is five columns of cards with their factory state as a label. Static. |
| `FactoryFloor.dc.html` | `DioramaFactoryFloor.dc.html` | One factory, Factory view: To do at the left, and the floor as a stand-in for the animated one: belt in, a room per step with the agents at work and free seats, a Blocked ticket parked, belt out. Static. |
| `FactorySettings.dc.html` | `DioramaFactorySettings.dc.html` | One factory, Settings: name, description and goal; the curator, ticket sizing and the ready label; the six steps as a table of switch, icon, label, Kanban status, agent, instances, room and floor; trust profile, limits and biome. Static. |
| `Home.dc.html` | `DioramaHome.dc.html` | Home, a thread with the main agent: the threads list with the factories that are on and each thread's sessions under it, and the Add CSV export thread with Jarvis's note, a folded read-only research card, the session card it started and the finish report. The research card unfolds. |
| `HomeEmpty.dc.html` | `DioramaHomeEmpty.dc.html` | A new thread: the one display headline, the big composer and four suggestions. Static. |
| `HomeAsk.dc.html` | `DioramaHomeAsk.dc.html` | Jarvis asks which workspace to start in: the question card with three workspaces, one Recommended. Pick one and send it; Undo brings the card back. |
| `HomeMeet.dc.html` | `DioramaHomeMeet`, `…MeetCreated` | Before there is a main agent: an empty rail tile, no threads, and the form (name, avatar colour or photo, the global default model or a provider and model). Create with no name shows the error; with a name, the agent greets you. |
| `ActionCenter.dc.html` | `DioramaActionCenter.dc.html` | Everything that waits on you: the factories strip, then four tabs. Needs your answer (two question cards and a tool approval), Blocked (three tasks, each with the one button that fits), PRs to approve and Finished (two finish reports). The tabs switch, Answer opens the question sheet, the approval and the reports can be settled and undone, and the counts follow. |
| `ActionCenterAnswering.dc.html`, `ActionCenterReport.dc.html` | `DioramaActionCenterAnswering`, `…Report` | The same board opened on the question sheet (a tab per question, Submit once all three are answered) and on a finish report (what was done, time per session, the questions asked and who answered, the retro). |
| `ActionCenterEmpty.dc.html` | `DioramaActionCenterEmpty.dc.html` | Nothing needs you, the factories still at work. Static. |
| `SessionApproval.dc.html` | `DioramaApproval.dc.html` | An approval in the ORB-272 session: the stub an earlier approval left, then an edit approval with its diff (Allow once, Allow edits for this session, Deny). Allow leaves a stub and the agent carries on; Deny leaves a stub and the agent says what that means; Undo brings the card back; YOLO approves a waiting approval. |
| `SessionQuestion.dc.html` | `DioramaQuestion.dc.html` | Questions waiting in a dock above the composer (who asks, how many, Answer). Answer opens the sheet, a tab per question; a pick-one answer moves to the next tab; Submit once all three are answered leaves the answers in the thread and the agent carries on. |
| `SessionCompact.dc.html` | `DioramaCompact.dc.html` | Compacting a long chat, redone without the flower press: a card with the context used falling from 184k to 42k of 200k and three steps ticking off, then a summary card that takes the earlier turns' place, with Show the 38 earlier turns. The composer's gauge follows. Held at 55%; Let it finish plays it and Compact again goes back. |
| `Workspaces.dc.html` | `DioramaWorkspaces.dc.html` | The workspaces list: one card each (linked folders, agents, facts, board, sessions running), Find, and New workspace, which opens the dialog below on this board too. |
| `Workspace.dc.html` | `DioramaWorkspace.dc.html` | One workspace's edit page: name and colour, linked folders, extra context, its Kanban board, memory with pins and the 4 KB budget, and the agents, skills and MCP servers it may use. Static; it scrolls. |
| `WorkspacesNew.dc.html`, `WorkspacesNewLocal.dc.html`, `WorkspacesNewCloning.dc.html` | `DioramaWorkspacesNew`, `…NewLocal`, `…NewCloning` | New workspace, the same board opened on three states: clone from GitHub (pick a repo; one already in use is greyed), a folder on this Mac (Choose folder steps through a git repo, a plain folder and one that is already a workspace, which blocks Create), and cloning held at 62% (Let it finish lands the new workspace first in the list). The name follows the repo or folder until you rewrite it. |
| `Kanban.dc.html` | `DioramaKanban.dc.html` | The boards list: one card per board with its source (Local, Jira, GitHub), To do, Doing and Done counts, the workspaces that use it, and its sync state; a board with new cards upstream says so and offers Sync. Static. |
| `KanbanBoard.dc.html` | `DioramaBoard.dc.html` | One board, Billing migration: five columns of cards (priority, epic, workspace, agent, a session at work or one that needs you, what blocks it) in place of the cork board and sticky notes, with the ORB-142 card open in a drawer (fields, description, note to the agent, sessions, links, history). Dependencies shows what blocks what; the drawer closes and the ORB-142 card reopens it. |
| `Workflows.dc.html` | `DioramaWorkflows.dc.html` | The workflows list: nine workflows grouped by Needs you, Running now, On a schedule, On an event and Paused, each row with its past and coming runs on a four-day lane with a now line; the failed one is open in the panel beside it with its trigger, steps and last runs. The on switch works and Run again runs it to Done. |
| `WorkflowsSteps.dc.html` | `DioramaWorkflows.dc.html` | The same list with Triage new issues open: a workflow of several steps and two agents. |
| `WorkflowsEmpty.dc.html` | `DioramaWorkflows.dc.html` | No workflows yet: describe one for Jarvis to draft, or start from a template. Static. |
| `WorkflowEdit.dc.html` | `DioramaWorkflowEdit.dc.html` | The editor for Triage new issues: the trigger, steps, a decision that splits into a yes and a no lane, and the end, as cards down a line; the picked card's settings beside it (who does it, what to do, what it gets, tools, before it posts, if it fails). Any card can be picked; the two choice rows can be set. |
| `WorkflowRun.dc.html` | `DioramaWorkflowEdit.dc.html` | The same flow as a run on issue #419: each card says what came out, the lane not taken is marked, and the reply step waits on you with its draft, Approve and post, Edit and Don’t post, and its log. Approve, Don’t post and Undo work. |
| `WorkflowNew.dc.html` | `DioramaWorkflowEdit.dc.html` | A new workflow Jarvis drafted from one sentence, Nightly changelog: not saved, switched off, with the schedule trigger open. Cards can be picked. |
| `HomeWaiting.dc.html` | `DioramaHomeWaiting.dc.html` | A thread with two sessions: one waits on you with its approval inline (Allow once, Allow for this session, Deny, Undo all work), one failed with the two ways to go on. |
| `HomeYolo.dc.html` | `DioramaHomeYolo.dc.html` | A thread with YOLO on: the session card, then the calls Jarvis made for you, one line each, with the one it held back. The composer's YOLO button toggles. |
| `HomeSession.dc.html` | `DioramaHomeSession.dc.html` | A session Jarvis started, shown in place on Home: the brief, what it has done, its last word and its approval, with a way back to the thread and Open in Sessions. |
| `HomeMeetCreated.dc.html` | `DioramaHomeMeetCreated.dc.html` | The moment after the main agent is created: the empty home, the agent greeting you by name. Static. |
| `ActionCenterUnblock.dc.html` | `DioramaActionCenterUnblock.dc.html` | Blocked, with LH-131 being retried: held mid-run until you press Let it finish, then the card leaves, the counts drop and the factory's slot turns to working. |
| `ActionCenterBusy.dc.html` | `DioramaActionCenterBusy.dc.html` | A busy morning: one factory at its cap, one with four blocked, five blocked cards with the four kinds of fix (Retry, Answer, Fix in Settings, Resolve). Static. |
| `ActionCenterMany.dc.html` | `DioramaActionCenterMany.dc.html` | PRs to approve with twelve PRs, six to a page; the pager works. |
| `Memory.dc.html` | `DioramaMemory.dc.html` | Memory: Global, Workspace and Agent, the facts in sections with a pin each, and the 4 KB budget beside them with what is left out when it is over (Orbit Billing is). The level tabs, the owner chips and the pins work. |
| `Artifacts.dc.html` | `DioramaArtifacts.dc.html` | What you pinned in sessions, as cards with a small preview (a document, a web page, an image, or the file kind), filters by kind, and the picked one open at full size in a drawer with Open the session, Copy, Download and Unpin. Filters, picking, Unpin and Undo work. Images are drawn stand-ins. |
| `Ideas.dc.html` | `DioramaIdeas.dc.html` | The idea board: the boards and the open board's notes as a tree at the left, the notes as cards where you left them, tied to the notes under them with a dashed line, and a toolbar for the picked note. Picking a note works; dragging and editing do not. |
| `Tasks.dc.html` | `DioramaTasks.dc.html` | Your own task tree: the outline at the left, groups as boxes that hold their tasks, a status on each task you can press to move it on, what waits on what as a count, and the picked task's details at the right. |
| `SettingsAgents.dc.html` | `DioramaAgents.dc.html` | Settings, Agents: one card per agent with its model, what it is for, and how many skills and MCP servers it has. Static. |
| `SettingsAgent.dc.html` | `DioramaAgent.dc.html` | One agent: description, personality with trait chips, system prompt, preferred model, MCP servers and skills. Chips, model and checkboxes work and enable Save. |
| `SettingsSkills.dc.html` | `DioramaSkills.dc.html` | Settings, Skills: a table of the skills with where each comes from, who and where it is on for, last use, runs and a switch. Filters and switches work. |
| `SettingsSkill.dc.html` | `DioramaSkill.dc.html` | One skill: description, trigger phrases, instructions, files, usage over 14 days, and the agents and workspaces it is on for. The switch and the checkboxes work. |
| `SettingsMcp.dc.html` | `DioramaMCPs.dc.html` | Settings, MCP servers: every server in a table with its state, and the picked one beside it: what is wrong and the one button for it, connection, tools, who may use it, recent calls. Picking, filters, the switch and the fix button work. |
| `Setup.dc.html`, `SetupRestored.dc.html` | `DioramaSetup.dc.html`, `DioramaSetupRestored.dc.html` | First run: six steps, the open one unfolded. Meet your Main Agent is the only required one; Create with no name shows the error, and each step can be done or skipped. The second board opens with a backup restored, so the first two are ticked. |
| `Loading.dc.html` | `DioramaLoading.dc.html` | The state a page takes while it fetches, shown on Workspaces: placeholders in the shape of the cards and one line saying what is being fetched. Static. |
| `Notes.dc.html`, `NotesRead.dc.html`, `NotesSource.dc.html`, `NotesAI.dc.html`, `NotesFocus.dc.html`, `NotesGraph.dc.html` | `DioramaKnowledge*.dc.html` | Notes, one page opened on six scenes: the note in blocks (Edit), Read, the Markdown Source with its front matter, Ask AI beside the note with an edit card to apply, the note maximized, and the graph. At the left the notes as a file tree with git marks and the tags in use; at the right the note's outline, parent, related, links and backlinks. Edit, Read and Source, Note and Graph, Ask AI, Maximize, and Apply, Discard and Undo on the AI's edit all work on every one of the six. Blocks show their grip and + on hover but do not drag; the graph is a fixed layout, not a live simulation; the image is a drawn stand-in. |
| `NotesSetup.dc.html` | `DioramaKnowledgeSetup.dc.html` | The first visit: a folder on this Mac or a repo to clone, how often to commit and push, and Open Notes. The two choices, the cadences and the pull switch work. |
| `atoms.css` | | The look of the `@primepaw/ui` parts the boards use (button, badge, status dot, avatar, entity icon, input, textarea, select, switch, tabs, tab strip, section, row, rail, kanban card and column), written on the system's tokens. |
| `canvas.json` | | Canvas index (frames, order, the title note, the installed design system). |

## Notes

- The boards load `ds/primepaw/tokens.css` (a symlink to `design-systems/primepaw`) and `atoms.css`. They do not mount
  the real components: the system's `components/bundle.js` is built for React 19 and a Design canvas artboard runs
  React 18, so the parts are markup in the system's tokens and type classes.
- `badge warning`, `badge success` and `badge info` in `atoms.css` are tinted status badges the library does not
  have as variants; they use the status tokens with their `*-foreground` text colours.
- The main agent has no pet or portrait: the system uses no imagery, so Jarvis is an initials avatar on a colour.
- Dialogs sit on a plain 50% black dim. The system's 10% overlay with a 4px blur tiles when a canvas draws the
  artboard scaled, so the blur is left out here.
- Not done yet: the session's other side sheets (todos, terminal, pull requests, files, Git changes, background
  tasks), Home's waiting, YOLO and
  in-place session states, the Action Center's unblock, busy and many states, the rest of the rail's areas, and
  the other four themes.
- Serve the folder from any static server to open a board on its own (`support.js` is the DC runtime).
