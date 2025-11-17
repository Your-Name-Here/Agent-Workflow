# Codex Project Template

This repository provides a reusable starting point for new projects that use a
Codex-driven workflow. It contains templates, task instructions, and standards
that define how project specification, scaffolding, and review are handled.

This is **not** a starter codebase.  
It is a reusable **project bootstrap framework**.

---

## Purpose

This template exists to:

- Standardize how new projects are defined and structured  
- Provide a consistent process for working with Codex  
- Separate specification, scaffolding, implementation, and review  
- Give the Senior Developer a clean, predictable workflow  
- Prevent Codex from overstepping or generating inconsistent code  

All new projects begin here.

---

## How to Use This Template

### 1. Clone this repository
```sh
git clone git@github.com:Your-Name-Here/Agent-Workflow.git new-project
cd new-project
rm -rf .git
git init
git add .
git commit -m "Start project from template"
```

Your new project now has:

- `templates/PROJECT_SPEC.md` — project spec skeleton

- `templates/TASK_SCAFFOLDING.md` — instructions for Codex scaffolding

- `templates/TASK_REVIEW.md` — instructions for Codex review

- `templates/CODE_STANDARDS.md` — coding conventions, update these to your own standards

- `templates/AGENT.md` — Codex agent workflow and responsibilities

## Workflow Overview

### **Phase 1 — Specification**
Codex collaborates with the Senior Developer to fill out `PROJECT_SPEC.md`.  
When complete, Codex creates a finalized `SPEC.md` in the project root.

Ask Codex 
> Please read AGENT.md and follow the instructions to generate a project skeleton from `templates/PROJECT_SPEC.md`. Create the new spec in a SPEC.md file in the root of this repository.

### **Phase 2 — Scaffolding**
Codex uses `TASK_SCAFFOLDING.md` to generate the project structure:
- directories  
- TypeScript types & interfaces  
- empty class shells  
- initialization files  

No domain logic is added.

Prompt Codex:

> Please generate a new directory structure based on the specifications in SPEC.md. Use `templates/TASK_SCAFFOLDING.md` for guidance. Use automated tooling like TSC if available. Ensure that all interfaces are implemented and that there are no assumptions beyond what the Senior Developer confirms. Do not add domain logic or assumptions beyond the spec.

**The project should be completely set up for you to begin working in.**

### **Phase 3 — Begin Implementation**
After approval, normal development begins. Codex may be used:
- for additional scaffolding  
- for difficult problems  
- for refactors  
- for code reviews  

The Senior Dev always remains the source of truth.

### **Phase 4 — Review**
Codex submits generated files for review.  
The Senior Developer gives corrections.  
Codex iterates until approved.

Prompt for review: 

> Please take a look at the file diff and review any code that I have added/removed. Follow the instructions in `templates/TASK_REVIEW.md` to guide you on how I want you to review.

---

## When to Use Which Template

| Template | Purpose |
|---------|---------|
| `PROJECT_SPEC.md` | Draft the project’s full specification |
| `TASK_SCAFFOLDING.md` | Instruct Codex to generate scaffolding |
| `TASK_REVIEW.md` | Instruct Codex to perform code reviews |
| `CODE_STANDARDS.md` | Enforce code quality, naming, style |
| `AGENT.md` | Defines Codex’s role, workflow, and constraints |

---

## Code Standards

See `templates/CODE_STANDARDS.md`  
These are the rules Codex and all developers follow.

---

## Notes

- This template repo should evolve as your workflow evolves.  
- Update templates whenever you refine your process.  
- For each project, keep `SPEC.md` in the root as the authoritative reference.  
- Codex should never generate architecture without a finalized spec.  

---

## License
Internal use only unless a license is added.
