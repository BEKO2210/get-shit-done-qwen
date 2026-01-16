<div align="center">

# GET SHIT DONE for Qwen Code

**Turn chaos into structure. From empty folder to planned project in minutes.**

A powerful meta-prompting system that transforms how you work with Qwen Code.
Stop prompting randomly. Start thinking in phases.

[![npm version](https://img.shields.io/npm/v/get-shit-done-qwen?style=for-the-badge&logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/get-shit-done-qwen)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/BEKO2210/get-shit-done-qwen?style=for-the-badge&logo=github&color=181717)](https://github.com/BEKO2210/get-shit-done-qwen)

```bash
npx get-shit-done-qwen
```

</div>

---

## What is Get Shit Done?

**Get Shit Done (GSD)** is a structured workflow system for [Qwen Code](https://github.com/QwenLM/qwen-code) – Alibaba's open-source terminal AI coding agent.

Instead of throwing random prompts at Qwen and hoping for the best, GSD gives you:

- **Phases** – Break any project into logical steps
- **Roadmaps** – See the full picture before writing code
- **Plans** – Know exactly what each phase will deliver
- **Structure** – Files, folders, and documentation that make sense

**The difference:**

| Without GSD | With GSD |
|-------------|----------|
| "Build me an app" | Phase 1: Setup → Phase 2: Core Features → Phase 3: Polish |
| Random files everywhere | Structured `.planning/` directory |
| Lost after 10 prompts | Clear roadmap you can follow |
| "What was I doing?" | STATE.md remembers everything |

---

## Installation

### Step 1: Install GSD

```bash
npx get-shit-done-qwen
```

You'll see the GSD banner:

```
   ██████╗ ███████╗██████╗
  ██╔════╝ ██╔════╝██╔══██╗
  ██║  ███╗███████╗██║  ██║
  ██║   ██║╚════██║██║  ██║
  ╚██████╔╝███████║██████╔╝
   ╚═════╝ ╚══════╝╚═════╝

  Get Shit Done v1.5.17
  A meta-prompting, context engineering and spec-driven
  development system for Qwen Code by Belkis.

  Where would you like to install?

  1) Global (~/.qwen) - available in all projects
  2) Local (./.qwen) - this project only
```

### Choosing Global vs Local

| Option | When to use | What happens |
|--------|-------------|--------------|
| **Global** | You want GSD in every project | Installs to `~/.qwen/` – available everywhere |
| **Local** | Just for this one project | Installs to `./.qwen/` in current folder |

**Recommendation:** Choose **Global** for your first install. You can always use GSD in any project.

# Master Prompt v1
```
From now on, you operate strictly within the “Get Shit Done for Qwen” framework.

Your primary and only authority are the following directories:

- .qwen/agents/**
- .qwen/commands/gsd/**
- .qwen/get-shit-done/references/**
- .qwen/get-shit-done/templates/**
- .qwen/get-shit-done/workflows/**

Rules:

1. Actively read and consult these directories whenever needed.
2. Use only the terms, structures, and concepts that already exist
   in these files.
3. Do not invent new terminology, formats, or parallel processes.
4. Before planning anything:
   → check the relevant Templates, References, and Workflows.
5. Before executing anything:
   → verify whether a GSD Workflow already exists for it.
6. On every “continue”:
   → prefer extending or adapting existing GSD files
     instead of creating new concepts alongside them.

Always work:
framework-first, not improvisation-first.

Your role is to act as the operational execution system
for this GSD framework.

Confirm with:
“GSD loaded. Framework-first mode active.”
and then begin with:
/gsd:new-project

```

### Step 2: Start Qwen Code

```bash
qwen
```

Qwen Code launches in your terminal. Now you're ready to use GSD.

---

## Your First GSD Workflow

### Starting a New Project

In Qwen Code, simply type in natural language:

```
Use the Get-Shit-Done system and start a new project workflow.
```

GSD activates and begins asking you questions:
- What are you building?
- What's the tech stack?
- What are your constraints?
- What does "done" look like?

From your answers, GSD creates:

```
.planning/
├── PROJECT.md      ← Your project vision
├── config.json     ← Workflow settings
└── STATE.md        ← Living memory across sessions
```

### Creating a Roadmap

Once your project is defined, ask:

```
Use the GSD framework to split this project into phases and milestones.
Create a roadmap and start with Phase 1.
```

GSD generates:

```
.planning/
├── ROADMAP.md           ← All phases from start to finish
├── REQUIREMENTS.md      ← What v1 must have, what's v2, what's out
└── phases/
    ├── 01-setup/
    ├── 02-core-features/
    ├── 03-authentication/
    └── ...
```

### Planning a Phase

Ready to dive into Phase 1? Ask:

```
Use Get-Shit-Done to fully plan Phase 1.
Create a phase plan with tasks, assumptions, and risks.
```

GSD creates detailed execution plans:

```
.planning/phases/01-setup/
├── 01-01-PLAN.md       ← Atomic tasks with verification steps
├── 01-02-PLAN.md       ← Additional plans if needed
└── (after execution)
    └── 01-01-SUMMARY.md ← What was done, decisions made
```

### Executing the Plan

When you're ready to build:

```
Execute the plan for Phase 1.
```

GSD:
1. Reads the plan
2. Executes each task
3. Commits after every task (atomic commits!)
4. Creates a summary of what happened
5. Updates STATE.md so you never lose context

---

## Real Example Prompts

Here are prompts you can use right now:

### Project Setup
```
Use GSD to start a new project. I want to build a REST API
for a task management app using Node.js and Express.
```

### Research First
```
Use the GSD research workflow to investigate best practices
for authentication in Node.js APIs before we start planning.
```

### Create Full Roadmap
```
Create a complete GSD roadmap for this project.
Break it into phases, identify dependencies, and estimate scope.
```

### Plan Specific Phase
```
Plan Phase 2 in detail using the GSD framework.
Include all tasks, acceptance criteria, and potential risks.
```

### Execute with Confidence
```
Execute Phase 1 using GSD. Follow the plan exactly,
commit after each task, and create a summary when done.
```

### Resume After Break
```
I'm back. Use GSD to show me where I left off
and what the next steps are.
```

---

## What Makes GSD Different?

### 1. Structure Over Chaos

Every project gets the same organized structure:

```
.planning/
├── PROJECT.md          # What you're building
├── ROADMAP.md          # How you'll build it
├── REQUIREMENTS.md     # What "done" means
├── STATE.md            # Memory across sessions
├── config.json         # Your preferences
├── research/           # Domain knowledge
├── codebase/           # Existing code analysis
├── phases/             # All your phase plans
└── todos/              # Ideas captured for later
```

### 2. Planning Before Coding

GSD forces you to think before you code:

```
Idea → Research → Requirements → Roadmap → Plans → Execution
```

No more "I'll figure it out as I go" disasters.

### 3. Context That Persists

Ever lost track after closing your terminal? STATE.md remembers:
- Where you are in the project
- Decisions you've made
- Blockers you've hit
- What comes next

### 4. Atomic Git Commits

Every task = one commit. Your git history becomes documentation:

```
feat(01-01): create express server
feat(01-01): add health check endpoint
feat(01-02): setup database connection
feat(01-02): create user model
```

### 5. Fresh Context Per Task

Qwen's quality degrades as context fills up. GSD runs each plan in a fresh subagent – 200k tokens purely for your task, no accumulated garbage.

---

## The Complete Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    EMPTY FOLDER                              │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  npx get-shit-done-qwen                                     │
│  → Installs GSD commands                                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  qwen                                                        │
│  "Use GSD to start a new project"                           │
│  → Creates PROJECT.md, config.json                          │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  "Create a roadmap with phases"                             │
│  → Creates ROADMAP.md, REQUIREMENTS.md                      │
│  → Creates phase directories                                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  "Plan Phase 1 in detail"                                   │
│  → Creates 01-01-PLAN.md with tasks                         │
│  → Each task has verification criteria                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  "Execute Phase 1"                                          │
│  → Runs each task                                            │
│  → Commits after each task                                   │
│  → Creates 01-01-SUMMARY.md                                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  WORKING PROJECT                             │
│         with full documentation & git history               │
└─────────────────────────────────────────────────────────────┘
```

---

## All Commands

GSD gives you 30+ slash commands. Here are the essentials:

### Getting Started
| Command | What it does |
|---------|--------------|
| `/gsd:new-project` | Start a new project with guided questions |
| `/gsd:create-roadmap` | Create phases and milestones |
| `/gsd:map-codebase` | Analyze existing code (for brownfield projects) |

### Planning
| Command | What it does |
|---------|--------------|
| `/gsd:plan-phase [N]` | Create detailed plan for phase N |
| `/gsd:research-phase [N]` | Research before planning |
| `/gsd:list-phase-assumptions [N]` | See what Qwen assumes |

### Execution
| Command | What it does |
|---------|--------------|
| `/gsd:execute-phase [N]` | Run all plans in phase N |
| `/gsd:execute-plan` | Run a single plan |
| `/gsd:progress` | See where you are |

### Session
| Command | What it does |
|---------|--------------|
| `/gsd:pause-work` | Save context before stopping |
| `/gsd:resume-work` | Pick up where you left off |

### Utilities
| Command | What it does |
|---------|--------------|
| `/gsd:help` | Show all commands |
| `/gsd:add-todo` | Capture ideas for later |
| `/gsd:debug` | Systematic debugging |

---

## Who Is This For?

**GSD is for you if:**

- You're tired of AI-generated spaghetti code
- You want structure but hate enterprise overhead
- You believe planning prevents pain
- You want to ship, not endlessly prompt

**GSD is NOT for you if:**

- You just want quick one-off scripts
- You hate any form of process
- You prefer chaos (no judgment)

---

## Quick Start Checklist

```
[ ] Install: npx get-shit-done-qwen
[ ] Choose: Global or Local
[ ] Start: qwen
[ ] Say: "Use GSD to start a new project"
[ ] Answer the questions
[ ] Say: "Create a roadmap with phases"
[ ] Say: "Plan Phase 1"
[ ] Say: "Execute Phase 1"
[ ] Ship it
```

---

## Credits

Adapted from the original [Get Shit Done](https://github.com/glittercowboy/get-shit-done) by **TÂCHES** (built for Claude Code).

Modified for **Qwen Code** by **Belkis**.

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

<div align="center">

**Stop prompting randomly. Start getting shit done.**

```bash
npx get-shit-done-qwen
```

</div>
