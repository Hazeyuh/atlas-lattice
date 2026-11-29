# Atlas Lattice

A lightweight, flat Markdown rule network for unifying behavior, context routing, and cross-client collaboration across multiple AI coding agents and harnesses (e.g., Codex, Claude Code, Gemini CLI, and desktop clients).

## Why Atlas Lattice

When working across multiple AI clients, models, and accounts, each harness brings different defaults, context-loading behaviors, and levels of filesystem awareness. Switching clients mid-task often leads to inconsistent code style, duplicated instructions, or broken context.

Atlas Lattice solves this by separating **a minimal always-loaded entrypoint** from **task-routed domain modules**, keeping a single source of truth on disk that any client can symlink or reference.

## Architecture & Design Thinking

```mermaid
flowchart TD
    Clients["Multi-Client Entrypoints (Codex / Claude / Gemini / Desktop)"] -->|Symlink| Entry["Global Entry AGENTS.md (Core Principles + Task Router)"]
    Clients -->|Symlink| SkillsRepo["Dedicated Skills Library (Metadata Discovery -> Dynamic On-Demand Load)"]
    Entry -->|Everyday Questions| Core["Answer From Core Rules; No Additional Global Pre-Reads"]
    Entry -->|Read On Project Entry| Project["Local AGENTS.md / README.md"]
    Entry -->|Read Before Coding| Coding["coding.md"]
    Entry -->|Task Trigger Only| Domain["Domain Modules (writing / skills / project-agents / principles / reports / maintenance)"]
    Entry -->|Local & Cross-AI| Collab["Collaboration Templates (local-manage / agent-interaction / cross-ai)"]
```

- **Single Always-On Core**: `AGENTS.md` holds core working principles, everyday reply style, operational boundaries, and a conditional routing table. Daily questions, discussions, and routine terminal checks need no additional global pre-reads.
- **Task-Triggered Loading**: Read a project's local `AGENTS.md`/`README.md` on entry. Load domain modules only when their specific trigger applies: `coding.md` before engineering changes, `project-agents.md` for directory or project-entry documentation changes, and `writing.md` for substantial document work. Reuse already-read, unchanged instructions.
- **Engineering & Verification**: Engineering rules specify removal of obsolete interfaces after checking callers, reuse of mature dependencies, end-to-end data contracts, and advance notice of acceptance criteria followed by real verification. Use plain names for ordinary work and short names only for reusable modules.
- **Selective Skills**: Use no skill by default. Load a specialized workflow when it materially improves the result, preserve user constraints, and state actual skill use in the final reply.
- **Dedicated Dynamically-Loaded Skills Library**: Skills live in a dedicated shared repository (`<SHARED_SKILLS_DIR>`), decoupled from rule files and symlinked into every client's skill-discovery directory. Clients discover only lightweight skill metadata upfront and dynamically load full `SKILL.md` instructions, scripts, and references only when a task triggers them—keeping personal skills single-source and platform/plugin skills aliased without duplicating content.
- **Human vs. AI Separation in Projects**: Defined in `project-agents.md`, project roots keep a single human-facing navigation file and clean folder names without numeric prefixes, while AI-only logs, caches, and intermediate artifacts live in `.work/` or `_system/`. Project `AGENTS.md` files record only local purpose, module boundaries, and real verification commands without duplicating global rules.
- **Coordinator & Task Owner Collaboration**: `cross-ai.md` and `agent-interaction.md` establish a pattern for delegating bounded subtasks via short task briefs and sharing read-only session history across clients.

## Repository Structure

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Global entrypoint: core principles and task-based router |
| [principles.md](principles.md) | Full working principles, requirement analysis, and file collaboration |
| [coding.md](coding.md) | Architecture, refactoring, debugging, testing, and PR/Git standards |
| [writing.md](writing.md) | Prose, technical documentation, and Markdown collaboration rules |
| [skills.md](skills.md) | Skill selection, announcement, and shared maintenance pattern |
| [reports.md](reports.md) | Scientific/engineering reports, data consistency, and delivery checks |
| [project-agents.md](project-agents.md) | Project-level `AGENTS.md` and directory organization rules |
| [maintenance.md](maintenance.md) | Ongoing maintenance and single-source-of-truth rules |
| [local-manage.md](local-manage.md) | Generalized template for local environment, process, and resource management |
| [agent-interaction.md](agent-interaction.md) | Generalized template for cross-client session continuity and history lookup |
| [cross-ai.md](cross-ai.md) | Generalized template for multi-AI task delegation and verification |

## References & Adopted Principles

Atlas Lattice synthesizes ideas from open-source agent guidelines and engineering research:

- **[khasky/awesome-agents-md](https://github.com/khasky/awesome-agents-md)**: Short entrypoint with conditional routing; length alone is not complexity; behavior-preserving refactoring; backward tracing and falsifiable checks in debugging; contract-based testing; verifying running processes adopt new configs.
- **[OpenAI Agents Python `AGENTS.md`](https://github.com/openai/openai-agents-python/blob/main/AGENTS.md)**: Routing by modification target; explicit ownership of state and normalization; tracing fields end-to-end; protecting surviving state across async cancellation or retries.
- **[Google ADK `AGENTS.md`](https://github.com/google/adk-python/blob/main/AGENTS.md)**: Establishing a concise mental model first before pointing to architecture docs and environment skills.
- **[OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)**: Enforcing architectural boundaries with tools, linters, and tests rather than prose alone; improving the environment when failures repeat.
- **[Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)**: Reusing existing progress records and real startup/verification entrypoints for long-running tasks.
- **Environment-First Principle (Lauren / pstack)**: Fix the environment before lecturing the agent, prioritized as: architecture & data structures → lint/tests/CI → skills & rules → human review.
- **Codex `AGENTS.md` & Skills Loading Mechanics**: Directory metadata itself carries context cost, making sharp trigger conditions and minimal entrypoint duplication as important as short rule files.

## Quick Start

1. Clone this repository to a stable local path (e.g., `~/AgentRules`).
2. Symlink `AGENTS.md` to your client global rule locations (for example, `~/.codex/AGENTS.md`) or include it in your global agent instructions.
3. Replace placeholder paths (`<AGENT_RULES_DIR>`, `<SHARED_SKILLS_DIR>`) and customize the local resource tables in `local-manage.md`, `agent-interaction.md`, and `cross-ai.md` for your machine.

## Public Snapshot & Privacy

This public snapshot, updated on **2026-11-29**, incorporates the local rule revision from **2026-11-28**. It replaces the earlier mandatory writing/skills pre-reads with one always-loaded core and precise task triggers, and refreshes engineering, documentation, reporting, maintenance, and collaboration rules.

Repository links are relative. Machine-specific resource paths, device identities, organization services, model/provider defaults, private writing samples, and remote deployment details are omitted or represented by placeholders. Skills, credentials, session databases, and local deployment scripts are not bundled. Configure those privately on each machine; remote deployments should carry only rules applicable to that environment.
