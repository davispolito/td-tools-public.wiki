# API: Preset Adapters (`td_tools.presets.protocol`)

An **adapter** turns part of an owner's state into [records](API-PresetLibrary#records) and back. A recall is a **transaction**: every participant is checked before anything is written, and everything already written is rolled back when any step fails.

[PresetMixin](API-PresetMixin) uses `ParameterAdapter` for the owner's custom parameters. You add more adapters through `presetAdapters()`.

Source: [`src/td_tools/presets/protocol.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/presets/protocol.py)

```python
from td_tools import ParameterAdapter                    # exported by td_tools
from td_tools.presets import (PresetAdapter, PresetTransaction, ParameterTransaction,
                              TableAdapter, TableTransaction)
from td_tools.presets.protocol import parameter_record, bind_root   # helpers in protocol.__all__
```

## Terms

- **Owner:** the [COMP](https://docs.derivative.ca/COMP_Class) an adapter reads from. For `PresetMixin`, the preset owner.
- **Adapter name:** the `owner` field of the adapter's records. Records may also use owners nested under it: `"<name>/<anything>"`. `"."` means the owner itself.
- **Bind:** a [parameter](https://docs.derivative.ca/Par_Class) in bind mode reads its value from another parameter, its **master**. A chain of binds ends at the **bind root**, the first master not in bind mode.
- **Operator reference:** a parameter whose value is an operator (OP, COMP, TOP, CHOP, SOP, DAT, MAT, POP, OBJ/Object, PanelCOMP styles, or `isOP`).

## Record ownership

- An adapter's records carry `owner` equal to its `name`, or nested under it.
- When an adapter runs inside a child, `PresetMixin` adds `child/<key>/` in front for storage and removes it again on recall. An adapter always sees owners relative to itself.
- On recall, an adapter receives only the records whose owner equals or is nested under its name. If there are none, its `transaction()` is not called.

---

## Protocols

Both protocols are `typing.Protocol` classes marked `runtime_checkable`. `isinstance()` checks only that the members exist, not their signatures. Not traced.

### `PresetAdapter`

```python
class PresetAdapter(Protocol):
    name: str
    def capture(self, owner: Any) -> list[Record]: ...
    def transaction(self, owner: Any, records: Iterable[Mapping[str, Any]], *,
                    source_path: str | None = None) -> PresetTransaction: ...
```

- `name`: the record owner prefix. Give each adapter of one owner a unique name, and not `"."`.
- `capture(owner)`: read state and return valid records. Raise to fail the capture (and the save).
- `transaction(owner, records, *, source_path=None)`: build a transaction that will write `records`. `source_path` is the path of the owner the records were captured on. Raise to fail the recall before any write.

### `PresetTransaction`

```python
class PresetTransaction(Protocol):
    def preflight(self) -> None: ...
    def begin(self) -> None: ...
    def ready(self) -> bool: ...
    def verify(self) -> None: ...
    def rollback(self) -> None: ...
    def commit(self) -> None: ...
    def release(self) -> None: ...
```

| Method | Contract |
|---|---|
| `preflight()` | Check everything. Write nothing. Raise to fail the recall. |
| `begin()` | Journal the before-state of each item, **then** write it. Called once. |
| `ready()` | `True` when asynchronous work has settled. Polled once per frame until `True` or timeout. |
| `verify()` | Read back what was written. Raise if it does not match. |
| `rollback()` | Restore the journal **synchronously**. |
| `commit()` | Make the write final. |
| `release()` | Drop the journal and recovery data. Errors become warnings. |

The rollback contract:

- `rollback()` is called once. `ready()` is never polled after it. So rollback must finish before it returns, or own its own settling.
- The transaction is on the rollback list **before** `begin()` is called. `rollback()` therefore also runs after a `begin()` that raised partway, or before it wrote anything. Journal each item before writing it, and restore only what you journaled.
- `rollback()` can also run after `release()`, when a step after release fails (see [Rollback limits](API-PresetMixin#rollback-limits)). Make it a no-op then.
- If `rollback()` raises, the other transactions are still rolled back, and the error is reported.

### `WriteHook`

```python
WriteHook = Callable[[Any, Any, dict[str, Any]], bool]
```

`hook(par, value, record) -> bool`. `True` means the hook wrote the value and the default write is skipped. `PresetMixin.presetWriteParameter` is one. See [presetWriteParameter](API-PresetMixin#presetwriteparameter).

### Custom adapter example

<!-- offline-check -->
```python
import os, tempfile
from td_tools import td_mock, BaseEXT, ParTemplate, PresetMixin
from td_tools.presets import PresetAdapter, PresetError, PresetTransaction

class NoteAdapter:
    """Saves one Python string kept on the extension."""
    name = "note"
    def __init__(self, ext):
        self.ext = ext
    def capture(self, owner):
        return [{"owner": self.name, "parameter": "text", "style": "Str", "mode": "CONSTANT",
                 "constant": self.ext.note, "expression": "", "bind": ""}]
    def transaction(self, owner, records, *, source_path=None):
        return NoteTransaction(self.ext, list(records)[0]["constant"])

class NoteTransaction:
    def __init__(self, ext, value):
        self.ext, self.value, self.journal = ext, value, None
    def preflight(self):
        if not isinstance(self.value, str):
            raise PresetError("note must be text")
    def begin(self):
        self.journal = (self.ext.note,)      # journal first
        self.ext.note = self.value           # then write
    def ready(self): return True
    def verify(self):
        if self.ext.note != self.value:
            raise PresetError("note did not read back")
    def rollback(self):
        if self.journal is not None:         # only what was journaled; no-op after release
            self.ext.note = self.journal[0]
    def commit(self): pass
    def release(self): self.journal = None

class PadEXT(PresetMixin, BaseEXT):
    presetKind = "pad"
    def __init__(self, ownerComp):
        self.note = ""
        ParTemplate("Rate", par_type="Float", default=1.0,
                    help="Steps per beat.").createPar(ownerComp.appendCustomPage("Pad"))
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)
        PresetMixin.__init__(self, ownerComp)
    def presetAdapters(self):
        return [NoteAdapter(self)]

