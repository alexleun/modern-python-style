---
name: modern-python-style
description: Apply modern (2026) Python coding style to production software. Use when writing, reviewing, or refactoring Python for long-lived services, CLIs, data pipelines, or libraries — covering project structure, packaging (pyproject/uv), type hints, frozen dataclasses, enums, pure-vs-I/O separation, guard clauses, context managers, specific exceptions, structured logging, config models, parameterized SQL, pandas/NumPy shape-first code, testing, Ruff/Pyright/pytest, concurrency choice, profiling, and disciplined AI-assisted edits.
license: MIT
compatibility: Python 3.12+ (3.14 recommended baseline). Uses stdlib dataclasses/enums/logging/pathlib; optional uv, Ruff, Pyright, pytest.
metadata:
  author: alexleun
  version: "1.0"
---

# Modern Python Coding Style (2026)

Use this skill whenever Python code must survive in production: services, daemons,
CLIs, data pipelines, libraries. The goal is **clarity, correctness, testability and
reviewability** — not shorter code. Modern Python means an explicit data model,
small single-purpose functions, clear types, pure computation isolated from I/O,
reproducible environments, and automated quality gates.

## 0. Baseline and environment

- Target a pinned, supported interpreter. Declare it once in `pyproject.toml`
  (`requires-python`) and `.python-version`. Prefer 3.14 as the production baseline;
  adopt the next minor only after third-party wheels and tests are validated.
- Use one reproducible environment: `uv` (`uv init`, `uv add`, `uv sync`,
  `uv run`) when available; otherwise a project-local `.venv` plus pinned
  dependencies. Commit the lock file (`uv.lock`) and `.python-version`.
- Never rely on "it works on my machine": the same command must set up, run,
  lint, type-check and test.

## 1. Project structure

Avoid the single-file program that mixes CLI, DB, SQL, compute, multiprocessing,
logging and the main loop. Use a `src/` layout so tests import the installed
package, not stray working-directory modules.

```
project/
├── pyproject.toml          # metadata, deps, tool config
├── uv.lock / .python-version
├── src/<package>/
│   ├── __main__.py         # entry point only
│   ├── config.py           # CLI + env parsing, validation
│   ├── models.py           # domain dataclasses / enums
│   ├── database.py         # connections, SQL, transactions
│   ├── <domain>.py         # pure computation
│   ├── batch.py            # orchestration / batch I/O
│   ├── workers.py          # worker init + connection state
│   └── service.py          # cycles, dispatch, shutdown
└── tests/
    ├── test_<pure_fn>.py
    └── test_<integration>.py
```

Each module owns one concern: `config` parses/validates settings; `models` holds
data types; `database` owns I/O; pure computation depends on neither DB nor
multiprocessing nor the CLI. Keep the entry point (`__main__`) thin.

For an **existing** program, do not big-bang rewrite. The lowest-risk first step is
to introduce the domain types and separate pure compute from I/O, leaving SQL,
formulas and concurrency behavior unchanged (see §17).

## 2. Packaging: one `pyproject.toml`

Put metadata, runtime deps, dev tools and tool config in `pyproject.toml`; do not
scatter setup. Keep dev tools in `[dependency-groups]`.

```toml
[project]
name = "my-service"
version = "1.0.0"
description = "..."
requires-python = ">=3.14,<3.16"
dependencies = ["numpy", "pandas", "mysql-connector-python", "tqdm"]

[dependency-groups]
dev = ["pytest", "pytest-cov", "ruff", "pyright"]

[project.scripts]
my-service = "my_service.__main__:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
target-version = "py314"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "RUF"]

[tool.pyright]
include = ["src", "tests"]
typeCheckingMode = "strict"

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--import-mode=importlib", "-ra"]
```

Start Ruff with a small, explicit ruleset (E, F, UP, B, SIM, I) — do not enable
every rule at once. Enable Pyright strict module by module.

## 3. Type hints

Type hints are for readers, the IDE and the type checker — not decoration.

