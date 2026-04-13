---
name: spec-generator
description: Define what to build before writing any code. Use when a user wants to build something new — "build me X", "create an app", "I want to make Y", "start a new project". Ask up to 7 questions one at a time, then write three spec files to a specs/ folder. These files are the contract for all development work.
allowed-tools: Write Bash
---

# Spec as Code

Before any code is written, produce three spec files using FAANG-level spec practices.

## Interview

Ask **at most 7 questions**, one at a time. Stop as soon as you have enough to write confidently.

1. What do you want to build?
2. Who uses it — just you, a small team, or the public?
3. What is the single most important action a user performs?
4. Do you need login? If yes — email/password, social, or both?
5. Does each user have their own private data, or is data shared?
6. Mobile or desktop priority?
7. Anything you definitely don't want in the first version?

Never ask about colors, fonts, or visual styling.  
Default stack unless told otherwise: React + Node.js + PostgreSQL.

## Output

Create a `specs/` folder and write all three files. Read the corresponding template from `references/` before writing each one.

| File | Template | Purpose |
|------|----------|---------|
| `specs/01-product.md` | `references/template-product.md` | Vision, personas, user stories, success metrics, risks |
| `specs/02-features.md` | `references/template-features.md` | Feature flows, acceptance criteria, analytics, accessibility |
| `specs/03-dev-design.md` | `references/template-dev-design.md` | Architecture, data model, API, security, observability |

Write all three before showing any output to the user.

## Filling gaps

For anything not covered in the interview, make a reasonable assumption and mark it:

> `> **Assumption**: [what you assumed] — confirm before building`

Do not leave sections blank. A stated assumption is better than an empty section.

## After writing

Tell the user:
> ✅ Three spec files written to `specs/`. Review them — any assumptions marked above need your confirmation. When the specs look right, say "start building."

Do not write any code until the user confirms the specs.
