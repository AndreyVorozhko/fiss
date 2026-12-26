> 📖 [Table of Contents](README.md) · 🛠️ [FISS Linter](https://github.com/AndreyVorozhko/fiss-lint) · 🌐 [Original Normative Source: fiss.vorozhko.ru](https://fiss.vorozhko.ru/v1.0.0/en/start) · 🇷🇺 [Русская версия](ru/start.md)

---

## Quick Start

A conforming minimal structure consists of two required files:

```text
FISS/
├── INDEX.md
└── BOOTSTRAP.md
```

- **`FISS/INDEX.md` — Entry point.** Contains links and read conditions for materials.
- **`FISS/BOOTSTRAP.md` — Baseline context.** Provides initial orientation in the project.

Minimal `FISS/INDEX.md`:

```markdown
# Project Intellectual Space

- [Baseline Context](BOOTSTRAP.md)
  Read when: beginning work on the project or onboarding to the space.
```

In `FISS/BOOTSTRAP.md`, briefly explain the purpose of the project, key rules and constraints, critical definitions, and peculiarities without which the project could easily be misunderstood.

This minimal two-file structure conforms to FISS provided that the project records its chosen handoff mechanism (for example, an external mechanism via VCS/git hooks/CI/CD or an existing canonical state mechanism) in `FISS/BOOTSTRAP.md` (or in project rules under `FISS/knowledge/project/`, if used), and NOT in `FISS/INDEX.md`. If the project instead uses a dedicated handoff file inside `FISS/` (such as `FISS/state/fiss-handoff.md`), that file MUST be reachable through `FISS/INDEX.md` navigation. FISS does not require VCS, hooks, CI/CD, or a task tracker.

`FISS/BOOTSTRAP.md` SHOULD remain concise. Information needed only for a specific area of work SHOULD be placed in that area. This approach implements the [“Start small” principle](./intellectual-space.md#principle-compact): in a small project, all substantive content can fit within `FISS/BOOTSTRAP.md`; `FISS/INDEX.md` remains mandatory. Artificially splitting short text is not required — information and structures are added only when actual content or context needs arise.

For the team, it is RECOMMENDED to add a link to `FISS/INDEX.md` in the project README or another familiar starting point. If the project uses `AGENTS.md` or another root instruction file for AI agents, that file MUST direct agents to `FISS/INDEX.md` and MUST NOT duplicate space content.
