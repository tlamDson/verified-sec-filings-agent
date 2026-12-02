# CLAUDE.md

The rules for this repository live in AGENTS.md, shared with every other agent:

@AGENTS.md

## Read before any task

Every chat and session reads these before it edits a file or asks the repo owner; the
orchestrator's hook refuses those until they are open. A rule that answers a question decides it:
apply it and name it.
- `CLAUDE.md` (this file)
- `AGENTS.md`
- `DEVELOPMENT.md`
- `CONTRIBUTING.md`
- `README.md` (search it for the task's topic)
- `docs/design.md` (search it for the task's topic)

## Claude-specific notes

- On Windows, run uv as `python -m uv` when `uv` is not on PATH.
- A read-only subagent may only locate code and must return a short list of files and functions; write tests and code yourself.
- While working, run only the checks that cover what you changed, with quiet output (`-q`). Run the full set once before pushing.