```python
from collections.abc import Sequence

type EventId = int
type AnalysisCode = int

def process_batch(jobs: Sequence[AnalysisJob]) -> list[EventResult]: ...
```

Annotate public functions, return types, and any non-obvious parameter. Use
`X | None` (not `Optional`), built-in generics (`list[str]`), and `type` aliases
for domain ids. If a signature needs a paragraph to explain its inputs, model the
inputs (§4).

## 4. Model domain data with frozen slotted dataclasses

Never pass important domain objects as untyped dicts. Dict keys fail only at
runtime, hide which fields are required, and are repeated everywhere.

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass(frozen=True, slots=True)
class Thresholds:
    averages: tuple[float, float, float, float]
    deviations: tuple[float, float, float, float]

@dataclass(frozen=True, slots=True)
class AnalysisJob:
    event_id: int
    logger_table: str
    movement_table: str
    begin_time: datetime
    start_skip_ratio: float
    end_skip_ratio: float
    thresholds: Thresholds
```

`frozen=True` stops workers mutating jobs; `slots=True` reduces memory for the many
job objects and prevents accidental attributes.

## 5. Enums for named domain values

Do not scatter `1`/`2` or string tags. Name them so readers never need a lookup.

```python
from dataclasses import dataclass
from enum import IntEnum, StrEnum

class AnalysisCode(IntEnum):
    NORMAL = 1
    ABNORMAL = 2

class EventStatus(StrEnum):
    OK = "ok"
    NO_RUNNING_TIME = "skip_no_running_time"
    NO_SAMPLES = "skip_no_samples"
    EMPTY_WINDOW = "skip_empty_window"
    ANALYSIS_ERROR = "error_analysis"
    DATABASE_ERROR = "error_database"

@dataclass(frozen=True, slots=True)
class EventResult:
    event_id: int
    status: EventStatus
    analysis_code: AnalysisCode | None = None
    abnormal_count: int = 0
```

Return `EventResult(...)`, never a positional tuple whose meaning the reader must
memorize.

## 6. Separate pure computation from I/O

Pure functions: same input → same output; no DB, network, files, globals,
`print()`, and no mutating the caller's DataFrame. I/O functions own SQL, files,
network, logging and environment access.

- Pure: `expand_samples`, `check_abnormal`, `build_message`.
- I/O: `fetch_samples`, `fetch_running_times`, `write_results`.

Pure functions are testable with plain data — no MariaDB, no worker processes.

## 7. Short functions, one job each, guard clauses

A function named `process_batch` must not also do skip handling, reconnect, MOV
lookup, window construction, sampling, sorting, slicing, analysis, message
building, update and commit. Make it an **orchestration** function whose steps are
named.

```python
def process_batch(jobs: list[AnalysisJob]) -> list[EventResult]:
    if not jobs:
        return []
    db = ensure_connection()
    running = fetch_running_times(db, jobs)
    windows, initial = build_event_windows(jobs, running)
    if not windows:
        return initial
    samples = fetch_samples_for_windows(db, windows)
    if not samples:
        return [*initial, *missing_samples(windows)]
    analyzed = analyze_windows(jobs, windows, samples)
    write_analysis_results(db, analyzed)
    return [*initial, *analyzed]
```

Prefer guard clauses (early `return`/`raise`) over deep nesting. The happy path
should read top-to-bottom.

## 8. Pattern matching only when states are explicit

`match` is clear for a closed set of states; use `if` for simple booleans.

```python
match result.status:
    case EventStatus.OK:
        counters.analyzed += 1
    case EventStatus.NO_SUMMARY | EventStatus.NO_RUNNING_TIME | EventStatus.NO_SAMPLES:
        counters.skipped += 1
    case EventStatus.ANALYSIS_ERROR | EventStatus.DATABASE_ERROR:
        counters.failed += 1
