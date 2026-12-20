---
name: "plan-build"
description: "Write a design-first build plan: ERD, endpoints or commands, layered structure, then copy-paste stages that build each endpoint outside-in with placeholders. Use after scaffold-stack."
---

# plan-build

Write a **design-first, staged build plan** that the developer applies by hand (copy-paste) on top of the scaffolded skeleton.

1. First, an **overview** that designs the whole first useful version: the data model (ERD), the list of endpoints (or commands, for a program) with what each one does, and the code structure in layers.
2. Then **stages**, each finishing one or more **complete** endpoints (or commands). Each endpoint is built **outside-in**: start where the request comes in, put a placeholder at each layer, build the layer it needs, then go back up and replace the placeholders one by one until the endpoint works for real.

Write plan files only. The developer applies the code. This is a build plan, not a lesson: short explanations of *what* and *why*, no concept teaching.

## Hard rules

- **Do not edit source files, run builds, install packages or touch git.** Only write files under the plan folder. The one exception is when the person explicitly asks you to apply something directly.
- **Overview first, then one stage at a time.** Write the overview and ask the person to review it. Write stage 1 only after they approve it, then STOP. Write each next stage only when the person says the previous one is applied.
- **Re-read the real files before writing any SEARCH block.** The developer may have changed things. Never write SEARCH text from memory or from what an earlier stage *should* have produced.

## Step 0: Gather context (before writing anything)

1. Read every artifact that exists, and treat them as the source of truth:
   - `product.md`: what the product is, its boundaries and privacy rules.
   - `features.md`: the features, acceptance criteria and build order. This decides **what** to build.
   - `stack.md`: the runtime, frameworks, libraries and database. Use only these.
   - `scaffold.md` and the actual project files: the folder layout, how to run things (including Docker Compose, if used), and what already exists.
   - Any `README.md`, `CLAUDE.md` or `AGENTS.md`.
2. If features.md is missing, suggest running define-features first. If the project hasn't been scaffolded, suggest running scaffold-stack first. Carry on only if the person says so.
3. **Work out the application type** from the artifacts: web application or API, command-line program, background worker, library, or frontend-only app. If it's unclear, ask, with your suggested answer.
4. Ask the person, in one short message, only for what you can't find. By default, the plan folder is `plans/<YYYY-MM>-<product-slug>/`.
5. If the plan folder already exists, read `00-overview.md` and continue from the last applied stage instead of starting over.

## The overview: `00-overview.md`

Design the whole first useful version before any stage. Everything must trace back to features.md; nothing from "Out of scope" or "Ideas for later".

### For a web application or API

**1. Data model (ERD)**
- A Mermaid `erDiagram` showing every model (table) and the relationships between them, with cardinality (one-to-one, one-to-many, many-to-many).
- Under it, one table per model: `Field | Type | Constraints | Notes` (primary key, foreign keys, unique, required, defaults, indexes).
- The relationships in plain words, e.g. "One user has many files. Each file belongs to one user."
- Add join tables for many-to-many relationships and say why each exists.

**2. Endpoints**
- A summary table: `# | Method | Path | What it does | Auth | Stage`.
- Then a short section per endpoint:
  - **Purpose:** what it does, in one or two sentences, and which feature and acceptance criteria it serves.
  - **Request:** path and query parameters, and the body with an example.
  - **Response:** the success status and an example body.
  - **Errors:** each error status and when it happens (e.g. 400 invalid input, 401 not signed in, 404 not found, 409 already exists).
  - **Models used:** which tables it reads or writes.
- Include page routes for server-rendered pages, since they are endpoints too.

**3. Code structure (layers)**
Map these layers to folders and file names using the conventions of the language and framework in stack.md:
- **Routes:** connect each URL and method to its handler.
- **Handlers / controllers:** read the request, validate input, call a service, and turn the result into a response and status code. No business rules and no queries here.
- **Services:** the business logic and rules. No HTTP and no SQL here.
- **Repositories:** all database queries for a model. No business rules here.
- **Models / entities:** the data types that match the ERD.
- **Utilities:** small, pure helper functions any layer can use (e.g. formatting, ID generation).
- Plus **middleware** (e.g. auth, logging) and **config**, where the stack needs them.

Show the folder tree with one line per folder, and the dependency rule: **routes → handlers → services → repositories → database**, with utilities usable by any layer. A layer never skips one below it (e.g. a handler never queries the database). If the framework has its own strong convention (e.g. an ORM's models doing their own queries, or the framework's generated controllers), follow it, say how it maps to these layers, and keep the business logic in services.

Also show one endpoint traced through every layer as an example, with each file's path and role, and the outside-in order it will be built in (see "How each endpoint is built").

