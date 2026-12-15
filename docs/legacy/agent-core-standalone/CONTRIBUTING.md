# Contributing

## Development

```bash
npm test        # run tests
npm start       # run orchestrator
```

## Issue-Driven Development

This project follows the AGENTS.md multi-agent workflow:

1. Create an Issue describing the task
2. The pipeline processes it through Architect → Backend + Frontend → QA → Review
3. Results are stored in `.work/issues/<id>-<slug>/`

## Adding Templates

1. Create `.md` file in `templates/`
2. Use `[var]` for variables, `{% if %}` for conditionals, `{% each %}` for loops
3. Register the template in the agent that uses it
