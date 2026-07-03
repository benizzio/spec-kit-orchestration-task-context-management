# Spec Kit Orchestration Task Context Management

Spec Kit extension for agent task execution with bounded context, parent-orchestrator control, and clean-context subagent work units.

## Overview

This extension rewrites only the active feature `tasks.md` after `/speckit.tasks` has generated it. It does not modify `.specify/templates/` or any other Spec Kit template, so it remains independent of future Spec Kit template upgrades.

The generated orchestration section turns a normal task checklist into an implementation control plane for `/speckit.implement`:

- parent orchestrator rules
- required subagent handoff packet
- parent verification gate
- context compaction recovery procedure
- ordered work-unit ledger mapped to the existing task IDs
- optional subagent handoff examples

## Commands

- `/speckit.orchestration-task-context-management.prepare`: Analyze the active feature `tasks.md` and insert or refresh the context-orchestration work-unit ledger.
- `/speckit.orchestration-task-context-management.validate`: Read-only validation that the active feature `tasks.md` has a complete, current orchestration ledger before `/speckit.implement` starts.

## Hooks

The extension declares these hooks:

- `after_tasks`: optionally run `prepare` immediately after task generation, before a normal after-task commit hook.
- `before_implement`: always run `validate` before implementation starts.

## Installation

From a Spec Kit project:

```bash
specify extension add --dev /path/to/spec-kit-orchestration-task-context-management
```

## Usage

After generating tasks, run:

```text
/speckit.orchestration-task-context-management.prepare
```

Then start implementation normally:

```text
/speckit.implement
```

If the ledger is missing or stale, the pre-implement validation hook stops and tells you to refresh the task file with `prepare`.

## Safety Model

- Edits only `specs/<feature>/tasks.md`.
- Never edits `.specify/templates/tasks-template.md`.
- Preserves existing task IDs, descriptions, checkbox states, bugfix notes, and user-story phases.
- Replaces only generated orchestration sections when refreshing.
- Refuses to continue when task IDs are duplicated, placeholders remain, or the ledger cannot cover every task exactly once.

## Version

Current version: `0.0.0`.