```

## 9. Paths and files

Use `pathlib`, never manual string concatenation. Always pass `encoding="utf-8"`
explicitly, even when the interpreter defaults to UTF-8 — it documents intent.

```python
from pathlib import Path
p = Path(base_dir) / "config" / filename
text = p.read_text(encoding="utf-8")
p.write_text(content, encoding="utf-8")
```

## 10. Manage resources and transactions structure-wise

Close cursors/files/sockets deterministically and make writes all-or-nothing.

```python
from contextlib import closing

with closing(db.cursor()) as cursor:
    cursor.execute(sql, params)
    rows = cursor.fetchall()

try:
    write_results(db, results)
    write_messages(db, messages)
    db.commit()
except Exception:
    db.rollback()
    raise
```

## 11. Catch specific exceptions; never fake success

`except Exception: print(...); return empty` turns SQL failures, bugs, `KeyError`,
`TypeError` and memory problems into "no data". Catch only what you can handle;
otherwise log context and re-raise.

```python
try:
    ...
except mysql.connector.Error:
    logger.exception("Database query failed")
    raise
```

Recover only at a layer that can actually recover (e.g. reconnect on
`OperationalError` at the task boundary, then re-raise if it still fails).

## 12. Log, don't print (production)

Use `logging`, one logger per module (`logging.getLogger(__name__)`). Configure
handlers once at the entry point; use leveled, structured `extra` fields and full
tracebacks via `logger.exception`. Rotate log files. Never log credentials or
secrets.

```python
logger.info(
    "Batch completed",
    extra={"logger_table": table, "events": len(jobs), "duration_seconds": elapsed},
)
logger.exception("Event analysis failed", extra={"event_id": job.event_id})
```

## 13. Configuration is a validated data model

Parse environment/CLI once into frozen dataclasses, then validate at startup. Do
not call `os.environ.get(...)` throughout the code.

```python
@dataclass(frozen=True, slots=True)
class DatabaseConfig:
    host: str
    port: int
    database: str
    user: str
    password: str

def validate_config(cfg: AppConfig) -> None:
    if cfg.workers < 1:
        raise ValueError("workers must be at least 1")
    if cfg.batch_size < 1:
        raise ValueError("batch_size must be at least 1")
    if cfg.polling_interval_seconds < 0:
        raise ValueError("polling_interval_seconds cannot be negative")
```

Required secrets must fail fast when absent; no usable credentials in source.

## 14. SQL: parameterize values, whitelist identifiers

Values go through placeholders. Identifiers (table names) cannot be parameterized,
so validate them against an allow-list/pattern.

```python
import re
LOGGER_TABLE_PATTERN = re.compile(r"LOGGER\d{2,3}(?:_MOV)?\Z")

def validate_table_name(name: str) -> str:
    if not LOGGER_TABLE_PATTERN.fullmatch(name):
        raise ValueError(f"Invalid Logger table name: {name!r}")
    return name

sql = f"""
SELECT timestamp, N1, N2, N3, N40, N41, N42, N43, N44, N45, N46, N47, N48, N49
FROM {validate_table_name(table)}
WHERE timestamp BETWEEN %s AND %s
ORDER BY timestamp
"""
cursor.execute(sql, (begin, end))
```

Select explicit columns rather than `SELECT *` where practical.

## 15. Pandas / NumPy: think shape first, loops last

Before writing an operation, state input shape, output shape, dtype, ordering and
NaN rule. Validate required columns at the boundary.

```python
REQUIRED_COLUMNS = {"timestamp", "N1", "N2", "N3", *(f"N4{i}" for i in range(10))}

def validate_sample_columns(samples: pd.DataFrame) -> None:
    missing = REQUIRED_COLUMNS.difference(samples.columns)
    if missing:
        raise ValueError(f"Missing required sample columns: {sorted(missing)}")

def expand_samples(samples: pd.DataFrame) -> pd.DataFrame:
    """Expand raw rows into 10 sub-samples.

    Input:  shape (n, 14)  — timestamp, N1, N2, N3, N40..N49
    Output: shape (n*10, 5) — timestamp, N1, N2, N3, N4
    """
