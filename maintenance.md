> 📖 [Table of Contents](README.md) · 🛠️ [FISS Linter](https://github.com/AndreyVorozhko/fiss-lint) · 🌐 [Original Normative Source: fiss.vorozhko.ru](https://fiss.vorozhko.ru/v1.0.0/en/maintenance) · 🇷🇺 [Русская версия](ru/maintenance.md)

---

## Maintaining the Intellectual Space

### Current Task and Outcomes

Operational task materials may be kept in a designated task workspace, such as `_currenttask/` outside `FISS/`. This workspace can house task statements, research, plans, and intermediate artifacts, including operational artifacts described in the skills section. Operational artifacts are created during execution of a specific task, are not part of the project's intellectual space, and MUST NOT reside inside the `FISS/` directory. By contrast, if a separate handoff state file (such as `FISS/state/fiss-handoff.md`) is used, it is a state artifact of the intellectual space itself, not an operational artifact.

If a project uses such a workspace, document its rules in an appropriate project document: in `FISS/knowledge/project/` for standalone project rules, or in `FISS/overrides/` only when overriding an external mechanism's defaults.

Workflow documentation should specify applicable project rules:

- Which materials are temporary and what happens to them upon task completion;
- What results MUST be transferred into durable knowledge and when;
- Where task state is tracked;
- Which files are committed to version control and which are excluded.

It can also describe how logical artifacts used by skills map to project files or external systems.

Thus, FISS accommodates long-term knowledge and current state while keeping task-level operational artifacts separate from `FISS/`. Workflow rules tie them directly to ongoing team work.

### Updating Materials

The context applicability condition (`Read when`) declared in navigation serves as a natural guide for maintenance: if a task operated within the situation described by that condition and produced a FISS-relevant outcome by modifying domain rules, architecture, decisions, or project state, the materials describing them MUST be brought into alignment with the new reality. A purely read-only or operational request that uses the intellectual space as context without changing what it represents produces no FISS-relevant outcomes and requires no updates. Updating a document requires no separate modification marker — it is the direct consequence of producing a FISS-relevant outcome within the applicable context.

To realize the [“Maintain context” principle](./intellectual-space.md#principle-continuous), it is RECOMMENDED to incorporate a context audit into the standard task completion checklist:

* Did valuable new knowledge emerge that benefits subsequent tasks? Transfer it to the appropriate area or primary external source.
* Did rules, architectural decisions, constraints, or active state change? Update the affected documents.
* Were files added, moved, or renamed? Update indexes, read conditions, and incoming links.
* Did a canonical source change? Review related materials marked `Derived from:` and update or deprecate them as needed.

In practice, this check is conveniently performed as part of completing a work item: review the work outcomes and determine whether they are FISS-relevant. Any FISS-relevant outcomes MUST be **captured** in the appropriate canonical sources or **explicitly classified** as not requiring persistence. If a work item transitioned the handoff to `pending` and produced no FISS-relevant outcomes, once that result is explicitly classified as requiring no FISS changes and no other blockers remain, the handoff state MUST transition back to `synchronized`. If a conflict, ambiguity, or blocker prevents synchronization, the handoff state remains `pending` or becomes `unresolved` until cleared by an explicit project resolution rule or human decision (after which it transitions to `pending` if the current work item continues, or `synchronized` if synchronization is complete). For example, a FISS maintenance skill can classify outcomes this way after each work item and **consider work complete only after synchronizing** all FISS-relevant outcomes. For an individual developer, this means ensuring outcomes are integrated into FISS before starting a different independent work item.

This is the recommended maintenance workflow; specific roles and review moments are determined by the team.
