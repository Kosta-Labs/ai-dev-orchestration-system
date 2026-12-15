# Agent Core: standalone reference files

The canonical module is [`agent-core/`](../../../agent-core/) in this repository.

This directory preserves the nine files whose bytes were not already present at the same path in the embedded module: six standalone-only files and three older telemetry versions. The other 35 files were already identical.

- Source: [Kosta-Labs/agent-core at 7e59103](https://github.com/Kosta-Labs/agent-core/tree/7e59103e9743dfb35c5521c3500920b57ebf9aab).
- [manifest.json](manifest.json) maps every one of the source's 44 files to its preserved location and Git blob SHA.
- The three older telemetry files end in `.snapshot` so they remain reference material.
- The nested workflow is historical configuration; it is not installed as an active workflow.
- Existing embedded telemetry and task-queue code remain unchanged.
- The original repository and its history remain available. No repository was deleted and no Git history was rewritten.

These files describe the old standalone setup, not the current integration procedure. The old workflow assumes a standalone root and uses `npm ci`, while that source snapshot has no package lockfile.

This consolidation does not establish that the runtime works. See the [current inventory](../../agent-core-inventory.md) for the comparison and known limitations.