```

Prefer vectorized array operations and broadcasting; preserve row-major ordering
when output ordering is observable.

## 16. No magic numbers; use named constants

```python
from typing import Final
N4_SAMPLES_PER_ROW: Final = 10
MOV_QUERY_CHUNK_SIZE: Final = 500
MINIMUM_DEVIATION: Final = 0.04
MAX_MESSAGE_CHARACTERS: Final = 14_121
```

Name a number when its meaning is not obvious from context (`range(4)` is fine).

## 17. Adopt modern style incrementally (lowest risk first)

For an existing codebase, do **not** rewrite everything. First refactor only the
domain types and pure/IO boundary, keeping SQL, formulas and concurrency behavior
identical:

1. `Thresholds`, `AnalysisJob` (frozen, slotted dataclasses)
2. `EventStatus`, `AnalysisCode` (enums)
3. `EventResult` (dataclass instead of tuple)
4. Extract pure functions from I/O

Then add types to boundaries, then tooling, then structural module moves. Each step
must keep a reference/equivalence test green.

## 18. Test the engineering rules, not just coverage %

Write deterministic tests for boundaries and invariants, ideally before or with the
change:

- value equal to upper/lower limit → normal; just outside → abnormal
- empty input / empty filtered window → explicit non-normal status
- NaN/NULL rule is documented and tested
- abnormal-value ordering preserved (timestamp-major, channel order)
- vectorized output matches the reference implementation exactly
- batch result equals per-event result

Run with `pytest` (`uv run pytest` where available). Separate pure tests from
DB/multiprocessing integration tests.

## 19. Automate style and types

- `ruff check . --fix` and `ruff format .` — consistent, reviewable diffs.
- `pyright` — strict, enabled module by module.
- CI gate: Ruff + Pyright + pytest all green before merge.

Configure editors to format and fix on save with Ruff.

## 20. Choose concurrency by workload

- I/O-bound (HTTP, sockets, many independent requests) → `asyncio`.
- CPU-bound pure-Python → `multiprocessing`.
- NumPy-heavy → NumPy already uses efficient native code; profile before adding
  processes.
- Do not switch to free-threaded builds/threads just because they exist; validate
  third-party extension support and real performance first.

Default production shape for a DB-backed analysis service: **DB batching + a bounded
worker pool + vectorized compute** — then measure.

## 21. Profile before optimizing

Measure each pipeline stage with `time.perf_counter` and log durations; use a
profiler for detail. Never guess the hot spot. Record: event count, workers, batch
size, environment, and result-mismatch count alongside any "N× faster" claim.

## 22. Discipline for AI-assisted changes

"Runs" is not "understood." For any non-trivial rewrite, keep: the original
implementation, the new implementation, a behavior-diff description, input/output
shapes, edge cases, equivalence tests, a benchmark, and a rollback method. Order:
reference test → rewrite → compare full output → profile → production trial →
replace.

## 23. Quick review checklist

- [ ] Interpreter and dependencies pinned (`pyproject.toml`, lock, `.python-version`).
- [ ] Modules have one responsibility; entry point is thin.
- [ ] Public functions typed; domain data in frozen/slotted dataclasses, not dicts.
- [ ] Domain values are enums, not bare `1`/`2`/string tags.
- [ ] Pure computation separated from I/O and independently testable.
- [ ] Functions are short; guard clauses keep the happy path unindented.
- [ ] Files via `pathlib` with explicit `encoding="utf-8"`.
- [ ] Cursors/resources closed; writes in a single transaction with rollback.
- [ ] Specific exceptions caught; failures logged and re-raised, never faked as empty.
- [ ] Structured logging, no `print()`, no secrets in logs, rotation configured.
- [ ] Config parsed/validated once as a data model; secrets fail fast.
- [ ] SQL values parameterized; identifiers allow-listed; explicit columns.
- [ ] Pandas/NumPy code documents shapes and validates required columns.
- [ ] Magic numbers named; behavior-preserving edge tests exist.
- [ ] Ruff + Pyright + pytest are the merge gate.