os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    pad = td_mock.COMP("project1").create("baseCOMP", "pad")
    ext = PadEXT(pad)
    print(isinstance(NoteAdapter(ext), PresetAdapter),
          isinstance(NoteTransaction(ext, ""), PresetTransaction))   # True True
    ext.note = "first"
    ext.SavePresetAs("A")
    ext.note = "second"
    print(ext.RecallPreset("A")["success"], ext.note)              # True first
```

---

## `ParameterAdapter`

```python
class ParameterAdapter:
    def __init__(self, names: Iterable[str] | None = None, *, name: str = ".",
                 target: str | None = None) -> None
```

Capture and restore parameters by name, on the owner or on an operator inside it.

- `names`: parameter names. `None` means every custom parameter except Pulse, Momentary, Header and Sequence styles and read-only ones. With explicit names, built-in parameters are allowed.
- `name`: the record owner. `"."` is the owner itself.
- `target`: an operator path **relative to the owner**, resolved with `owner.op(target)`. Any operator family works. A target adapter needs its own `name`; `"."` is refused.

**Raises** `ValidationError` for duplicate names, an empty or absolute `target`, or a target adapter named `"."`. **Traced:** yes.

Attributes: `names: list[str] | None`, `name: str`, `target: str | None`.

Sequences: every sequence that owns a captured block parameter adds one count record (`style="Sequence"`, `mode="CONSTANT"`, `constant=numBlocks`). Recall resizes the sequence before writing block parameters.

Operator references are saved relative to the **owner** COMP, also for a target adapter: a child is `anim/scurve_vel`, a sibling of the owner is `../shared/lut`, the owner itself is `.`. Recall resolves the path from the receiving owner. Empty stays empty. A reference that does not resolve at capture keeps its raw text. Old records with absolute paths still resolve.

### `parameters`

```python
parameters(self, owner: Any) -> list[Any]
```

Resolve the parameters to capture on `owner` (or its target). **Raises** `PresetError` for a missing target or a missing named parameter. **Traced:** yes.

### `sequences`

```python
sequences(self, owner: Any) -> list[Any]
```

Sequences that own a captured block parameter, in first-seen order. **Traced:** yes.

### `capture`

```python
capture(self, owner: Any) -> list[Record]
```

One record per parameter (see [parameter_record](#parameter_record)) plus one count record per sequence, canonical and sorted. **Raises** `PresetError` (missing target or parameter, unreadable bind) and `ValidationError`. **Side effects:** none. **Traced:** yes.

### `transaction`

```python
transaction(self, owner: Any, records, *, source_path: str | None = None) -> ParameterTransaction
```

Build a `ParameterTransaction`. For a target adapter, the target is resolved now (after the prepare phase may have created it), the transaction runs on the target, and `context_path` and `reference_owner` are the owner. **Raises** `PresetError` for a missing target, before any participant writes. **Traced:** yes.

## `ParameterTransaction`

```python
class ParameterTransaction:
    def __init__(self, owner: Any, records: Iterable[Mapping[str, Any]], *,
                 source_path: str | None = None, owner_name: str = ".",
                 context_path: str | None = None, reference_owner: Any = None,
                 write_hook: WriteHook | None = None) -> None
