# spec-generator

An [Agent Skill](https://agentskills.io) that interviews you about what you want to build, then writes three production-quality spec files before any code is written.

Stops AI agents from building the wrong thing.

---

## What it produces

After a short interview (max 7 questions), the skill writes:

```
specs/
├── 01-product.md      ← vision, personas, user stories, success metrics, risks
├── 02-features.md     ← user flows, acceptance criteria, analytics, accessibility
└── 03-dev-design.md   ← data model, API, architecture, security, observability
```

Spec quality follows FAANG practices: JTBD-framed user stories, measurable success metrics, alternatives considered, explicit non-goals, security threat model, and a Definition of Done per feature.

---

## Install

Copy the skill into your agent's skills directory.

**Claude Code**
```bash
cp -r skill ~/.claude/skills/spec-generator
```

**Cursor**
```bash
cp -r skill ~/.cursor/skills/spec-generator
```

**Gemini CLI**
```bash
cp -r skill ~/.gemini/skills/spec-generator
```

For other agents, check [agentskills.io/clients](https://agentskills.io/clients) for the correct path.

---

## Use

Start a conversation with your agent and describe what you want to build:

> "I want to build a habit tracker for my morning routine"

> "Build me a team task manager with role-based access"

> "Create a SaaS invoicing tool for freelancers"

The skill activates automatically. It asks up to 7 questions, one at a time, then writes all three spec files. Review them, confirm any marked assumptions, then say **"start building"**.

---

## Build prompt

Once your specs are written and confirmed, use this prompt to start building:

```
Read specs/01-product.md, specs/02-features.md, and specs/03-dev-design.md in full before writing any code.

These three files are the complete contract for what to build. Follow them exactly:

- Build only the user stories listed in 01-product.md
- Implement every acceptance criterion in 02-features.md
- Use the exact data model, field names, and table names from 03-dev-design.md
- Use the tech stack specified in 03-dev-design.md
- Do not build anything listed in the Non-Goals sections
- For anything not covered in the specs, add a comment:
  // TODO: not in spec — [description]

Start with the data model and API, then the UI. After each user story is complete,
check its acceptance criteria in 02-features.md before moving to the next.
```

Paste this at the start of your build conversation, or save it as a slash command.

---

## Skill structure

```
skill/
├── SKILL.md                           ← interview logic + output workflow
└── references/
    ├── template-product.md            ← product spec template
    ├── template-features.md           ← feature spec template
    └── template-dev-design.md         ← dev design spec template
```

Templates load on demand when each spec file is being written — they don't consume context upfront.

---

## Compatible agents

Works with any agent that supports the [Agent Skills format](https://agentskills.io): Claude Code, Cursor, Gemini CLI, GitHub Copilot, VS Code, OpenHands, Amp, Roo Code, and others.
