> 📖 [Table of Contents](README.md) · 🛠️ [FISS Linter](https://github.com/AndreyVorozhko/fiss-lint) · 🌐 [Original Normative Source: fiss.vorozhko.ru](https://fiss.vorozhko.ru/v1.0.0/en/ecosystem) · 🇷🇺 [Русская версия](ru/ecosystem.md)

---

## FISS Tool Ecosystem

To support the standard, automate conformance verification, and streamline project workflows, an ecosystem of companion tools is available.

### FISS Linter (`fiss-lint`)

**[`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint)** is the official static analysis and linting tool for FISS intellectual spaces.

Key capabilities:
- **Structural verification:** verifies required files (`FISS/INDEX.md`, `FISS/BOOTSTRAP.md`) and directory layouts (`knowledge/`, `human/`, `state/`).
- **Navigation validation:** enforces the strict two-line index format and the mandatory non-localized `Read when:` marker.
- **Link integrity:** checks that all local index targets resolve to existing files and validates `Derived from:` markers (including local source links) for derived knowledge.
- **CI/CD integration:** runs fast in developer terminals or automated CI/CD pull request workflows.

Project repository: [github.com/AndreyVorozhko/fiss-lint](https://github.com/AndreyVorozhko/fiss-lint)

### Agent Skills (`fiss-skills`)

**[`fiss-skills`](https://github.com/AndreyVorozhko/fiss-skills)** is a collection of specialized agent skills for AI assistants working within FISS intellectual spaces.

Included skills:
- **`fiss-init`:** initializes a new conforming FISS intellectual space from scratch. Scaffolds root files (`FISS/INDEX.md`, `FISS/BOOTSTRAP.md`), establishes navigation and optional areas, documents the chosen handoff mechanism in `FISS/BOOTSTRAP.md` (or project rules under `FISS/knowledge/project/`), and initializes handoff state. Use when a repository does not have a conforming FISS space.
- **`fiss-maintain`:** maintains intellectual space continuity across work items. Distinguishes work items (bounded units of work capable of producing FISS-relevant outcomes) from purely read-only or operational requests, manages handoff state transitions (`synchronized` ↔ `pending`, `pending` → `unresolved` → `pending`/`synchronized`), ensures FISS-relevant outcomes are captured or explicitly classified before returning to `synchronized`, updates navigation and links, resolves operational artifact locations outside `FISS/`, and preserves project context.
- **`fiss-validate`:** performs read-only structural and semantic validation of the intellectual space against standard invariants without mutating files. Checks conformance with the FISS Handoff Protocol (including work item tracking, transition rules, and documentation of the chosen handoff mechanism), override boundaries, canonical source rules, and operational artifact separation, complementing static linter checks.

Project repository: [github.com/AndreyVorozhko/fiss-skills](https://github.com/AndreyVorozhko/fiss-skills)