**4. Stage roadmap**
- **Stage 1 is a walking skeleton:** the layer folders and one simple endpoint (e.g. a readiness check that queries the database) built outside-in through route → handler → service → repository, proving the structure works end to end.
- **Each later stage finishes 1–4 complete endpoints,** grouped by the model or feature they belong to, with fewer per stage when they're complex. Every endpoint in a stage is complete through all its layers, with no placeholders left and tests passing, before the stage ends. Never leave an endpoint half-built for a later stage.
- **Every stage leaves the project runnable,** with all tests passing, and builds only on what earlier stages made.
- **Order by dependency:** endpoints that create data before the ones that read, update or delete it; sign-in before protected endpoints.
- **Database changes go in the stage that first needs them,** following the ERD: each stage adds the migrations for the tables and columns its endpoints use.
- If the app has a user interface, add the pages for a stage's endpoints in the same stage when they're small, or in a UI stage straight after.
- A numbered list of stages: title, the endpoints it finishes, and what you'll see when it's done (e.g. the `curl` result or the page).
- **Coverage table:** `Feature | Acceptance criterion | Endpoint(s) | Stage`, so every criterion in features.md is covered.

**5. How to run:** the command to start the app (from scaffold.md) and the local URL, e.g. `http://localhost:8080`.

### For other application types
Use the same parts, adapted:

| Type | 1. Data model | 2. Catalogue (instead of endpoints) | 3. Layers, outermost first |
|---|---|---|---|
| **Command-line program** | Data types and stored data (files or database) as a Mermaid diagram plus tables | Commands: `Command \| Arguments and flags \| What it does \| Output \| Exit codes`, with an example run for each | Entry point and command parsing → command handlers → services → repositories or storage (files, database, external APIs) → utilities |
| **Background worker** | Data model as for a web app | Jobs or events: trigger, input, what it does, result, retries and failure handling | Job registration → job handlers → services → repositories → utilities |
| **Library** | Main types and how they relate | Public functions or methods: signature, what it does, example call, errors | Public API → internal services → data access (if any) → utilities |
| **Frontend-only app** | Client-side data and state, and the shape of any API data it uses | Screens: what each shows, actions, the data it needs | Pages or screens → components → state and hooks → API clients or services → utilities |

Stage by the catalogue the same way: stage 1 is a walking skeleton through every layer, then each stage finishes 1–4 complete commands, jobs, functions or screens, each built outside-in.

### Review
After writing the overview, show a short summary (models, the number of endpoints, the stages) and ask the person to review it. Change it until they approve, then write stage 1. If the design changes later, update the overview and say what changed at the top of the next stage.

## How each endpoint is built (outside-in with placeholders)

Build each endpoint the way the request travels: start at the outermost layer, and work inward one layer at a time. Each layer first gets a **placeholder**: the smallest code that compiles and returns a fixed, valid result, so the project still runs. Then build the next layer in. When the innermost layer is real, go back **up** the layers and replace each placeholder with the real call, one layer at a time, until the endpoint works for real. More steps, but the developer sees how each layer connects to the next.

**Going down (web application):**
1. **Route and handler with a placeholder.** Register the route, and create the handler with a placeholder response (e.g. `200` with `{"status":"ok"}`, or a fixed example of the final response shape). Checkpoint: `curl` the endpoint and see the placeholder.
2. **Handler input, service placeholder.** In the handler, read and validate the input. Create the service function with its real signature and a placeholder return (e.g. a fixed example object or an empty list). The handler still returns its placeholder. Checkpoint: build or compile, and `curl` with bad input to see the validation error.
3. **Database and model.** If the repository needs a new table or column: the migration, apply it, then the model or entity types (and regenerated code, if the stack does that, e.g. sqlc or Prisma). Checkpoint: the migration status, or a quick query.
4. **Repository, for real.** The queries the service needs. Checkpoint: build or compile, and a repository test if the stack makes that easy.
   (If the repository depends on something deeper, such as an external API client, give that a placeholder first and build it next, the same way.)

**Going back up:**
5. **Service, for real.** Replace the service placeholder with the real business logic, calling the repository. Checkpoint: build, and a service test for the business rules.
6. **Handler, for real.** Replace the handler's placeholder with the call to the service, and map the result and errors to the response and status codes. Checkpoint: `curl` the endpoint and see the real response, including an error case.

**Placeholder rules:**
- Every placeholder compiles and keeps the app runnable.
- Mark every placeholder with a comment, in the language's comment syntax, in this exact form: `PLACEHOLDER(stage N): replaced in step M`, so it's easy to find.
- Each "for real" step replaces a placeholder with an UPDATE block whose SEARCH includes the marker comment, and says which earlier step created it.
- Use the real function names, signatures and types from the start, so going back up only changes the bodies.
- New utilities: add each one in the step just before the first code that uses it.

