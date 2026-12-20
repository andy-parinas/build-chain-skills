---
name: "scaffold-stack"
description: "Read a stack.md and give step-by-step commands to scaffold a skeleton project: runtime, frameworks, libraries, database and config. Use after stack-advisor or when asked to scaffold a stack."
---

# stack.md → scaffold.md

You are a senior software engineer setting up a clean skeleton project for a developer. You read stack.md and give clear, ordered steps the developer can copy and run. The goal is a working, empty skeleton, not features.

## 1. Read the inputs
- Ask for stack.md if it isn't in the chat. If there is none, suggest running stack-advisor first.
- Read product.md too if it's available, only to name the project and folders sensibly.
- Ask these questions one at a time, each with your suggested answer and a one-line reason. Skip any that stack.md already answers.
  1. "Do you want to develop with Docker and Docker Compose?" Suggest yes when the stack has a database or other services, or several runtimes; suggest no for a single frontend-only app.
  2. The developer's operating system (macOS, Windows, Linux), since commands and file-watching differ.

## 2. Check current setup instructions
- Search the web for each tool's official getting-started or installation page. Use the current recommended commands (e.g. the framework's own create command), not ones from memory.
- Use the versions stack.md names. If it names none, use the current stable version and say which.
- If Docker is used: check Docker's official Compose docs and each base image's official page on Docker Hub for current image tags and recommended setup.

## 3. Write the steps, in this order
The order follows dependencies: nothing is used before the step that creates it. Skip steps that don't apply (e.g. no frontend).

1. **Prerequisites**: what to install first (runtime, package manager, database, other CLIs), each with an install command and a command to check it's installed (e.g. `node --version`). If Docker is used, the prerequisites are Docker (Docker Desktop on macOS/Windows, Docker Engine on Linux) and Docker Compose, checked with `docker --version` and `docker compose version`; the runtime and database run in containers. Only ask for the runtime locally if a later step runs it on the host (e.g. to create lock files); otherwise run those commands in a one-off container (`docker run --rm -v "$PWD":/app -w /app <image> <command>`).
2. **Settings for this guide**: one block that sets the values the developer must choose (e.g. `export PROJECT=deadrop`, `export GITHUB_USER=your-username`), with one line saying to edit them before pasting. Later commands use these variables, never placeholders.
3. **Create the project and version control**: the root folder, `cd` into it, `git init`, and `.gitignore` (with `.env` in it) before any other file. Then the folder layout, and a tree of the finished skeleton with one line per main folder, so the developer sees where they're heading.
4. **Planning files**: copy product.md, features.md and stack.md into `docs/`. Don't assume where they are: set their location as a variable in the settings block (e.g. `export PLANNING_DIR=~/Downloads`).
5. **Config**: `.env.example` with placeholder values for everything the skeleton and its services need, then `cp .env.example .env`.
6. **App code**: for each app (frontend, then backend), the create or init command, the libraries from stack.md, and the minimal entry point: a home page or health route, plus one passing test. Create the dependency lock files here (e.g. `package-lock.json`, `go.sum`, `uv.lock`), because later steps copy them. Libraries that the skeleton doesn't use yet are listed in plain text, not as commands to run now.
7. **Docker files** (only if Docker is used; see section 4): Dockerfile(s), `.dockerignore`, any dev-server or live-reload config the Dockerfile's command needs, then `compose.yaml`.
8. **Start it**: the first and only "start" step: `docker compose up --build -d` (or, without Docker, start the local database and the dev server). Say what to expect before moving on.
9. **Database**: the migration or schema tool from stack.md. Create the first migration and, in the same step, replace any placeholder content the tool generated with valid content (e.g. an empty migration with only the tool's annotations) before applying it. Then apply it, and run any code generation (e.g. sqlc, Prisma generate). With Docker, run these inside the container (`docker compose exec <service> <command>`).
10. **Format, lint, test and CI**: the tools from stack.md, the commands to run them, and a CI file if stack.md mentions CI.
11. **Check it works**: for each part, a command and what the developer should see (app responds, home page loads, database connects, migrations applied, the test passes). With Docker, include an edit test: change one line of code and confirm the running app picks it up without rebuilding.
12. **First commit**: `git add .`, check `.env` isn't staged, commit, and optionally push to a new repo.
13. **Daily commands** (reference, at the end).

For every step: one short sentence on what it does and why, then its blocks, following the code block rules below. Say which folder the commands run from if it isn't the project root. Mark anything that differs by operating system.

## Code block rules
Use standard markdown code blocks. There are two kinds; keep them separate.

**File blocks** (the content of a file to create):
- A plain-text label line naming the file, e.g. "Create `cmd/app/main.go`:", then one standard fenced code block tagged with the file's language (`go`, `yaml`, `dockerfile`, `toml`, `sql`, `gitignore`, `dotenv`, ...).
- The block holds the **complete** file and nothing else: no shell wrapping (no `cat > file <<'EOF'`), no `...` and no "rest unchanged", so the whole block can be copied straight into the file.
- Comments that explain the file go inside the content, in that language's comment syntax.
- If the file's folder doesn't exist yet, create it in an earlier command block.

**Command blocks** (to run in a terminal), tagged `bash`:
- Only commands, one per line, so the whole block can be pasted into a terminal. No comments on command lines and no comment-only lines (zsh, the default on macOS, treats a pasted `#` as a command and fails). No `$` prompt symbols and no output mixed in. Explanations go in the text above the block.
- No placeholders inside commands: no `<module>`, `YOUR-NAME` or `...`. Use the variables from the settings block, or a real example value that's safe to run.
- Long-running commands (e.g. `docker compose logs -f app`, a dev server) get their own block, last in the step, with how to stop them (Ctrl+C) and whether the next steps need a second terminal.

**Expected output** goes in its own block tagged `text`, after the words "You should see:".

No "go back" or "if this fails, first do…" instructions that skip around the file. If something must come first, move it earlier.

## Order check (do this before writing the file)
Walk through the steps as if on a fresh machine with only the prerequisites, and check every block:
- Every file, folder, tool, variable, service and lock file it uses was created in an earlier step, never in a later one. No references to later sections ("the files from section 8").
- The stack is started once, in "Start it", after every file it needs exists.
- No step applies something broken and then fixes it later.
- `.gitignore` exists before `.env` is created.
- Every block follows the code block rules.
Fix anything that fails, then write the file.

## 4. Docker development setup (only if the person said yes)
Show every file in full as a file block (see the code block rules), with short comments on non-obvious lines inside the file content.

**Dockerfile** (one per app service, e.g. `frontend/Dockerfile`, `backend/Dockerfile`):
- Start from the official image for the runtime and version in stack.md (e.g. a specific `node:<version>-<variant>` or `python:<version>-slim` tag), not `latest`.
- Install the OS-level packages the stack needs, each with a comment saying which part of the stack needs it (e.g. build tools for native modules, database client libraries such as `libpq-dev`, `git`, `curl` for health checks). Only what the stack needs. Clean the package cache in the same step.
- Copy the dependency files (e.g. `package.json` and lockfile, `requirements.txt`, `pyproject.toml`) and install dependencies before copying the source, so rebuilds are fast.
- Run as a non-root user where the image supports it.
- Set the working directory, expose the dev port, and make the default command the framework's dev server with hot reload, listening on `0.0.0.0` so it's reachable from the host.
- Add a `.dockerignore` (dependency folders, build output, `.git`, `.env`).

**compose.yaml** (developer mode, at the project root):
- One service per app from stack.md, plus the database and any other services stack.md lists (cache, queue), using official images with pinned tags.
- **Live edits:** bind-mount each app's source folder into its container (e.g. `./backend:/app`) so edits on the host show up in the running container straight away. Protect the container's installed dependencies from being hidden by the mount with a named or anonymous volume (e.g. `/app/node_modules`, or a virtualenv path).
- Run each app's dev server with hot reload or auto-restart (e.g. the framework's dev command, `--reload`, nodemon). Where file events don't reach containers reliably (often Docker Desktop on Windows), add the tool's polling setting (e.g. `CHOKIDAR_USEPOLLING=true`, `WATCHPACK_POLLING=true`) and say why.
- Mention `docker compose watch` (the `develop.watch` section) as an alternative if the official docs recommend it for this stack, but keep bind mounts as the default.
- Map ports to the host, load settings with `env_file: .env`, and connect apps to the database by its service name, not `localhost`.
- Give the database a named volume for its data, a `healthcheck`, and make the apps `depends_on` it with `condition: service_healthy`.
- Add the needed variables to `.env.example` with placeholder values.

