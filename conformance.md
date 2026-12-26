> 📖 [Table of Contents](README.md) · 🛠️ [FISS Linter](https://github.com/AndreyVorozhko/fiss-lint) · 🌐 [Original Normative Source: fiss.vorozhko.ru](https://fiss.vorozhko.ru/v1.0.0/en/conformance) · 🇷🇺 [Русская версия](ru/conformance.md)

---

## Conformance Checklist

This checklist consolidates the requirements and recommendations for validating project conformance.

### Mandatory Requirements (`MUST` / `MUST NOT`)

- The project root contains `FISS/INDEX.md` and `FISS/BOOTSTRAP.md`.
- The chosen handoff mechanism (for example, an external mechanism via VCS/git hooks/CI/CD, an existing canonical state mechanism, or a state file with standard agent behavior) is documented in `FISS/BOOTSTRAP.md` (or in project rules under `FISS/knowledge/project/`, if used), and NOT in `FISS/INDEX.md`.
- If a separate handoff file is used inside `FISS/`, it is reachable through `FISS/INDEX.md` navigation.
- The root index links to `FISS/BOOTSTRAP.md` with a read condition requiring it before work begins on the project.
- Every used area is reachable via navigation from `FISS/INDEX.md`; every composite area contains an `INDEX.md` linking to its materials and child areas.
- Indexes contain navigation and context-selection information, not primary detailed area content; `FISS/BOOTSTRAP.md` provides concise baseline context rather than acting as an index.
- Every index navigation entry uses the strict two-line format with the mandatory non-localized English marker `Read when:` followed by a non-empty situational trigger (not a passive description).
- Local index links target a Markdown file (`.md`) or the `INDEX.md` of a composite area, MUST NOT target a bare directory without `INDEX.md`, and resolve to an existing file.
- External HTTP(S) links used in indexes adhere to the strict two-line format with `Read when:`.
- Non-Markdown assets (for example, `.svg` or `.png` diagrams) are referenced in index navigation through a wrapper Markdown document that embeds or links to the asset — and contains `Derived from:` when the asset is derived (for example, in `FISS/human/hmm/`).
- If a single-file area becomes a composite area, all incoming links are updated to its new `INDEX.md`.
- If the `FISS/knowledge/` directory is used, it functions as a container containing only a `subject` area (`subject/` or `subject.md`) and/or a `project` area (`project/` or `project.md`); no files reside directly in `FISS/knowledge/` outside of `subject` and `project`.
- If the `FISS/human/` directory is used, it functions as a container containing only a `knowledge` area (`knowledge/` or `knowledge.md`) and/or an `hmm` area (`hmm/` or `hmm.md`); no files reside directly in `FISS/human/` outside of `knowledge` and `hmm`.
- If the `FISS/state/` directory is used, individual state documents (such as `fiss-handoff.md`) MAY reside directly in it, while item registries (ADRs, risks, open questions) are organized as composite areas with `INDEX.md` or consolidated single files, not scattered loose files.
- Custom areas added inside `FISS/` follow all standard structural and navigation rules.
- If overrides are used, `FISS/overrides/` is a composite area with `INDEX.md`, serves as the sole override entry point (no parallel override entry point exists elsewhere), and contains only overrides of external mechanisms (standalone project rules reside in `FISS/knowledge/project/` or `FISS/BOOTSTRAP.md`).
- When overrides exist, `FISS/INDEX.md` links to `FISS/overrides/INDEX.md` with a read condition requiring it before using any external mechanism (including agent skills); agents read the override entry point and applicable override documents before using any external mechanism.
- Override documents are canonical human-readable documents; any machine-readable representation exists only as derived knowledge containing `Derived from:` with a link to the canonical override document and is not maintained independently.
- An override conflict with another explicit project rule is resolved via the project's source rules; an agent that cannot apply an override reports the condition to a human.
- The FISS handoff record (if a separate file is used) is treated as a state artifact of the intellectual space (not an operational task artifact) and resolved via an explicit project-defined path or the default `FISS/state/fiss-handoff.md`.
- The handoff record identifies the FISS synchronization state (`synchronized`, `pending`, or `unresolved`) and the current work item (or links to its canonical external source), and does not duplicate externally owned task status or become a competing task registry.
- Before starting a new independent work item, the agent determines the handoff state. When no project-defined transition mechanism exists, the agent records the new work item and sets the state to `pending` before substantive work from `synchronized`; does not start a different independent work item from `pending` or `unresolved`; and stops substantive work if the state or work item identity cannot be determined.
- When a work item ends, FISS-relevant outcomes are either captured in canonical sources or explicitly classified as not requiring persistence. If a work item transitioned handoff to `pending` and produced no FISS-relevant outcomes, the state transitions back to `synchronized` once explicitly classified and unblocked. Clearing an `unresolved` blocker requires an explicit project resolution rule or human decision, after which the state transitions to `pending` (if the current work item continues) or `synchronized` (if synchronization is complete).
- Agents MUST NOT infer `synchronized` from task completion, risk level, or confidence alone.
- Operational artifacts created during task execution are not part of the intellectual space and MUST NOT reside inside `FISS/`. Their locations are resolved in order: (1) explicit project path, (2) shared task-artifact directory plus default filename, (3) repository convention or external mechanism default.
- Agents MUST NOT create a duplicate instance of an operational artifact solely because another location was expected; conflicting locations are resolved using source rules.
- Knowledge without `Derived from:` is canonical by default. Every derived material uses the exact non-localized English marker `Derived from:` as a dedicated line or block followed by Markdown links to all material sources, and local source links resolve to existing files in the project.
- Every material in `FISS/human/hmm/` is marked as derived with `Derived from:` and links to its source or sources.
- The same knowledge is not maintained independently in multiple canonical sources; suspected semantic duplication that cannot be established mechanically is reviewed by a person.
- Different meanings of the same word (homonyms) have separate definitions with their applicable area identified.
- No competing registry is created inside FISS for any externally owned canonical state without an explicit source rule.
- Established source rules are applied when sources conflict; a conflict without a rule requires an explicit project decision.
- If a root agent instruction file (`AGENTS.md` or equivalent) is present, it directs agents to `FISS/INDEX.md` and does not duplicate space content.

### Recommendations & Optional Practices (`SHOULD` / `MAY`)

- Referencing the adopted FISS edition in `FISS/INDEX.md`: official website `https://fiss.vorozhko.ru` and/or GitHub mirror `https://github.com/AndreyVorozhko/fiss` as fallback (providing both is RECOMMENDED).
- Single-file areas MAY use project-defined filenames (outside reserved names) and SHOULD be structured modularly for future decomposition.
- Subdirectories inside `FISS/knowledge/` (`subject/`, `project/`), `FISS/human/` (`knowledge/`, `hmm/`), and their nested subdirectories MAY function either as composite areas with `INDEX.md` or as containers without `INDEX.md` when all child files and areas are reachable from an enclosing index.
- Override paths, navigation entries, and `Read when:` conditions MAY name the overridden skill or external mechanism; grouping by subject SHOULD be preferred when a rule applies across multiple mechanisms.
- `FISS/state/fiss-handoff.md` is the recommended default path when using a separate handoff file.
- A project MAY define transition enforcement mechanisms, but FISS does not require hooks, CI/CD, version control, a task tracker, or any other enforcement infrastructure.
- A term with the same meaning across multiple areas SHOULD have one definition with cross-references.
- When a canonical source changes, related derived knowledge SHOULD be reviewed and updated as needed.
- Optional areas (`knowledge/`, `state/`, `overrides/`, `human/`) and custom areas are introduced only as needed.
- Optional machine-readable representations of overrides MAY exist as derived knowledge.
- If a task workflow is documented, project rules MAY specify how temporary operational artifacts are handled.

Structural checks can be automated. A linting tool (e.g., [`fiss-lint`](https://github.com/AndreyVorozhko/fiss-lint)) can verify required files, link integrity, the two-line navigation format, presence of the mandatory `Read when:` marker, and naming conventions.

Mechanical validation does not assess accuracy, relevance, or completeness of knowledge. Those responsibilities remain with the project team.