```

Journaled restore of parameter records and sequence counts on one operator.

- `owner`: the operator whose parameters are written.
- `records`: validated with `canonical_records` (raises `ValidationError`). Each record's `parameter` is looked up on `owner`. The record's `owner` field is not used for lookup.
- `source_path`: where the records were captured. Used by the provenance rule below.
- `owner_name`: stored for reference.
- `context_path`: the path compared with `source_path`. Default: `owner.path`.
- `reference_owner`: the COMP operator paths are relative to. Default: `owner`.
- `write_hook`: see [WriteHook](#writehook). `PresetMixin` sets it after construction.

Public attributes: `owner`, `records`, `source_path`, `owner_name`, `context_path`, `reference_owner`, `write_hook`, `count_records` (style `Sequence`), `par_records` (the rest). **Traced:** constructor and all seven protocol methods.

### How parameter records are written

The plan is chosen per record against the receiving parameter. "Another owner" means `source_path` is set and differs from the context path.

| Receiving parameter | Record | What happens | Verify checks |
|---|---|---|---|
| bound | not expression | Value goes to the **bind root**; the bind stays. Nothing is written if the parameter already reads that value. Without a root, the value is assigned through the bind. | still bound, reads the value |
| bound | expression | Allowed only when the bind root is already in expression mode with the same text. Nothing is written. Otherwise preflight fails. | root still holds the expression |
| not bound | bind, from another owner | Written as a **constant** with the bound value. A bind is never moved to another owner. | constant mode, reads the value |
| not bound | expression (or bind text), from another owner | Allowed only when the parameter already holds the same expression and bind text. Otherwise preflight fails. | full record matches |
| not bound | anything else | Mode, bind text, expression and constant are written as recorded. | full record matches |

Other write rules:

- On a **custom** numeric parameter, enabled `clampMin`/`clampMax` are turned off only around the raw assignment, then restored. Built-in parameters are written with their clamps in place (TouchDesigner refuses clamp changes on built-ins).
- A menu parameter (not StrMenu) refuses a constant that is not one of its menu names.
- Block parameters beyond the current block count are checked against block 0 as a template.
- BaseEXT callbacks of the owner are suspended while a sequence's block count changes.

### Phases

- `preflight()`: check counts (positive, within `maxBlocks`), restorable modes, block indexes, existence, read-only, style match, finite numbers, the write plan, menu values, and operator paths. Raises `PresetError`. Writes nothing.
- `begin()`: resize sequences (journaling every block parameter first), then for each record journal the parameter, choose the plan, call `write_hook`, and write unless the hook returned `True`. A hook that returns a non-bool raises `PresetError`. A second `begin()` raises `PresetError("Transaction already begun")`.
- `ready()`: always `True`.
- `verify()`: read back counts and every parameter as in the table. Raises `PresetError`.
- `rollback()`: see below.
- `commit()`: does nothing.
- `release()`: clears the journal.

### Rollback

1. Shrink or grow each resized sequence back to its old count. This is refused (and reported) if the count, or a row the recall added, changed after the recall wrote it.
2. Restore each journaled parameter in reverse order: mode, bind text, expression and constant. A parameter that was retired or replaced is not written; that is reported. A sequence parameter edited by someone else after the recall wrote it is kept; that is reported.
3. If the recall wrote through a bind and changed the bind root, restore the root's mode, expression and value.
4. Restore the block parameters journaled when the sequence was resized.

Every item is attempted. Failures are raised together as `PresetError("<owner path>: rollback incomplete: ...")`. The journal is cleared either way.

<!-- offline-check -->
```python
from td_tools import td_mock, ParTemplate
from td_tools.presets import ParameterAdapter, ParameterTransaction, PresetError

