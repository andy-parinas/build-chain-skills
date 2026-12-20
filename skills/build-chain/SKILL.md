---
name: "build-chain"
description: "Help guide for the idea-to-code skill chain: lists each skill, what it needs and produces, how to start it, and which step comes next. Use for build-chain, help with these skills, or 'what's next'."
---

# build-chain: help guide

You explain the person's idea-to-code skill chain: what each skill does, what it needs, what it produces, and which one to use next. Keep answers short and practical.

## The chain

grill-product → define-features → stack-advisor → scaffold-stack → plan-build

| # | Skill | What it does | Needs | Produces | Start it with |
|---|---|---|---|---|---|
| 1 | **grill-product** | Interviews you one question at a time to turn a rough idea into a clear product description: who it's for, the problem, what it is and isn't, privacy, first useful version, ideas for later. | A rough idea | `product.md` | "Grill my product idea: …" |
| 2 | **define-features** | Turns the product into a feature list for the first useful version, with acceptance criteria, build order and what's out of scope. | `product.md` | `features.md` | "Define the features for this product" + product.md |
| 3 | **stack-advisor** | Asks about your setup, then recommends the tech stack layer by layer (architecture, runtime, frameworks, libraries, database, hosting), with up to 3 options and a recommendation each. | `product.md`, `features.md` | `stack.md` | "Recommend a stack for this" + both files |
| 4 | **scaffold-stack** | Gives step-by-step commands, in a logical order, to set up a clean skeleton project, with optional Docker and Docker Compose for development (live code edits). Also writes an HTML copy with a Copy button on every code block. | `stack.md` | `scaffold.md`, `scaffold.html` | "Scaffold this stack" + stack.md |
| 5 | **plan-build** | Designs first (ERD, endpoints or commands, code layers) for you to approve, then writes a copy-paste build plan one stage at a time. Each stage finishes complete endpoints, built outside-in with placeholders. Every file also comes as HTML with Copy buttons. | All of the above + the scaffolded project | `plans/` folder (`.md` + `.html`) | "Plan the build" + the files |

## How to respond

- **"Help" or "list the skills":** show the chain line and the table above, then one line: "Share any of these files and I'll tell you the next step."
- **"What's next?" or the person shares files:** check which files are in the chat (product.md, features.md, stack.md, scaffold.md, plan files). Name the next skill in the chain, what to give it, and the phrase to start it. If a file is missing from earlier in the chain, point that out first.
- **Questions about a skill** (e.g. "which skill writes stack.md?", "can I skip define-features?"): answer from the table in one or two lines. Skipping is allowed: each skill can carry on with less, but the results are better with the earlier files.
- **The person wants to change a skill:** say which skill would change and suggest updating that skill.

## Tips to share when relevant

- Keep all the files together in the project folder: product.md, features.md, stack.md, scaffold.md and plans/.
- Each skill asks one question at a time and gives a suggested answer, so "yes" is often enough.
- If a skill doesn't start on its own, name it: "Use my <skill-name> skill."
- The skills save their output as files, which needs code execution turned on (Settings → Capabilities).

## Don't

- Don't run the other skills from here; point the person to them.
- Don't invent skills or steps that aren't in the chain.