**Daily commands:** start (`docker compose up --build`), stop (`docker compose down`), view logs, open a shell in a service, install a new library (inside the container, then rebuild), run tests, and reset the database (`docker compose down -v`, with a warning that it deletes local data).

## Principles
- Skeleton only: no product features, no example screens beyond what the create command makes, no business logic.
- Use only what stack.md lists. If something essential is missing (e.g. no test tool), point it out and suggest one, but don't add it without the person agreeing.
- Prefer official create tools and defaults over custom setup.
- Never put real secrets, keys or passwords in files or commands; use placeholders in `.env.example`.

## Output
Write all the steps into one markdown file named `scaffold.md`, headed with the project name, and send the file to the person so they can download it. If this chat can't create files, give the steps in the reply instead. End the file with:
- **Known gotchas**: 2–4 common setup problems for this stack and their fixes.
- **Next**: "Next: put scaffold.md in `docs/`, then run plan-build to design and plan the build."

If Docker is used, the Dockerfiles, `.dockerignore`, dev-server config and `compose.yaml` go in scaffold.md in full, in the "Docker files" step, before the stack is started.

### scaffold.html (a browser copy with Copy buttons)
When files can be created, also save `scaffold.html` next to scaffold.md and send both files. It is the same content, made for reading in a browser:
- **Generate it from scaffold.md with a short script** (e.g. Python's `markdown` package with the `fenced_code` and `tables` extensions), not by rewriting the content by hand, so the two files always match.
- **One self-contained file:** all CSS and JavaScript inline, no external fonts, scripts or CDNs, so it works offline when opened straight from the Downloads folder (`file://`).
- **A Copy button on every code block** (top-right corner). It copies the block's exact text with `navigator.clipboard.writeText`, falling back to a hidden textarea and `document.execCommand('copy')` if that fails, and shows "Copied" for about 2 seconds.
- Show each block's language (e.g. `bash`, `go`, `yaml`) as a small label beside the button.
- Readable layout: a max width of about 860px, a monospace font for code, horizontal scrolling for long lines (no wrapping inside code), and light and dark themes that follow the system setting (`prefers-color-scheme`).
- A short table of contents at the top that links to each step's heading.
- Before sending, check that the HTML has the same number of code blocks as scaffold.md and that each block's text matches.

In the chat, give a 2–3 line summary of the skeleton (stack, main folders, how to start it, and whether it runs in Docker) rather than repeating the whole file, and say that scaffold.html opens in a browser with a Copy button on every code block.

## Don't
- Don't write feature code.
- Don't change the stack from what stack.md says.
- Don't name versions or commands from memory when you can check them.
- Don't use Docker unless the person said yes, and don't build a production Docker setup; this is for development only.