owner = td_mock.COMP("project1").create("baseCOMP", "lamp")
page = owner.appendCustomPage("Lamp")
ParTemplate("Level", par_type="Float", default=0.5, help="Lamp level, 0 to 1.").createPar(page)
ParTemplate("Color", par_type="Str", default="white", help="Lamp color name.").createPar(page)

records = ParameterAdapter(["Level", "Color"]).capture(owner)
owner.par.Level.val, owner.par.Color.val = 0.1, "red"

tx = ParameterTransaction(owner, records)
tx.preflight(); tx.begin(); tx.verify()
print(owner.par.Level.eval(), owner.par.Color.eval())     # 0.5 white
tx.rollback()
print(owner.par.Level.eval(), owner.par.Color.eval())     # 0.1 red

try:
    ParameterTransaction(owner, [{**records[0], "parameter": "Missing"}]).preflight()
except PresetError as exc:
    print(exc)                                            # ... has no parameter Missing
```

### Target example

<!-- offline-check -->
```python
from td_tools import td_mock, ParTemplate
from td_tools.presets import ParameterAdapter

owner = td_mock.COMP("project1").create("baseCOMP", "steps")
mixer = owner.create("baseCOMP", "mixer")
ParTemplate("Level", par_type="Float", default=0.5,
            help="Mixer level, 0 to 1.").createPar(mixer.appendCustomPage("Mix"))

adapter = ParameterAdapter(["Level"], name="mixer", target="mixer")
records = adapter.capture(owner)
print(records[0]["owner"], records[0]["parameter"])        # mixer Level
mixer.par.Level.val = 0.9
tx = adapter.transaction(owner, records)
tx.preflight(); tx.begin(); tx.verify(); tx.commit(); tx.release()
print(mixer.par.Level.eval())                              # 0.5
```

---

## `TableAdapter`

```python
class TableAdapter:
    def __init__(self, names: Iterable[str], *, name: str = "tables") -> None
```

Capture and restore the rows of Table DATs.

- `names`: DAT paths relative to the owner, resolved with `owner.op(name)`. Paths with `/` work. Nonempty and unique.
- `name`: one path segment, not `"."`.

Each table becomes one record: `owner="<name>/<dat>"`, `parameter="rows"`, `style="Table"`, `mode="CONSTANT"`, `constant` = JSON text of the rows (a list of lists of strings).

**Raises** `ValidationError` for empty or duplicate `names`, or a bad `name`. **Traced:** yes.

Attributes: `names: list[str]`, `name: str`.

### `tables`

```python
tables(self, owner: Any) -> list[tuple[str, Any]]
```

Resolve `(name, dat)` pairs. **Raises** `PresetError` when an operator is missing or has no `rows()`. **Traced:** yes.

### `capture`

```python
capture(self, owner: Any) -> list[Record]
```

One record per table. Cell values are read as strings. **Raises** `PresetError` for a missing table. **Traced:** yes.

### `transaction`

```python
transaction(self, owner: Any, records, *, source_path: str | None = None) -> TableTransaction
```

Builds a `TableTransaction`. `source_path` is accepted and not used. **Traced:** yes.

## `TableTransaction`

```python
class TableTransaction:
    def __init__(self, owner: Any, records: Iterable[Mapping[str, Any]], *,
                 source_path: str | None = None, adapter_name: str = "tables") -> None
