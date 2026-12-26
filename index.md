> 📖 [Table of Contents](README.md) · 🛠️ [FISS Linter](https://github.com/AndreyVorozhko/fiss-lint) · 🌐 [Original Normative Source: fiss.vorozhko.ru](https://fiss.vorozhko.ru/v1.0.0/en/) · 🇷🇺 [Русская версия](ru/index.md)

---

# FISS — File-based Intellectual Space Standard

**Intellectual space** is the logical system of project knowledge, rules, state, context, and artifacts that supports collaboration between humans and AI agents. It is independent of storage technology.

In practice, its foundation can be organized as a `FISS/` directory in the project root. Within this directory, the team maintains useful context and links to other sources: code, documentation, task trackers, and tools.

**FISS (File-based Intellectual Space Standard)** is the filesystem-based realization of the intellectual-space model. It describes how to organize the `FISS/` directory so that a team member or AI agent can locate needed information and understand when to read it.

The standard defines organization, navigation, and the synchronization state needed to hand the intellectual space between work items; the project team defines the content and general work lifecycle. FISS does not prescribe product architecture, development methodology, toolchains, task tracking, or project documents beyond two required root files and documenting the chosen handoff mechanism in `FISS/BOOTSTRAP.md` (or in project rules under `FISS/knowledge/project/`, if used). Existing issue tracking, documentation, and version-control systems continue to fulfill their functions.

In this document, **MUST**, **MUST NOT**, and **REQUIRED** indicate normative requirements; **SHOULD**, **SHOULD NOT**, and **RECOMMENDED** indicate recommendations; **MAY** and **OPTIONAL** indicate optional choices. Examples do not require reproducing their exact structure.
