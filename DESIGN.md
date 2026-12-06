# AI Composer: Design

Status: version 1 is in `index.html`. This document tells what the app does.

This document uses ASD-STE100 Simplified Technical English.

## 1. Purpose

AI Composer lets you set up a team of AI agents for a project. You give tasks to the agents. You set the links between them. You see their work in a simple visual view, and you control them while they work.

AI Composer is not an AI app. It only connects AI models and shows what they do.

## 2. Basic rules

- The app is one HTML file. It has no build step and no server.
- One user only. No login.
- Keep it light and fast. Use no frameworks. Use plain JavaScript, CSS, and SVG.
- Use a simple and modern look. Use a light theme and a dark theme.
- Use Chrome or Edge on a computer. The File System Access API is necessary for a real folder (see section 9).
- On a phone or tablet, the app also works. It keeps the files in browser storage.

## 3. Providers and models

The app has three built-in providers, and you can add custom providers:

| Provider  | Example models                 |
|-----------|--------------------------------|
| Anthropic | Opus 5.5, Sonnet 5.5, Haiku 5.5 |
| OpenAI    | (list from provider)           |
| Gemini    | (list from provider)           |

- The browser calls each API directly.
- You enter the API keys in **Settings**.
- The app keeps the keys in `localStorage`. Strong secrecy is not necessary.
- The model list for each provider is in a small table in the code. You can also type a model ID.

### Custom providers (OpenAI-compatible)

You can add more providers in **Settings → Custom providers**. Each one uses the OpenAI chat format (`POST <base URL>/chat/completions`). Examples: DeepSeek, Qwen, OpenRouter, Ollama.

For each custom provider you set:

- Name
- Base URL (for example `https://api.deepseek.com/v1`)
- API key (empty for a local Ollama)
- Models (a list, or **Load models** reads `<base URL>/models`)
- Price in $ per 1M tokens (input, output), for the cost display and the limits

Presets fill the base URL and example models for DeepSeek, Qwen, OpenRouter, and Ollama. A custom provider has its own plan limit, like the other providers.

Example use: Claude Opus 5.5 as the Organizer, DeepSeek or Qwen as the workers. The Organizer sees all available models and their prices when it proposes a team.

**Limit:** the browser calls the API directly. Some providers block calls from a browser (CORS). Then the app shows an error. OpenRouter accepts browser calls and has DeepSeek and Qwen models. For Ollama, start it with `OLLAMA_ORIGINS=*`.

## 4. Agents (blocks)

Each agent is a block on the canvas. Each block has:

- Name
- Role (for example: Organizer, Worker)
- Provider and model (combobox; change it quickly)
- System prompt (the task of the agent)
- Skills (assigned by the Organizer, see section 10)
- Usage limit (see section 8)

### New projects

A new project starts with the Organizer only.

When you start a run and the Organizer is alone:

1. The Organizer proposes a team for the main task: agents, roles, parents, prompts, models, and links.
2. Full control mode: the proposal shows in the Actions panel. You select **Build this team**, **Change** (you write what must change, and the Organizer proposes again), or **Work alone**.
3. Auto mode: the app builds the proposed team without a stop.
4. The app adds the blocks, makes the links, and arranges them. Then the run starts.

When the team has more blocks than the Organizer, the app uses your team.

Example team:

```
            Organizer
     ┌──────────┼──────────┐
 Researcher   Builder   Reviewer
```

- **Organizer:** Gets the main task from you. Divides it into parts. Sends the parts to workers. Collects the reports. Says "done" at the end.
- **Researcher:** Finds and reads information. Writes short notes.
- **Builder:** Writes code and files.
- **Reviewer:** Examines the work and finds errors.

### Layers

The team is a tree. Each block can have child blocks. Example: 1 Organizer, 3 workers, 9 subworkers.

### Links

- A child sends its reports to its parent only. This is the default.
- You can draw a link between two blocks. Then these two blocks can send messages to each other.
- Without a link, a block cannot speak to a block that is not its parent or child.

## 5. Run flow

1. You type the main task and give it to the Organizer. The task box is large, so you can write a long task. Ctrl+Enter starts the run.
2. If the Organizer is alone, it proposes a team first (section 4).
3. The Organizer gets the main task and the memory summary (section 11) in one message.
4. In its first turn, the Organizer does all the start steps together, with few tokens:
   - It writes the starting files of the project, if they help.
   - It assigns skills to all blocks below it (section 10).
   - It gives the background that all agents must know (`share_context`). All agents see it. The tasks do not repeat it.
   - It sends tasks to its children.
