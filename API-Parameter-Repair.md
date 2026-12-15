# API: Parameter Repair

`td_tools.params` finds [parameters](https://docs.derivative.ca/Par_Class) whose
**active** expression or bind fails, and can clear those failures. It works in
two steps:

1. `inspect_broken_pars` only reports. It does not call parameter setters.
2. `clear_broken_pars` scans again and clears only failures it confirms again.

Source: [`src/td_tools/params.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/params.py)

```python
from td_tools import inspect_broken_pars, clear_broken_pars, BrokenPar, ParIssue, ClearBrokenParsReport
```

All five names are also importable from `td_tools.params`.

On this page:

- [inspect_broken_pars](#inspect_broken_pars)
- [clear_broken_pars](#clear_broken_pars)
- [Report records](#report-records)
- [Reason strings](#reason-strings)
- [What counts as broken](#what-counts-as-broken)
- [Scope](#scope)
- [Undo and partial edits](#undo-and-partial-edits)
- [Examples](#examples)

Terms:

- **Active source**: the expression text in `EXPRESSION` mode, or the bind
  text in `BIND` mode (see [`Par.mode`, `Par.expr` and `Par.bindExpr`](https://docs.derivative.ca/Par_Class)).
  Text stored for a mode that is not active is ignored.
- **Root**: the operator you pass in. Pass a live OP.

## inspect_broken_pars

```python
inspect_broken_pars(root: Any, *, recursive: bool = False) -> list[BrokenPar]
```

| Argument | Meaning |
|---|---|
| `root` | Operator to inspect. All its parameters are checked, built-in and custom. |
| `recursive` | `True` also inspects all descendants. Each operator path is visited once. |

Returns confirmed failures only, as `BrokenPar` records. Order: operator path,
then parameter name, both ascending.

Raises `RuntimeError("parameter inspection incomplete: ...")` when any
operator or parameter could not be inspected. It never returns a partial list
that looks like a clean scan.

Side effects: it evaluates user expressions (`par.eval()`) and some bind
sources (`owner.evalExpression(...)`). Those can cook operators, raise script
errors, or run their own side effects. It opens no undo block and calls no
parameter setters.

Runtime: TD, or any duck-typed objects offline (see [Examples](#examples)).
Traced as `params.inspect_broken_pars`.

## clear_broken_pars

```python
clear_broken_pars(root: Any, *, recursive: bool = False) -> ClearBrokenParsReport
```

Arguments are the same as `inspect_broken_pars`. It does its own scan. It does
not accept an earlier inspection result.

For each candidate, right before writing, it:

1. Evaluates the parameter again. If it is healthy now, it is skipped as
   `no_longer_broken`.
2. Compares mode, active source, parameter name and owner path with the scan.
   Any change is skipped as `source_changed`.
3. Clears the active source only (`expr = ""` or `bindExpr = ""`) and sets
   `mode` to `CONSTANT`. Then checks both writes were accepted.

It does not write `val`, `default`, export settings, or the inactive source.
After repair, the parameter uses its stored constant value. This is not a reset
to default and does not rebuild the intended expression.

Returns a `ClearBrokenParsReport`. It does **not** raise on inspection or
repair failures; those go in `report.failed`. Check `failed` before you treat
the run as a success. A second run on a repaired tree returns empty `changed`
and `failed`; the repaired parameters show up in `skipped` as `inactive_mode`.

It does not call `clearScriptErrors()`. Error badges left by failed evaluation
stay until you clear them yourself.

Runtime: TD or duck-typed objects offline. Traced as `params.clear_broken_pars`.

## Report records

All three are frozen dataclasses (`@dataclass(frozen=True)`). They hold only
strings and tuples, never TD objects, so you can keep them after operators are
deleted, or pass them to `dataclasses.asdict()` for logging. Each constructor
is traced (`BrokenPar.__init__`, `ParIssue.__init__`, `ClearBrokenParsReport.__init__`).

### BrokenPar

```python
BrokenPar(operator_path: str, parameter_name: str, prior_mode: str, reason: str, detail: str, source: str)
```

A confirmed failure. `prior_mode` is `"EXPRESSION"` or `"BIND"`. `source` is
the active source that failed. `detail` is `"<ExceptionType>: <message>"`.

### ParIssue

```python
ParIssue(operator_path: str, parameter_name: str, prior_mode: str, reason: str, detail: str)
```

A skip or failure. `prior_mode` is an upper-case mode name, or `"UNKNOWN"`.
Operator-level problems use `parameter_name="*"`. An unreadable path is
`"<unavailable>"`.

### ClearBrokenParsReport

```python
ClearBrokenParsReport(
    changed: tuple[BrokenPar, ...] = (),
    skipped: tuple[ParIssue, ...] = (),
    failed: tuple[ParIssue, ...] = (),
)
```

| Field | Contents | Order |
|---|---|---|
| `changed` | Parameters that were cleared, with their original source | path, then name |
| `skipped` | Inactive, healthy, inconclusive, or changed-since-scan parameters | path, name, reason |
| `failed` | Inspection, traversal, or repair failures | path, name, reason |

## Reason strings

| Reason | Where | Meaning |
|---|---|---|
| `expression_evaluation_failed` | inspect, `changed` | `par.eval()` raised in expression mode. |
| `missing_bind_master` | inspect, `changed` | A bind master exists but is no longer valid. |
| `bind_evaluation_failed` | inspect, `changed` | No master, and the bind source has a syntax error or raised when evaluated. |
| `inactive_mode` | `skipped` | Mode is not expression or bind. |
| `valid_expression` | `skipped` | Expression evaluated without raising. |
| `valid_bind` | `skipped` | A live bind master is present. |
| `null_bind` | `skipped` | No master; the bind evaluated to `None`. Not treated as broken. |
| `unresolved_bind` | `skipped` | No master; the bind evaluated to another value. Not treated as broken. |
| `bind_context_unavailable` | `skipped` | No master, and the bind source mentions `curPar`, `curBlock` or `curSeq`. These cannot be evaluated safely outside their native context. |
| `no_longer_broken` | `skipped` | Healthy at the repair recheck. |
| `source_changed` | `skipped` | Mode, source, name or owner path changed after the scan. |
| `inspection_failed` | `failed` | A parameter or operator could not be read. |
| `traversal_failed` | `failed` | An operator could not be visited. |
| `repair_failed` | `failed` | A write or its check failed. Detail ends with `the edit may be partial.` |

## What counts as broken

- **Expression:** `par.eval()` must raise. A `None` result, such as
  `op('missing')`, is healthy.
- **Bind with a master:** valid master is healthy; invalid master is broken.
- **Bind without a master:** a syntax error is broken. Sources that mention
  `curPar`, `curBlock` or `curSeq` (as names, attributes or string literals) are
  skipped. Other sources are evaluated with `owner.evalExpression`, with
  `curPar` bound to the parameter. An exception is broken. A value is skipped.

Parameter names never affect detection.

## Scope

- Default: `root`'s own parameters only.
- `recursive=True`: `root` and all descendants.
- Operators with `utility=True`, and operators of type `annotate` or
  `annotateCOMP`, are excluded with their whole subtree. An excluded root gives
  an empty result.
- The functions never scan the whole project on their own. You choose `root`.

## Undo and partial edits

In TD, all repairs in one call go into one `ui.undo` block named
`Clear broken parameters`. The block opens at the first write and closes in
`finally`. A run with nothing to repair opens no block. Outside TD, no undo
service is used.

The undo block is not a transaction. If clearing the source works but setting
the mode fails, that parameter can be half-edited. It is listed in `failed`,
later candidates still run, and nothing is rolled back automatically. Use TD
undo if needed.

## Examples

### In TouchDesigner

```python
from td_tools import inspect_broken_pars, clear_broken_pars

target = op('target')              # sibling of the calling DAT
for item in inspect_broken_pars(target, recursive=True):
    debug(item.operator_path, item.parameter_name, item.reason, item.detail)

report = clear_broken_pars(target, recursive=True)
if report.failed:
    for issue in report.failed:
        debug('not repaired:', issue.operator_path, issue.parameter_name, issue.detail)
```

Expected: one line per broken parameter, then an empty `failed` tuple when all
repairs succeed. Prerequisite: an operator named `target` next to the calling
DAT. Cleanup: use Edit > Undo to restore the cleared sources if needed.

### Offline, with duck-typed objects

The functions only need `path`, `pars()`, `name`, `mode`, `expr`, `bindExpr`,
`bindMaster` and `eval()`. The td-tools mock `Par` does not evaluate
expressions, so this example uses two tiny classes instead.

```python
from td_tools import inspect_broken_pars, clear_broken_pars


class FakePar:
    def __init__(self, name, expr):
        self.name, self.expr, self.bindExpr = name, expr, ''
        self.mode = 'EXPRESSION'
        self.bindMaster = None

    def eval(self):
        raise NameError("name 'missing_op' is not defined")


class FakeOp:
    path = '/project1/target'

    def __init__(self, pars):
        self._pars = pars

    def pars(self):
        return self._pars


target = FakeOp([FakePar('Gain', 'missing_op.par.x')])
print(inspect_broken_pars(target)[0].reason)  # expression_evaluation_failed
report = clear_broken_pars(target)
print(report.changed[0].parameter_name)       # Gain
print(target._pars[0].mode, repr(target._pars[0].expr))  # CONSTANT ''
print(clear_broken_pars(target).skipped[0].reason)        # inactive_mode
```
