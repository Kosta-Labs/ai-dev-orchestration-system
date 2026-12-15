# AI Dev Orchestration System

**Experimental Node.js project for GitHub Issue → agent workflow → pull request orchestration.**

The repository contains a CLI, GitHub and local-filesystem adapters, a LangGraph workflow, output validation, file-writing components, and an embedded Agent Core module. It is a prototype for exploring these boundaries; a complete autonomous development cycle has not been demonstrated by this cleanup.

## Project map

| Area | Purpose |
| --- | --- |
| [`bin/`](bin/) | CLI entrypoint |
| [`runtime/`](runtime/) | CLI, adapters, graph execution, validation and execution components |
| [`agent-core/`](agent-core/) | Canonical embedded Agent Core implementation |
| [`adapters/`](adapters/) | Integration adapters |
| [`test/`](test/) | Component tests |
| [`docs/`](docs/) | Architecture and integration notes |

## Agent Core lives here

The earlier [standalone Agent Core](https://github.com/Kosta-Labs/agent-core) is historical. Its shared implementation already existed in `agent-core/`; the remaining standalone configuration and older telemetry versions are now preserved with exact source hashes.

Read the [consolidation inventory](docs/agent-core-inventory.md) and [source manifest](docs/legacy/agent-core-standalone/manifest.json). Existing runtime code and source history were preserved.

## Status and limitations

- Some orchestration stages are placeholders: the implementation and test stages in [`agent-runtime.js`](runtime/orchestration/agent-runtime.js) update progress and logs without doing the work their messages describe.
- The [executor](runtime/sandbox/executor.js) uses child processes in a temporary directory. It is not a security sandbox.
- The embedded telemetry hook has a known private-field syntax issue. The presence of tests does not establish that every runtime path passes.

These limitations are visible in the reviewed source. No claim is made here that the current full pipeline or test suite passes.

## Development

The package declares Node.js 18 or newer. From a local development checkout:

```bash
npm install
npm test
```

These are the package's development commands, not a report of a successful run. Review configuration and the limitations above before running agent workflows.

See [AI_README.md](AI_README.md) for the existing integration guide. Architectural goals and documented future behavior should be checked against the actual code.

## License

[MIT](LICENSE)