5. Each child can send tasks to its own children.
6. Each block does its work and sends a report to its parent (or to a linked block).
7. The loop continues until the Organizer sends "done".

### Change the main task during a run

You can edit the main task while the run continues. Then the ▶ button changes to ⟳. Click it to send the new task to the Organizer. The Organizer tells its team only the changes that they need.

### One-time notes to an agent

In the side panel of a block, you can send a one-time note to that agent (for example, "Do not use Wikipedia"). The agent gets the note at its next step, next to its other work. If the agent has no work, the note starts its turn.

### Questions from agents

Each question costs model calls and requests (RPD). Thus the app asks all questions in one batch:

1. **One call for each agent.** An agent puts all its questions in one `ask_user` call (max 6). Each question is one short line with 1 to 4 short suggested answers. The first is the best. The agent asks only when it cannot decide itself.
2. **Questions first at the start.** In full control, the start message tells the Organizer to ask all its questions in its first turn. It sends only the tasks that do not need the answers.
3. **The agents do not wait.** After `ask_user`, an agent does the work that does not need the answers, or it stops its turn.
4. **One list.** The app collects the questions of all agents in one list. When two agents ask the same question, the list shows it one time with the names of the two agents.
5. **One form.** When no agent works and no agent has messages to do, more questions cannot come. Then the app tells you one time. The Actions panel shows one item: "Questions (N) from …". On a phone, the **!** opens the same form in a popup. You can also answer before this time.
6. **One answer.** In the form, the suggested answer of each question is selected. You can select another suggestion or write your own answer. You can add one note for all these agents. **Send all answers** sends everything. **Use all suggestions** sends the first suggestions.
7. **One message back for each agent.** Each agent gets all its answers in one message, so it needs only one model call for them.

- **Auto:** the app does not stop. The agent gets the first suggestion of each question as the tool result. It does not need an extra call. The start message has no question step.

The **!** shows only when you must do something: a question, a message to approve, a shell command to approve, or a team proposal.

### Message format

Agents use tool calls to send messages. Each agent gets these tools:

| Tool            | Use                                       |
|-----------------|-------------------------------------------|
| `send_task`     | Send a task to a child or a linked block. It can include a context pack (see below). |
| `send_report`   | Send a short report (max 5 lines) to the parent or a linked block. |
| `done`          | Organizer only. Stop the run.             |
| `ask_user`      | Ask you all its questions in one call, with suggested answers. |
| `assign_skills` | Organizer only. Assign skills (first turn). |
| `share_context` | Organizer only. Background for all agents. |
| `record_done`, `add_todo`, `complete_todo`, `read_memory` | Organizer only. Memory (section 11). |
| File and code tools | See section 9.                        |

The app makes sure that a block uses only the links that it is permitted to use.

### Token savings

- **Context pack:** When a folder is open, `send_task` has an optional `files` list: a path, and a line range if it is useful. The app adds the text of these files (with line numbers, max 24,000 characters) to the task. The agent reads them first. Then it does not need to search the folder.
- **Short reports:** A report is max 5 short lines (max 900 characters): what was done, the changed files, open items. The app rejects a longer report and asks for a shorter one. The full output stays in the log of the block.
- **History trim:** When the history of an agent has more than 30 messages, the app keeps the last 10 messages. A cheap model changes the older messages into one short summary (max 12 lines). The cheap models are Haiku 5.5, GPT-6 Luna, and Gemini 3.5 Flash-Lite. A custom provider uses its own model. The log shows a note when this occurs.
- **Simplified English:** All agents, the Organizer too, write in ASD-STE100 Simplified Technical English. This rule is in every system prompt. Reports, memory items, and history summaries are short.

### Control modes

You select one mode in the top bar:

- **Full control:** Each message stops before it goes. You read it in the Actions panel. Then you approve, edit, or reject it. Questions wait for your answer.
- **Auto:** Messages go without a stop. Questions get the first suggestion.

In both modes, you have **Pause**, **Resume**, and **Stop** buttons.

## 6. Visual view

- Blocks are on a canvas. You can drag them. They snap to the grid.
- The **Arrange** button puts the blocks in a tree on the grid. The order of the children follows the drawn links, so fewer lines cross.
- You can zoom (−, +, fit, or Ctrl+wheel).
- Each block has a status LED:
  - Green, blinking: working
  - Yellow: waits for you
  - Blue: has messages to do
  - Red: error or limit reached
  - Grey: idle
- When you move the mouse over a block, a tip shows what the agent does now, in one sentence.
- Arrows show the links. Parent-child links are solid. Links that you draw are dashed.
- When a message moves on a link, the link becomes bright and a dot moves along the arrow. Tasks go down in one color. Reports go up in a different color.
- A block that works now has a soft pulse.
- When you click a block, a side panel opens. It shows:
  - Provider and model (you can change them)
  - System prompt (you can edit it)
  - Skills
  - Message log (all messages in and out)
  - Usage