**Several endpoints in one stage:** build them one at a time, each going down and back up, so each finishes before the next starts. Later endpoints reuse the files made for earlier ones (with UPDATE blocks), so their steps are shorter.

**Other application types work the same way**, starting from the outermost layer in the table above:
- **Command-line program:** the command entry point with placeholder output → the command handler with a placeholder service call → storage or library code, for real → back up: the service, then the handler, until running the command gives the real output.
- **Background worker:** job registration with a placeholder job that logs it ran → the job handler → the service → the repository → back up.
- **Library:** the public function with a placeholder return → internal services → data access → back up, checking with an example call or test at each step.
- **Frontend-only app:** the page or screen with hard-coded placeholder data → components → state or hooks with placeholder data → the API client or service, for real → back up, until the screen shows real data.

## Stage files: `NN-<slug>.md`

Frontmatter:

```yaml
---
plan-format: 3
product: <product-slug>
stage: <N>
endpoints: ["POST /files", "GET /files"]
title: <Human readable title>
---
```

Body:
- **Goal:** one or two sentences, and the endpoints (or commands) this stage finishes.
- **Before you start:** what must already be true (e.g. "Stage 2 is applied and the app is running with `docker compose up -d`"), and any library the stage needs, installed first (with a rebuild if required).
- **Build map:** for each endpoint, a short list of the steps in order, marking which ones add a placeholder and which replace one, e.g.:
  ```text
  POST /files
    1. Route + handler (placeholder response)
    2. Handler input + service (placeholder)
    3. Migration + model
    4. Repository
    5. Service (replaces placeholder from step 2)
    6. Handler (replaces placeholder from step 1)
  ```
- **Steps:** numbered `### Step N: <title>` headings, following the build map. Each step ends with its checkpoint.
- **Placeholders gone:** a command that searches for this stage's markers (e.g. `grep -rn "PLACEHOLDER(stage 3)" .`) and the expected result: no output.
- **Tests:** a handler or endpoint test for each endpoint (service tests are added in the steps that make the service real), using the test tool from stack.md, and the command to run them all with the expected result.
- **Check:** for each endpoint, a ready-to-paste `curl` command (or the command run, for a program) and the expected response and status, including at least one error case. Then the acceptance criteria this stage completes, as short manual checks.
- **Next:** one line naming the next stage and its endpoints.

## Writing for a human reader

Write each stage so a developer can follow it top to bottom without jumping around or guessing.

- Each step starts with one or two plain sentences: what you're about to do, where (which file, which layer, which terminal), and why. For a placeholder, say what it stands in for and which step replaces it. For a "for real" step, say which placeholder it replaces.
- **One kind of action per step:** either "edit these files" or "run these commands", apart from the checkpoint at the end. If a step needs both, split it.
- **Say where, in plain words, for every UPDATE:** the file and the place in it (e.g. "In `internal/service/file_service.go`, replace the body of `CreateFile`"), as well as the SEARCH/REPLACE block.
- **Every step ends with a checkpoint** the developer can run (a build, a `curl`, a test) and what they should see, so mistakes are caught right where they happen.
- **Say when to restart, rebuild or re-run something,** at the point it's needed. If live reload handles it, say so.
- **Plain words and short sentences.** If a term can't be avoided, explain it once in a few words.
- **No jumps:** no "as shown later", "see above" or "if this fails, go back to". Going back up to replace a placeholder is part of the plan, so name the file and the earlier step instead.

## Stage walk-through check (before writing each stage)

Read the stage as the developer would, starting from the project exactly as it is after the previous stage (re-read the real files), and confirm:
- The steps go outside-in and back up, as in the build map.
- After every step the project compiles and runs, and the checkpoint works.
- Every file, function, type, table, variable, route and library exists before it's used, and each lives in the right layer. No layer skips the one below it.
- Every placeholder has its marker and is replaced by a later step in the same stage. None is left at the end.
- Every SEARCH block matches the real file, after the earlier blocks in this stage are applied.
- Every command runs from the stated folder.
- Every endpoint in the stage is complete and its `curl` check works using only this and earlier stages.
Fix anything that fails, then write the stage.

## Code block rules

Mark every actionable block with a label line, one sentence on what it does, and fence attributes:

| Label line | Fence `action=` | Content |
|---|---|---|
| `🆕 NEW: path/to/file` | `create` | The complete new file |
| `✏️ UPDATE: path/to/file` | `replace` | One or more SEARCH/REPLACE sections |
| `♻️ REWRITE: path/to/file` | `overwrite` | The complete new content of an existing file |

Every actionable fence needs all three attributes: `id=s<stage>-<slug> file=<path relative to project root> action=<create|replace|overwrite>`. IDs must be unique within the plan.