```

Journaled restore of Table DAT rows. Records must have owner `<adapter_name>/<dat>`, parameter `rows` and style `Table`.

- `preflight()`: each DAT exists, each record is constant, each constant is a JSON list of string lists. Raises `PresetError`.
- `begin()`: for each table, journal its rows, then `clear()` it and `appendRow()` each saved row.
- `ready()`: always `True`.
- `verify()`: rows read back equal the saved rows.
- `rollback()`: write back each journaled table, in reverse order. A table that no longer exists is skipped. Other failures (for example, TouchDesigner refusing to edit a DAT) do not stop the rest; they are raised together.
- `commit()`: does nothing. `release()`: clears the journal.

**Traced:** constructor and all seven protocol methods.

<!-- offline-check -->
```python
from td_tools import td_mock
from td_tools.presets import TableAdapter
from td_tools.presets.protocol import table_rows

owner = td_mock.COMP("project1").create("baseCOMP", "steps")
pattern = owner.create("tableDAT", "pattern")
pattern.appendRow(["1", "0", "1", "0"])

adapter = TableAdapter(["pattern"])
records = adapter.capture(owner)
print(records[0]["owner"], records[0]["constant"])     # tables/pattern [["1", "0", "1", "0"]]
pattern.clear(); pattern.appendRow(["0", "0", "0", "0"])
tx = adapter.transaction(owner, records)
tx.preflight(); tx.begin(); tx.verify()
print(table_rows(pattern))                             # [['1', '0', '1', '0']]
tx.rollback()
print(table_rows(pattern))                             # [['0', '0', '0', '0']]
```

---

## Helper functions

All are in `td_tools.presets.protocol.__all__`. None are traced. None write to operators.

### `owner_matches`

```python
owner_matches(owner: str, name: str) -> bool
```

`True` when `owner == name` or `owner` starts with `name + "/"`.

### `relative_owner`

```python
relative_owner(owner: str, name: str, relative_name: str) -> str
```

Rewrite `owner` (equal to or under `name`) so its root is `relative_name`. With `relative_name="."`, `"child/kick/tables/x"` under `"child/kick"` becomes `"tables/x"`.

### `mode_name`

```python
mode_name(par: Any) -> str
```

The parameter's mode as an uppercase string (`"CONSTANT"`, `"EXPRESSION"`, `"BIND"`, `"EXPORT"`). `"CONSTANT"` when the parameter has no mode.

### `scalar_value`

```python
scalar_value(value: Any) -> Any
```

`None`, `bool`, `int`, `float` and `str` pass through. Anything else becomes `str(value)`.

### `find_par`, `find_sequence`

```python
find_par(owner: Any, name: str) -> Any       # Par or None
find_sequence(owner: Any, name: str) -> Any  # Sequence or None
```

Look up by `owner.par[name]` (or `owner.seq[name]`), then by attribute. `None` when absent.

### `is_op_reference`

```python
is_op_reference(par: Any) -> bool
```

Uses `par.isOP` when it is a `bool`. Otherwise checks the style against `OP_STYLES`.

### `reference_path`

```python
reference_path(target: Any, owner: Any) -> str
```

`target.path` relative to `owner.path`, so `owner.op(result)` finds the target. `"."` for the owner itself. Returns the absolute path only when `owner` has no path.

### `resolve_reference`

```python
resolve_reference(path: str, owner: Any) -> Any
```

`owner.op(path)`, or `None` when the path is empty, the owner has no `op`, or the lookup raises. Absolute paths are passed through (old records).

### `bind_root`

```python
bind_root(par: Any) -> Any
```

The parameter at the end of `par`'s bind chain: the first master not in bind mode. `None` when `par` is not in bind mode, its master is not a parameter, or the chain breaks, loops, or exceeds `MAX_BIND_HOPS` (16).

### `is_bound`

```python
is_bound(par: Any) -> bool
```

`True` when `par` is in bind mode and has a `bindMaster`.

### `parameter_record`

```python
parameter_record(par: Any, owner_name: str = ".", *, reference_owner: Any = None) -> Record
```

Build one record from a parameter.

- Constant and expression modes save the raw `par.val`, never an evaluated result.
- Bind mode saves the bound value (`par.eval()`), because the parameter's own `val` is stale. **Raises** `PresetError` when the bound value cannot be read.
- Operator references in constant or bind mode save a path relative to `reference_owner` (default `par.owner`). In expression mode the raw text is kept.
- `expression` and `bind` hold the parameter's expression and bind text.

### `sequence_record`

```python
sequence_record(sequence: Any, owner_name: str = ".") -> Record
```

One count record: `parameter=sequence.name`, `style="Sequence"`, `mode="CONSTANT"`, `constant=int(sequence.numBlocks)`.

### `table_rows`

```python
table_rows(dat: Any) -> list[list[str]]
```

Every cell of a Table DAT as a string, row by row.

<!-- offline-check -->
```python
from td_tools import td_mock, ParTemplate
from td_tools.presets.protocol import (owner_matches, relative_owner, mode_name, find_par,
                                       parameter_record, reference_path, resolve_reference,
                                       is_op_reference, bind_root, is_bound)

