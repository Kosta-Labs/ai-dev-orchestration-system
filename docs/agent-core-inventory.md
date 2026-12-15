# Agent Core consolidation — 15 December 2026

The canonical source for this project family is [`agent-core/`](../agent-core/) inside **ai-dev-orchestration-system**. The standalone repository remains available as historical source.

This report replaces the earlier inventory at this path, whose statements that the standalone repository had been deleted and had no unique files were not supported by the current GitHub state.

## Exact comparison

| Item | Source | Canonical module before consolidation |
| --- | --- | --- |
| Repository | Kosta-Labs/agent-core | Kosta-Labs/ai-dev-orchestration-system |
| Ref | master | main |
| Commit | `7e59103e9743dfb35c5521c3500920b57ebf9aab` | `445565b9852fbee12520c171d8c51852523c2662` |
| Directory | repository root | `agent-core/` |

The complete Git trees were compared by path and blob SHA; neither response was truncated.

| Relation | Files | Action |
| --- | ---: | --- |
| Same path and bytes | 35 | Reuse the embedded files |
| Same path, different bytes | 3 | Keep embedded telemetry; preserve old bytes as reference snapshots |
| Source-only | 6 | Preserve standalone configuration and contribution notes under `docs/legacy/agent-core-standalone/` |
| Canonical-only | 5 | Keep the embedded task-queue implementation |

All 44 source files have a preserved location recorded in the [manifest](legacy/agent-core-standalone/manifest.json). This is a content consolidation with provenance, not a rewrite or import of the original Git history. The source repository and its existing commits are retained.

## What changes and what stays in place

The original workflow, ignore files, contribution notes, OpenCode configuration and empty workspace placeholder are retained as historical references. The nested workflow is not an active GitHub Actions workflow.

Older versions of `src/telemetry/error-collector.js`, `hooks.js` and `transport.js` are retained with a `.snapshot` suffix. The embedded versions and the five task-queue files remain unchanged. Runtime files were not modified in this cleanup.

## Runtime status

Repository consolidation is not a successful runtime test. At the audited commit:

- `runtime/orchestration/agent-runtime.js` has placeholder implementation/test steps that report completion through logs and status updates.
- `runtime/sandbox/executor.js` executes a child process in a temporary directory; it does not provide an operating-system isolation boundary.
- The telemetry hook source refers to `pipeline.#runStage` outside that class. This requires a separate code fix.

No application test suite or end-to-end agent run was executed as part of this documentation and preservation change.

## Scope of this report

This report does not verify claims about Obsidian vaults, live deployment, production readiness, or every GitHub issue/release in either repository. It does not authorize deleting repositories or treating a newer push date as evidence that all versions are redundant.