## 7. Settings

- API key for each provider.
- Plan limits for each provider (section 8).
- Project folder (section 9).
- Helper address for the local helper (section 9).
- Theme.
- **Export** and **Import** of one project as a JSON file (section 13).

## 8. Usage and limits

### Limits for each provider (in Settings)

| Field       | Example                 |
|-------------|-------------------------|
| Limit       | 2,000,000 tokens or $20 |
| Period      | 5h, 1 day, 1 month      |
| Reset start | 2026-12-05 09:00        |

The APIs do not give the time to reset. Thus, you set these values. The app calculates the next reset time from the start time and the period.

### Limits for each block

Each block can have its own limit (tokens or $). This stops a loop that does not end.

### Display under each block

- A ring that fills when the block uses tokens. It updates live.
  - Green: below 60% of the limit.
  - Yellow: 60% to 85%.
  - Red: above 85%.
- Text: used / limit (for example `120k / 500k tok`).
- Text: the plan usage of the provider (for example `Plan 60k/100k tok`).
- Text: the period and a live countdown to the reset (for example `5h · resets in 02:14:37`).
- The ring shows the limit that is nearer: the block limit or the plan limit.

When a block gets to its limit, the block stops and the app tells you.

A block limit can never be more than the plan limit of its provider (when both use the same unit). If you enter a larger value, or if you make the plan limit smaller, the app sets the block limit to the plan limit. A block limit of 0 (no limit) also becomes the plan limit.

The app counts tokens from the API responses. It calculates cost from a small price table in the code.

## 9. Files and code

### A. Browser only (version 1)

- **Files:** You select a project folder one time with the File System Access API. Agents can read, write, and list files in this folder only.
- **JavaScript:** Runs in a sandbox (a Web Worker).
- **Python:** Runs with Pyodide. The app loads Pyodide from a CDN only when an agent needs it.
- **Browser storage:** Phones and some browsers cannot open a folder. Then you select **Use browser storage** in Settings. The files stay in the browser (IndexedDB). **Download ZIP** gives you all the files.

Tools for agents:

| Tool         | Use                          |
|--------------|------------------------------|
| `read_file`  | Read a file in the folder. Optional `from` and `to` lines. |
| `write_file` | Write a file in the folder.  |
| `list_files` | List files in the folder.    |
| `run_js`     | Run JavaScript in the sandbox. |
| `run_python` | Run Python with Pyodide.     |

### B. Local helper (later)

A small script runs on your computer. It gives agents a real shell (for example npm, git, and tests). We write this script later. The app keeps the interface ready now.

Interface:

- The helper listens on `http://localhost:7777`.
- `POST /run` with `{ "cmd": "...", "cwd": "..." }`
- Response: `{ "code": 0, "stdout": "...", "stderr": "..." }`
- A token in Settings protects the helper.

Tool for agents: `run_shell`. The app shows this tool only when the helper responds.

In full control mode, you must approve each `run_shell` command.

## 10. Skills

A skill is a short text that tells an agent how to do one type of work.

### Skills menu

- List all skills.
- View a skill.
- Add a skill.
- Edit a skill.
- Delete a skill.

The app keeps skills in `localStorage`. It also writes them to the project folder (section 11).

### Skill assignment

1. At the start of each project, the Organizer gets the skill list (names and one-line descriptions only) in its first message.
2. In its first turn, the Organizer assigns skills to all blocks below it (`assign_skills`), together with the other start steps (section 5).
3. The app writes the skills of each agent to `.composer/agents/<name>.md`.
4. Each agent gets only its skills in its context.

## 11. Memory

The memory is a folder in the project folder:

```
.composer/
  summary.md        Short summary. The Organizer reads this first.
  skills.md         Skill index: name and one line for each skill.
  done.md           Numbered items: what we did and why.
  todo.md           Open items.
  agents/<name>.md  Skills for each agent.
```

### Rules

- **summary.md** is very short (approximately 200 words). It tells what is in each file, the current state, and where we stopped.
- **done.md** uses short, clear items. Each item has a reason.
  Example: `12. Added login form. Why: the user must sign in before upload.`
- **todo.md** uses short items.

### Read order

1. The Organizer reads `summary.md` only.
2. Then it reads only the parts that it needs (for example `done.md` items 5 to 10).
3. Tool: `read_memory(file, from, to)` reads a range of items.

### Updates by the Organizer