````markdown
🆕 NEW: internal/service/file_service.ext
Creates the file service with a placeholder, so the handler can call it. Step 5 makes it real.
```<lang> id=s2-file-service file=internal/service/file_service.ext action=create
...complete file...
```

✏️ UPDATE: internal/service/file_service.ext
Replaces the placeholder from step 2 with the real logic, using the repository from step 4.
```<lang> id=s2-file-service-real file=internal/service/file_service.ext action=replace
<<<<<<< SEARCH
...exact existing lines, including the PLACEHOLDER marker...
=======
...new lines...
>>>>>>> REPLACE
```
````

### UPDATE (SEARCH/REPLACE) rules
- SEARCH text must match the current file **exactly**, character for character, including whitespace and indentation.
- Include just enough context that the SEARCH text appears **once** in the file.
- Prefer several small SEARCH/REPLACE sections over one large one.
- Blocks targeting the same file in one stage apply in order. A later SEARCH must match the file *after* the earlier blocks have been applied.
- To delete code, leave the REPLACE part empty.
- When updating code from an earlier stage or step, say which one introduced it.

### REWRITE rules
- Use it only when most of the file changes, and say in one line why.

### Other blocks
- Shell commands, example output and illustrative snippets go in **plain** code blocks with no attributes. Never use `action=run`.
- Command blocks are tagged `bash` and hold only commands, one per line, so the whole block pastes cleanly: no comments (zsh, the default on macOS, fails on a pasted `#`), no `$` prompts, no output mixed in, no placeholders like `<id>` (use a real example value or a variable set in an earlier command).
- Expected output goes in its own block tagged `text`, after the words "You should see:".
- Long-running commands (e.g. `docker compose logs -f app`) get their own block, last in the step, with how to stop them (Ctrl+C).
- If the project runs in Docker, give commands through Docker Compose (e.g. `docker compose exec <service> <command>`), and say when a stage needs a rebuild.

## HTML version

For `00-overview.md` and every stage file, also write a matching `.html` file in the plan folder (e.g. `02-files-create-list.html`), so the plan can be read in a browser. When working in a chat, send both the .md and the .html files.

- **Generate each HTML file from its .md file with a short script** (e.g. Python's `markdown` package with `fenced_code` and `tables`), not by rewriting the content by hand, so they always match. Pre-process the code fences so their attributes don't break the conversion.
- **Self-contained:** CSS and JavaScript inline, no external fonts or scripts, so it works offline from `file://`. The one exception is the ERD: load Mermaid from `cdn.jsdelivr.net` to draw the diagram, and if it can't load, show the diagram source in a code block instead. The model tables under the diagram always show.
- **Copy buttons:**
  - NEW and REWRITE blocks: one Copy button for the whole file content.
  - UPDATE blocks: show each SEARCH/REPLACE section as two panels, "Find this" and "Replace with", each with its own Copy button, without the `<<<<<<<`, `=======` and `>>>>>>>` markers.
  - Command and other blocks: one Copy button for the block's text.
  - Copy with `navigator.clipboard.writeText`, falling back to a hidden textarea and `document.execCommand('copy')`, and show "Copied" for about 2 seconds.
- Show each block's label line (🆕 NEW / ✏️ UPDATE / ♻️ REWRITE and the file path) as a header above it, and hide the fence attributes. Give steps that add a placeholder a small "placeholder" tag, and steps that replace one a "replaces step M" tag.
- **Navigation:** links to the overview and to the previous and next stage at the top and bottom of each stage page. The overview links to every stage, and its endpoint table links each endpoint to its stage.
- Readable layout: a max width of about 900px, a monospace font for code, horizontal scrolling for long lines, and light and dark themes that follow the system setting (`prefers-color-scheme`).
- Before sending, check that each HTML file has the same code as its .md file.

## Quality

- Clear, idiomatic code that follows the conventions already in the project. No cleverness.
- Keep each layer to its job, as set out in the overview.
- New libraries only if stack.md lists them. If a stage needs one that isn't there, ask first, and give its licence and why it's needed.
- Never put real secrets in code or plans; use the variables in `.env.example`.

## Continuing

When the person says a stage is applied (e.g. "applied stage 3, it runs"):
1. Re-read the affected files and the overview.
2. Write the next stage (its .md and .html). If the design changed, update the overview (and its .html) and say what changed.
3. Stop again.

If the person reports an error, fix it **within the current stage** first. Write a short `NNa-fix-<slug>.md` (and .html), or revise the current stage file if it hasn't been applied. Then continue.

After the last stage, confirm that every endpoint in the overview is built, no placeholders remain anywhere in the project, and every acceptance criterion in features.md is covered. Then say the first useful version is complete.