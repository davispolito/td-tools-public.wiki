# API: Offline Mock (`td_tools.td_mock`)

`td_tools.td_mock` is a small stand-in for parts of TouchDesigner's
[Python API](https://docs.derivative.ca/Python). It lets td-tools import and run
its unit tests in plain Python, without TD. It is **not** a TouchDesigner
emulator. It covers what td-tools and its
tests need, and models a few TD behaviors that were measured live.

Source: [`src/td_tools/td_mock.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/td_mock.py)

```python
from td_tools.td_mock import COMP, Par, ParMode, saved_storage
```

Status: test support. It is not exported from `td_tools`, not traced, and can
change when td-tools tests need it to. Pin a td-tools version if your own
tests depend on it.

On this page:

- [How td-tools uses the mock](#how-td-tools-uses-the-mock)
- [What the mock does not do](#what-the-mock-does-not-do)
- [ParMode and tdError](#parmode-and-tderror)
- [Par](#par)
- [ParGroup](#pargroup)
- [Page](#page)
- [Sequence and SequenceBlock](#sequence-and-sequenceblock)
- [PageCollection](#pagecollection)
- [OP](#op)
- [COMP](#comp)
- [DAT, Cell, CHOP, TOP](#dat-cell-chop-top)
- [Module globals and functions](#module-globals-and-functions)
- [saved_storage](#saved_storage)
- [Constants](#constants)
- [Example](#example)

## How td-tools uses the mock

td-tools modules import TD names like this:

```python
try:
    from td import COMP, Par  # inside TouchDesigner
except (ImportError, ModuleNotFoundError):
    from .td_mock import COMP, Par  # plain Python
```

So outside TD, td-tools classes and functions see mock types. Inside TD they
see the real ones. Importing `td_tools` never requires TD.

## What the mock does not do

- No cooking, no frame loop. `run()` does nothing, so delayed calls (such as
  BaseEXT's deferred `OnExtensionsReady`) never run. Use `defer_ready=False`
  in tests.
- No expression evaluation. `Par.eval()` returns the stored value in every
  mode, except bind (reads the master) and OP references (resolves the path).
- No real operator types. `COMP.create()` picks a class by matching the type
  name (see [COMP](#comp)). A CHOP type name gives a plain `OP`, not `CHOP`.
- No callbacks fire. Execute DATs are just objects with parameters. Tests call
  `Handle*` methods or `exec` the generated text themselves.
- `fetch()` ignores `search` and never looks at parents.
- `parent()` (the module function) always returns the root.
- Setting `par.clone` does not update `COMP.clones`. Tests set both by hand.
- `tdu` has only `match`. `ui`, `project` and `iop` are empty namespaces.

## ParMode and tdError

```python
class ParMode(Enum):
    CONSTANT = "CONSTANT"
    BIND = "BIND"
    EXPRESSION = "EXPRESSION"

class tdError(Exception): ...
```

`tdError` stands in for `td.tdError`. The mock raises it when you set
`clampMin` or `clampMax` on a built-in (non-custom) parameter.

## Par

A dataclass:

```python
Par(
    name: str, val: Any = None, label: str | None = None, default: Any = None,
    page: Page | None = None, owner: COMP | None = None, sequence: Any = None,
    mode: ParMode = ParMode.CONSTANT, expr: str = "", bindExpr: str = "",
    bindMaster: Any = None, startSection: bool = False, isMenu: bool = False,
    menuNames: list[str] = [], menuLabels: list[str] = [],
    min: float | None = None, max: float | None = None,
    normMin: float | None = None, normMax: float | None = None,
    clampMin: bool = False, clampMax: bool = False, help: str | None = None,
    readOnly: bool = False, style: str = "", isCustom: bool = False,
)
```

`label` defaults to `name`. `default` defaults to `val`. A `Par` built
directly is a built-in parameter (`isCustom=False`). Parameters created
through a `Page` are custom.

Modeled TD behavior when you assign `val`:

| Case | Result |
|---|---|
| Mode `BIND` with a `bindMaster` | The value is written to the master. The local value is unchanged. |
| Mode `EXPRESSION` | Mode switches to `CONSTANT`. `expr` text stays. |
| OP-reference style and the value is an `OP` | Stored as path text (`./child` for descendants, otherwise absolute). |
| `isMenu` is true | An `int` selects `menuNames[i]`; a name must be in `menuNames`. Anything else is silently ignored. |

Other members:

| Member | Meaning |
|---|---|
| `eval()` | Master's `eval()` in bind mode; resolved `OP` (or `None`) for OP-reference styles; otherwise `val`. |
| `parGroup` | Property. The `ParGroup` holding this parameter (created on demand). |
| `isOP` | Property. `True` when `style` is in `OP_REFERENCE_STYLES`. |

## ParGroup

```python
ParGroup(name: str, pars: Iterable[Par], *, label: str | None = None,
         page: Page | None = None, owner: COMP | None = None)
```

| Member | Meaning |
|---|---|
| `name`, `label`, `page`, `owner` | Attributes. |
| `val` | Property. List of member `val`s. Setting it assigns each member in order. |
| `eval()` | List of member `eval()` results. |
| `pars(pattern="*")` | Members whose names match the `fnmatch` pattern. |
| `iter`, `len`, `[i]` | Work like a list of `Par`. |

## Page

```python
Page(owner: COMP, name: str)
```

Created by `COMP.appendCustomPage(name)`. Attributes: `owner`, `name`,
`pars` (list).

Append methods (each takes `name` and optional `label`):

| Methods | Returns | Style set |
|---|---|---|
| `appendFloat`, `appendInt` (also take `size: int = 1`) | `Par` when size is 1, else `ParGroup` | `Float`, `Int` |
| `appendStr`, `appendMenu`, `appendStrMenu`, `appendToggle`, `appendPulse`, `appendFile`, `appendFolder` | `Par` | same as the name |
| `appendXY`, `appendXYZ`, `appendXYZW`, `appendUV`, `appendUVW`, `appendRGB`, `appendRGBA` | `ParGroup` | `XY`, `XYZ`, ... |
| `appendOP`, `appendCOMP`, `appendCHOP`, `appendTOP`, `appendSOP`, `appendDAT`, `appendMAT`, `appendPOP`, `appendPanelCOMP` | `Par` | same as the type |
| `appendOBJ` | `Par` | `Object` |
| `appendSequence(name, label=None)` | header `ParGroup` | `Sequence`; starts a sequence |

Differences from TD:

- `appendPar` is mock-specific:
  `appendPar(name, *, label=None, par=None, par_type=None, size=1) -> Par | ParGroup`.
  Group members get suffixes from `"xyzwuvrgba"` in order (`x, y, z` ...),
  not TD's per-style suffixes.
- Single-value append methods return a `Par`, not a one-item `ParGroup`.
- After `appendSequence`, later appends on the page become sequence members
  until `Sequence.blockSize` is set.

## Sequence and SequenceBlock

`Sequence` is created by `Page.appendSequence` and stored in `owner.seq`.

| Member | Meaning |
|---|---|
| `name`, `owner`, `page`, `sequencePar` | Attributes. |
| `blockSize` | Property. Number of member templates. Setting a smaller value drops members. Values below 0 or above the schema size raise `ValueError`. |
| `numBlocks` | Property. Setting it adds or removes blocks at the end. Below 1 raises `ValueError("Minimum size is 1 block")`. |
| `blocks` | Property. A copy of the block list. |
| `maxBlocks` | Attribute, default `None`. Not enforced. |
| `blockName` | Attribute, default `"Blockname"`. Member used by string lookup. |
| `insertBlock(block: int) -> SequenceBlock` | Inserts before index `block`. Index out of range raises `IndexError`. |
| `destroyBlock(block: int \| SequenceBlock) -> None` | Removes one block. Removing the last block raises `ValueError`. |
| `moveBlock(blockFrom, blockTo: int, num: int = 1) -> None` | Moves `num` blocks. |
| `seq[i]`, `seq["key"]` | Block by index, or by the value of its `blockName` member (`KeyError` if none). |
| `iter`, `len` | Over blocks. |

Parameter names follow `<Seq><index><member>`, for example `Layer0name`.
Members after the first block copy metadata and default value from block 0.

`SequenceBlock` attributes: `sequence`, `index`, `par` and `parGroup`
(namespaces that accept both short member names and full names). Iterating a
block yields `ParGroup`s, like TD 2023.10000 and later.

## PageCollection

A `list` of `Page`. `[i]` indexes normally. `["Name"]` returns the page with
that name, or raises `KeyError`.

## OP

```python
OP(name: str = "op")
```

| Member | Meaning |
|---|---|
| `name`, `tags` (list), `children` (dict), `par` (namespace), `nodeX`, `nodeY`, `dock`, `showDocked`, `totalCooks` | Attributes. |
| `path` | Property. `/`-joined names from the root. |
| `parent(level=1)` | Ancestor, or `None`. |
| `op(name)` | Child by name, or relative (`a/b`, `./x`, `../x`) or absolute path from the top of this network. `None` if not found. |
| `relativePath(target)` | Path to `target` from this operator's parent. |
| `cook(force=False, recurse=False)` | Adds 1 to `totalCooks`. |
| `destroy()` | Removes the operator and its children from the mock network. |

To place an operator by hand, set `child._parent = parent` and
`parent.children[child.name] = child`. `COMP.create` does this for you.

## COMP

```python
COMP(name: str = "comp")   # class attribute family = "COMP"
```

Adds to `OP`:

| Member | Meaning |
|---|---|
| `par`, `parGroup`, `seq` | Namespaces of custom parameters, groups and sequences. |
| `pages`, `customPages` | `PageCollection`s. |
| `customPars`, `customParGroups` | Lists. |
| `currentPage` | Last page appended. |
| `storage`, `storage_startup` | Dicts behind `store` and `storeStartupValue`. |
| `clones` | Plain list. Fill it by hand. |
| `appendCustomPage(name) -> Page` | Adds a page. Does not check for duplicates. |
| `create(op_type, name) -> OP` | Creates a child. See below. |
| `pars(pattern="*") -> list[Par]` | Custom parameters only, filtered by `fnmatch`. |
| `store(key, value)`, `storeStartupValue(key, value)` | Write the dicts. |
| `fetch(key, default=None, search=True)` | Read `storage`. `search` is ignored. |
| `savedStorage()` | Mock only. Same as `saved_storage(self)`. |

`create` picks the class from the type's name (a class or a string), checked in
this order: contains `parameterexecute`, `parameterdat`, `chopexecute`,
`datexecute`, `keyboardin`, `text` → `DAT` with the parameters td-tools sets;
ends with `dat` → `DAT`; contains `comp` → `COMP`; anything else → `OP`.
The child's `type` attribute is set to a type string.

## DAT, Cell, CHOP, TOP

| Class | Contents |
|---|---|
| `DAT(name="dat")` | `text` (str), and a minimal table: `numRows`, `numCols`, `rows() -> list[list[Cell]]`, `clear()`, `appendRow(values) -> int`. Values are stored as strings. |
| `Cell(val: str)` | Dataclass. `str(cell)` returns `val`. |
| `CHOP`, `TOP` | `OP` with a `family` class attribute. No channels or pixels. |

## Module globals and functions

| Name | Meaning |
|---|---|
| `op(path) -> OP \| None` | Looks up from the mock root COMP. `"/"` or `""` returns the root. |
| `parent(level=1) -> COMP` | Always the root. |
| `me` | `None`. |
| `debug(*args, **kwargs)` | Calls `print`. |
| `run(*args, **kwargs)` | Does nothing; returns `None`. |
| `project`, `ui`, `iop` | Empty namespaces. Add values with `.add(name, value)` and remove with `.remove(name)`, for example `project.add("folder", path)`. |
| `tdu.match(patterns: str, values) -> bool` | True if any value matches any space-separated `fnmatch` pattern. |
| `TDF` | Empty object. |
| `TDStoreTools.DependDict` | A `dict` with `setItem`, `getRaw`, `getDependency`. |

## saved_storage

```python
saved_storage(owner: Any) -> dict[str, Any]
```

Returns the [storage](https://docs.derivative.ca/OP_Class) `owner` would have
after TD saves and reloads it. Mock only; not a TD API. It models behavior
measured on TD 2025.33230:

- Keys that have a startup value come back with that startup value. They are
  not part of the blob below.
- All other keys are pickled together as one blob. If any value cannot be
  pickled, or its class is project code (for example an extension instance
  whose class lives in a DAT), the whole blob is lost.
- "Project code" means any module that is not the standard library,
  `td_tools`, or installed in `site-packages`/`dist-packages`. In unit tests,
  your test module counts as project code.

This is why td-tools always pairs `store(key, extension)` with
`storeStartupValue(key, None)`. Do the same in your extensions.

## Constants

| Name | Value |
|---|---|
| `CUSTOM_ONLY_ATTRIBUTES` | `frozenset({"clampMin", "clampMax"})` |
| `OP_REFERENCE_STYLES` | `frozenset({"OP", "COMP", "CHOP", "TOP", "SOP", "DAT", "MAT", "POP", "Object", "PanelCOMP"})` (styles TD 2025.33230 reports) |

## Example

```python
from td_tools.td_mock import COMP, ParMode, saved_storage

owner = COMP('owner')
page = owner.appendCustomPage('Settings')
speed = page.appendFloat('Speed')
speed.val = 2.0
color = page.appendRGB('Color')
print([p.name for p in color])          # ['Colorx', 'Colory', 'Colorz']  (TD would use r, g, b)

speed.expr = 'absTime.seconds'
speed.mode = ParMode.EXPRESSION
speed.val = 3.0                          # writing val leaves expression mode
print(speed.mode, speed.expr)            # ParMode.CONSTANT absTime.seconds

class MyExt:                             # defined in this script = "project code"
    pass

safe = COMP('safe')
safe.store('ext', MyExt())
safe.storeStartupValue('ext', None)      # key leaves the blob
safe.store('count', 5)
print(saved_storage(safe))               # {'count': 5, 'ext': None}

unsafe = COMP('unsafe')
unsafe.store('ext', MyExt())             # no startup value
unsafe.store('count', 5)
print(saved_storage(unsafe))             # {}  (the whole blob is lost)
```

Cleanup: none; everything is in memory.
