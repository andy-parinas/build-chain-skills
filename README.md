# Build Chain: from idea to code, one step at a time

**Build Chain** is a set of Claude skills that takes you from a rough idea to a working project.

Each skill asks you questions **one at a time**, suggests an answer and saves a file. The next skill picks up that file and carries on.

```
grill-product → define-features → stack-advisor → scaffold-stack → plan-build
```

You stay in charge: Claude asks, suggests and explains, and you decide.

---

## What each skill is for

| # | Skill | What it's for | You give it | You get |
|---|---|---|---|---|
| 1 | **grill-product** | Getting your idea clear: who it's for, the problem, what it is and isn't, and the smallest useful first version. | A rough idea | `product.md` |
| 2 | **define-features** | Deciding exactly what to build: features written as "I can …", checks for when each one is done, and the build order. | `product.md` | `features.md` |
| 3 | **stack-advisor** | Choosing the technology. A senior-engineer style review that suggests up to 3 options per layer (language, frameworks, database, libraries, hosting) and recommends one. | `product.md`, `features.md` | `stack.md` |
| 4 | **scaffold-stack** | Setting up an empty, working project, step by step in a logical order. Docker and Docker Compose with live reload are optional. | `stack.md` | `scaffold.md` + `scaffold.html` |
| 5 | **plan-build** | Designing and building it. First a design you approve: a data model diagram (ERD), endpoints and code layers. Then copy-paste stages that each finish complete endpoints. | All of the above + your project | `plans/` folder (`.md` + `.html`) |
| ? | **build-chain** | Help. Lists the skills and tells you which step comes next. | Your files (optional) | Directions |

---

## Quick start

1. **Install the skills** (see [How to install](#how-to-install)).
2. Start a new chat with Claude and type:
   > Grill my product idea: an app that reminds me when my plants need water
3. Answer the questions. Reply "yes" to accept a suggestion, or say what you'd change.
4. When you have `product.md`, go to the next step:
   > Define the features for this product
5. Keep going down the chain. If you're not sure what's next, type:
   > /build-chain what's next?

**Tip:** keep all the files together in your project's `docs/` folder: `product.md`, `features.md`, `stack.md`, `scaffold.md` and `plans/`.

---

## How each skill works

### 1. grill-product
Asks about your idea one question at a time, always with a suggested answer. It challenges vague words like "easy" or "smart", pushes back when the first version tries to do too much, and sets aside technology talk for later. Every few questions it summarises what's agreed. When you approve the summary, it writes a short `product.md` (about 150 words) with "Ideas for later".

**Start with:** "Grill my product idea: …"

### 2. define-features
Reads `product.md` and drafts 3–8 features for the first version. It then goes through each feature, asking what happens when it works, when it fails and when there's nothing there yet. Each feature gets 2–4 acceptance criteria ("Given …, when …, then …"), and the features are put in build order.

**Start with:** "Define the features for this product" (attach `product.md`)

### 3. stack-advisor
Asks about your situation: where the app runs, what languages you know, how many users you expect, offline needs and budget. It then goes layer by layer (architecture, language, frontend, backend, database, libraries, hosting), giving up to 3 options with pros and cons and a recommendation, and waits for your pick each time. Say "go with your recommendations" to skip ahead.

**Start with:** "Recommend a stack for this" (attach `product.md` and `features.md`)

### 4. scaffold-stack
Asks whether you want Docker and which operating system you use. It then writes setup steps in the order things depend on: prerequisites, settings, project and git, config, app code, Docker files, start, database, tooling, checks and the first commit. Before writing, it walks through every step to make sure nothing is used before it's created.

- Command blocks contain only commands, so they paste cleanly (no `#` comments, no `<placeholders>`).
- File blocks contain the complete file.
- `scaffold.html` opens in your browser with a **Copy** button on every code block.

**Start with:** "Scaffold this stack" (attach `stack.md`)

### 5. plan-build
**First, the design (`00-overview`), which you review and approve:**
- **ERD:** the models, their fields and how they relate, as a diagram and tables.
- **Endpoints:** what each one does, its request, response and errors. For a program, it lists commands instead.
- **Code layers:** routes → controllers → services (business logic) → repositories (queries) → database, plus utilities, mapped to your framework's folders.
- **Stages:** which endpoints each stage finishes.

**Then the stages, one at a time.** Each endpoint is built **outside-in**, the way a request travels:

```
Going down:  route + controller (placeholder) → service (placeholder) → migration + model → repository
Going up:    service (real) → controller (real) → working endpoint
```

Every placeholder is marked, every step ends with a check you can run, and each stage ends with ready-to-paste `curl` tests. Every plan file comes as `.md` and `.html` (with Copy buttons and "Find this / Replace with" panels for edits).

**Start with:** "Plan the build" (attach your files, or run it in Claude Code inside your project)

### build-chain
Your help guide. Type `/build-chain` to see all the skills, or share your files and ask "what's next?"

---

## How to install

### In the Claude app (web, desktop or mobile)

1. Turn on **Code execution and file creation** in **Settings → Capabilities**. Skills need it.
2. Go to **Customize → Skills** and upload each zip from the [`zips/`](zips) folder.
3. Make sure each skill is switched on.

### In Claude Code

**Option A (recommended):** sign in to Claude Code with the same Claude account. Skills you've switched on in the Claude app sync automatically. Run `/skills` to check; they appear under "claude.ai sync".

**Option B:** copy the skill folders yourself:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

To install them for one project only, copy them into that project's `.claude/skills/` folder instead.

---

## Tips

- **Use Claude Code for the later steps.** plan-build works best where it can read your project's real files.
- **You can skip steps.** Each skill works with whatever you give it, but the results are better with the earlier files.
- **Nothing is invented.** The skills only include features and choices you said or agreed to.
- **You apply the code.** scaffold-stack and plan-build write plans and commands. They don't change your project unless you ask them to.
- **If a skill doesn't start on its own,** name it: "Use my stack-advisor skill."

---

## What's in this repo

```
skills/
  grill-product/SKILL.md
  define-features/SKILL.md
  stack-advisor/SKILL.md
  scaffold-stack/SKILL.md
  plan-build/SKILL.md
  build-chain/SKILL.md
zips/                ← one ready-to-upload zip per skill
README.md
```

Each skill is a single `SKILL.md` file: plain markdown instructions with a short header (name and description). Open any of them to see how it works, or edit them to suit you.