At important points, the Organizer updates the memory from the reports of its team:

- `record_done(text, why)` adds an item to `done.md`.
- `add_todo(text)` and `complete_todo(n)` keep `todo.md` correct.

### Updates by the app

The app updates the memory:

- When you click **Update memory**.
- Automatically at a milestone. A milestone is when the Organizer sends "done", or when it marks a todo item as complete.

To use few tokens, an update reads only the changed parts. Examples:

- "Examine only `done.md` items 5 to 10."
- "Examine only skills X and Y."

The app keeps a pointer to the last item that it updated. The update then starts from this pointer.

## 12. Storage

| Data                 | Location                       |
|----------------------|--------------------------------|
| Keys, settings       | `localStorage` (global)        |
| Projects (team, links, prompts, run state) | `localStorage` (one entry for each project) and JSON export |
| Skills               | `localStorage` and `.composer/` |
| Memory               | `.composer/` in project folder |
| Message logs         | `localStorage` in the project. Optional save to `.composer/logs/`. |

## 13. Projects

You can have many projects. Each project is one Composer design.

### Project data

Each project keeps its own data:

- Team: blocks, links, prompts, models, block limits
- Project folder (section 9)
- Skill assignments (section 10)
- Control mode
- Run state: where the run stopped, open tasks, message logs

These settings are global and all projects share them:

- API keys
- Plan limits for each provider (section 8)
- Skills library (section 10)
- Theme

### Tabs

- Open projects show as tabs at the top of the screen.
- Click a tab to go to that project.
- A **+** button makes a new project. The new project starts with the default team (section 4).
- You can rename a tab. You can close a tab. Closing a tab does not delete the project.

### Projects panel

- The **☰** button shows or hides the Projects panel on the left.
- The panel lists all saved projects, with a status dot.
- Click a project to open it in a tab.
- You can make, import, and delete projects in the panel.

### Open, switch, and run

- When you open a project from the list, the app loads it and continues from where it stopped. A paused run stays paused. You click **Resume** to continue.
- Each open project keeps its own run state in memory. Thus, all open projects can run at the same time.
- When you switch tabs, the app only changes the view. The other projects continue to run in the background.
- When you close a tab, the app saves the project and stops its run.
- Each tab shows a status dot:
  - Blue pulse: running
  - Yellow: waiting for your approval (full control mode)
  - Green: done
  - Red: error or limit reached
  - Grey: idle or paused
- The plan limits are shared. The usage of all running projects counts toward the same provider limit.

**Limit:** The browser window must stay open. If you close or reload the window, all runs stop. When you open the app again, each project continues from its last saved state.

### Save and export

- The app saves each project to `localStorage` automatically when it changes.
- **Export** saves the active project as one JSON file.
- **Import** loads a JSON file as a new project.

## 14. Screen layout

```
┌────────────────────────────────────────────────────────────────┐
│ ☰ Tabs: [Project A] [Project B] [+]                            │
├────────────────────────────────────────────────────────────────┤
│ Task box │ Mode │ ▶ ⏸ ⏹ │ ! n │ Arrange │ + Block │ Memory │ Skills │ ⚙ │
├───────────┬────────────────────────────────┬───────────────────┤
│ Projects  │                                │ Side panel, tabs: │
│ panel     │            Canvas              │ - Block detail    │
│ (hide or  │  (blocks, LEDs, !, arrows,     │ - Actions:        │
│  show)    │   animation, zoom)             │   questions,      │
│           │                                │   approvals,      │
│           │                                │   team proposal   │
└───────────┴────────────────────────────────┴───────────────────┘
```

### Actions panel

- The **!** button in the top bar shows how many items wait for you. It opens the Actions tab of the side panel.
- The panel lists all questions, messages to approve, shell commands to approve, and the team proposal, in time order.
- The first item is open. When you answer it, the app removes it and opens the next item.
- You do not have to click each block.

### Phones and tablets

- Portrait: the top bar wraps, the side panel opens as a sheet from the bottom, dialogs fill the screen, and the canvas fits the team at the start.
- Landscape: the side panel opens on the right, over the canvas.
- The Projects panel opens as a drawer.

## 15. Out of scope (version 1)

- More than one user.
- Strong security for keys.
- Browsers other than Chrome and Edge.
- The local helper script (interface only).

## 16. Build order (done in version 1)

1. Canvas, blocks, links, drag. Projects, tabs, save and load.
2. Settings, providers, API calls.
3. Run loop, tools, control modes.
4. Animations, usage rings, countdowns.
5. Files and code (folder, JS sandbox, Pyodide).
6. Skills menu and assignment.
7. Memory folder and updates.