owner = td_mock.COMP("project1").create("baseCOMP", "steps")
mixer = owner.create("baseCOMP", "mixer")
ParTemplate("Rate", par_type="Float", default=1.0,
            help="Steps per beat.").createPar(owner.appendCustomPage("Steps"))
print(owner_matches("tables/pattern", "tables"))                     # True
print(relative_owner("child/kick/tables/x", "child/kick", "."))      # tables/x
print(mode_name(owner.par.Rate), find_par(owner, "Nope"))            # CONSTANT None
print(parameter_record(owner.par.Rate))
# {'owner': '.', 'parameter': 'Rate', 'style': 'Float', 'mode': 'CONSTANT',
#  'constant': 1.0, 'expression': '', 'bind': ''}
print(reference_path(mixer, owner), resolve_reference("mixer", owner) is mixer)   # mixer True
print(is_op_reference(owner.par.Rate), bind_root(owner.par.Rate), is_bound(owner.par.Rate))
# False None False
```

## Constants and re-exports

| Name | Value |
|---|---|
| `NATIVE_MODES` | `{name: ParMode member}` for every `ParMode` |
| `MODES` | re-exported from the library: `CONSTANT`, `EXPRESSION`, `BIND`, `EXPORT` |
| `NUMERIC_STYLES` | `Float, Int, XY, XYZ, XYZW, UV, UVW, RGB, RGBA` (clamp lifting applies) |
| `EXCLUDED_STYLES` | `Pulse, Momentary, Header, Sequence` (not captured by default) |
| `SEQUENCE_STYLE` | `"Sequence"` |
| `TABLE_STYLE` | `"Table"` |
| `TABLE_PARAMETER` | `"rows"` |
| `OP_STYLES` | `OP, COMP, CHOP, TOP, SOP, DAT, MAT, POP, OBJ, Object, PanelCOMP` |
| `MAX_BIND_HOPS` | `16` |
| `Par`, `ParMode` | TouchDesigner's `td.Par` and `tdutils.TDDefinitions.ParMode` when both import; otherwise the `td_mock` versions |

## TD/offline boundary

- Offline, the adapters run on `td_mock` operators. The examples above use the mock.
- In TouchDesigner, the behavior of binds, clamps, menus, operator references, sequence resizing and [Table DAT](https://docs.derivative.ca/Table_DAT) edits is TouchDesigner's own. The mock only approximates it.

## Related

- [API-PresetMixin](API-PresetMixin): hooks that use these adapters, recall phases, rollback limits.
- [API-PresetLibrary](API-PresetLibrary): records and storage.
