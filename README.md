# modern-python-style

A modern Python (3.14) coding style guide for production software — packaging, typing, dataclasses, pure/IO separation, logging, testing, Ruff/Pyright.

## What this is

A concise, opinionated, practical style guide for Python that has to survive in
production: long-lived services, daemons, CLIs, data pipelines, and libraries.

It is written as an **agent skill** (`SKILL.md`, with YAML frontmatter) but reads
as a general guide for humans too.

Modern Python is not about writing shorter code. It is about:

- an explicit data model,
- small single-purpose functions,
- clear types,
- pure computation isolated from I/O,
- reproducible environments,
- automated quality gates.

## Contents

`SKILL.md` covers:

1. Baseline and environment (pinned interpreter, `pyproject.toml`, `.python-version`)
2. Project structure (`src/` layout, thin entry point)
3. Packaging with one `pyproject.toml`
4. Type hints
5. Frozen, slotted dataclasses for domain data
6. Enums for named domain values
7. Separating pure computation from I/O
8. Short functions and guard clauses
9. Pattern matching, used sparingly
10. `pathlib` with explicit UTF-8
11. Context managers and transactions
12. Catching specific exceptions (never faking success)
13. Structured logging, not `print()`
14. Configuration as a validated data model
15. Parameterized SQL and identifier allow-listing
16. Pandas / NumPy: shape first, loops last
17. Named constants instead of magic numbers
18. Adopting modern style incrementally
19. Testing engineering rules, not just coverage
20. Automating style and types (Ruff, Pyright, pytest)
21. Choosing concurrency by workload
22. Profiling before optimizing
23. Discipline for AI-assisted changes
24. A quick review checklist

## Using it

**As an agent skill** — copy `SKILL.md` into your tool's skills directory, e.g.:

```
.opencode/skills/modern-python-style/SKILL.md
```

The YAML frontmatter (`name`, `description`) is what an agent uses to decide when
to load it.

**As a human guide** — read `SKILL.md` directly. The “Quick review checklist” near
the end doubles as a pull-request checklist.

## Starter template

Copy [`templates/pyproject.toml`](templates/pyproject.toml) to your project root as
`pyproject.toml`, then adjust the name, description, entry point, and runtime
dependencies.

## Scope

- **Python:** 3.12+ (3.14 recommended production baseline).
- **Dependencies:** standard library only for the guidance itself; `uv`, Ruff,
  Pyright, and pytest are optional tooling recommendations.

## License

MIT — see [LICENSE](LICENSE).
