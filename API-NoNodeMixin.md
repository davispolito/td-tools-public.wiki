# API: NoNodeMixin

`NoNodeMixin` lets an extension react to CHOP, DAT, parameter and keyboard
events without hand-built Execute DATs. You register a Python callback. td-tools
creates and configures the Execute DATs for you ([CHOP Execute DAT](https://docs.derivative.ca/CHOP_Execute_DAT),
[DAT Execute DAT](https://docs.derivative.ca/DAT_Execute_DAT),
[Parameter Execute DAT](https://docs.derivative.ca/Parameter_Execute_DAT) and
[Keyboard In DAT](https://docs.derivative.ca/Keyboard_In_DAT)), and routes each
event back to your extension instance.

Source: [`src/td_tools/nonode.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/nonode.py)

```python
from td_tools import NoNodeMixin
```

On this page:

- [When to use it](#when-to-use-it)
- [Constructor](#constructor)
- [Event types](#event-types)
- [CHOP events](#chop-events)
- [DAT events](#dat-events)
- [Parameter events](#parameter-events)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Handle methods (called by generated DATs)](#handle-methods-called-by-generated-dats)
- [Callback arguments](#callback-arguments)
- [Generated network](#generated-network)
- [Class constants](#class-constants)
- [Lifecycle and cleanup](#lifecycle-and-cleanup)
- [Using it with BaseEXT](#using-it-with-baseext)
- [Limits](#limits)

## When to use it

| Need | Use |
|---|---|
| Custom parameters on the extension's own COMP | `BaseEXT(par_callback_on=True)`. See [API-BaseEXT](API-BaseEXT). |
| Channels of a CHOP inside or near the extension | `RegisterChopExec` |
| Changes to a DAT table | `RegisterDatExec` |
| A parameter on some other operator | `RegisterParExec` |
| A keyboard shortcut | `RegisterKeyboardShortcut` |

`NoNodeMixin` adapts the NoNode idea and event names from
[FunctionStore tools](https://github.com/function-store/FunctionStore_tools).
It keeps state per extension instance instead of on the class. It does not use
FunctionStore's docked package, `Init(...)` switches, or `SetMarkColor`.

## Constructor

```python
NoNodeMixin.__init__(self, ownerComp: COMP) -> None
```

| Argument | Meaning |
|---|---|
| `ownerComp` | The [COMP](https://docs.derivative.ca/COMP_Class) that owns the extension. Usually the `ownerComp` TD passes to your extension's `__init__`. |

What it does:

1. Sets `self.ownerComp = ownerComp`. Sets `self.Me = ownerComp` only if `Me`
   is not already set (for example by `BaseEXT`).
2. Creates empty, per-instance callback registries.
3. If a callback helper COMP from an earlier init already exists, it turns off
   every generated Execute DAT and clears what they watch. Old registrations
   do not survive a reinit. Register again after each init.
4. Stores the instance on the owner: `ownerComp.store("td_tools_nonode_ext", self)`
   and `ownerComp.storeStartupValue("td_tools_nonode_ext", None)`. The startup
   value stops TD from losing the owner's whole storage on reload (see
   [API-Offline-Mock](API-Offline-Mock#saved_storage)).

It creates no operators by itself. Operators appear on the first `Register*`
call. Returns `None`. Raises nothing of its own.

Runtime: TD or the offline mock. Traced as `NoNodeMixin.__init__` (global
tracing only, see [API-Call-Tracing](API-Call-Tracing)).

## Event types

The enums are nested in the class. Use them as `NoNodeMixin.ChopExecType.ValueChange`
or `self.ChopExecType.ValueChange`.

| Enum | Members | TD callback used |
|---|---|---|
| `ChopExecType` | `OffToOn`, `WhileOn`, `OnToOff`, `WhileOff`, `ValueChange` | CHOP Execute `onOffToOn`, `whileOn`, `onOnToOff`, `whileOff`, `onValueChange` |
| `DatExecType` | `TableChange`, `RowChange`, `ColChange`, `CellChange`, `SizeChange` | DAT Execute `onTableChange`, filtered by event type (see [DAT events](#dat-events)) |
| `ParExecType` | `ValueChange`, `OnPulse` | Parameter Execute `onValueChange`, `onPulse` |

## CHOP events

### RegisterChopExec

```python
RegisterChopExec(
    event_type: ChopExecType,
    chop: CHOP,
    channels: str | list[str],
    callback: Callable[..., Any],
) -> None
```

| Argument | Meaning |
|---|---|
| `event_type` | One `ChopExecType` member. |
| `chop` | The CHOP to watch. |
| `channels` | Channel names or patterns. A string is split on commas and whitespace: `"rms peak"`, `"rms,peak"`. A list is used as-is. `"*"` matches every channel. Patterns use `fnmatch` rules (`"chan*"`). |
| `callback` | Called on each matching event. See [Callback arguments](#callback-arguments). |

Side effects: creates or updates the helper COMP, the `tdtools_NoNode` module
DAT, and one CHOP Execute DAT named `nonodeChop<Event>Exec` (for example
`nonodeChopValueChangeExec`). The DAT is turned on. Its `chop` and `channel`
parameters list every CHOP and pattern registered for that event type.
Registering the same CHOP and pattern again replaces the callback.

Returns `None`. Raises only what TD raises while creating operators.

### DeregisterChopExec

```python
DeregisterChopExec(
    event_type: ChopExecType,
    chop: CHOP | None = None,
    channels: str | list[str] | None = None,
) -> None
```

| Call | Removes |
|---|---|
| `DeregisterChopExec(t)` | Every CHOP registration for event type `t`. |
| `DeregisterChopExec(t, chop)` | Every channel registration for that CHOP. |
| `DeregisterChopExec(t, chop, "rms")` | Registered patterns that match `"rms"` by `fnmatch`. `"*"` removes all of them. |

Unknown event types, CHOPs or channels are ignored. After removal the
Execute DAT's watch lists are rebuilt. When nothing is left for that event, the
DAT is turned off (`active = False`). The DAT is not deleted.

## DAT events

### RegisterDatExec

```python
RegisterDatExec(event_type: DatExecType, dat: DAT, callback: Callable[..., Any]) -> None
```

One callback per `(event_type, dat)`. A second registration replaces the first.

Side effects: creates or updates a DAT Execute DAT named `nonodeDat<Event>Exec`.
Only its **Table Change** toggle is on, for all five event types. The generated
`onTableChange(dat, prevDAT=None, info=None)` reads TD's `info` argument and
decides whether this event type applies:

| Event | Fires when | Change list built from `info` |
|---|---|---|
| `TableChange` | Every table change | none |
| `RowChange` | The change list is not empty | `rowsChanged`, `rowsAdded`, `rowsRemoved` |
| `ColChange` | The change list is not empty | `colsChanged`, `colsAdded`, `colsRemoved` |
| `CellChange` | The change list is not empty | `cellsChanged`; also passes `prevDAT` as `prev` |
| `SizeChange` | `info.sizeChanged` is true | none |

Duplicates are removed from the change list, order kept. This depends on the
`info` argument of TD's DAT Execute callback. Older TD builds that do not pass
`info` only produce `TableChange` events.

### DeregisterDatExec

```python
DeregisterDatExec(event_type: DatExecType, dat: DAT | None = None) -> None
```

With `dat=None`, removes every registration for the event type. Otherwise
removes that DAT only. Unknown values are ignored. When nothing is left, the
Execute DAT is turned off.

## Parameter events

### RegisterParExec

```python
RegisterParExec(
    event_type: ParExecType,
    owner: OP | None,
    parameter: Par | str,
    callback: Callable[..., Any],
) -> None
```

| Argument | Meaning |
|---|---|
| `event_type` | `ParExecType.ValueChange` or `ParExecType.OnPulse`. |
| `owner` | The operator that has the parameter. `None` means `self.ownerComp`. |
| `parameter` | A [`Par`](https://docs.derivative.ca/Par_Class), or a name looked up as `owner.par.<name>`. Built-in and custom parameters both work. |
| `callback` | See [Callback arguments](#callback-arguments). |

Raises `ValueError("NoNode parameter does not exist on the watched operator")`
when the name does not resolve.

Side effects: creates or updates a Parameter Execute DAT named
`nonodePar<Event>Exec`. It watches all registered owners, the union of all
registered parameter names, and both custom and built-in parameters. For
`ValueChange` the generated callback passes `par.eval()` as the value.

### DeregisterParExec

```python
DeregisterParExec(event_type: ParExecType, owner: OP | None, parameter: Par | str | None = None) -> None
```

`owner=None` means `self.ownerComp`. With `parameter=None`, removes all of that
owner's parameters for the event. A name that does not resolve is ignored.
When nothing is left, the Execute DAT is turned off.

## Keyboard shortcuts

### RegisterKeyboardShortcut

```python
RegisterKeyboardShortcut(shortcut: str, callback: Callable[..., Any]) -> None
```

`shortcut` uses TD's Keyboard In DAT shortcut syntax, for example `"ctrl.k"`.
The callback is called with **no arguments**.

Side effects: creates or updates `nonodeKeyboardIn` (Keyboard In DAT) and
`nonodeKeyboardIn_callbacks` (Text DAT). The Keyboard In DAT's `shortcuts`
parameter lists all registered shortcuts, separated by spaces.

### DeregisterKeyboardShortcut

```python
DeregisterKeyboardShortcut(shortcut: str) -> None
```

Removes the shortcut. Unknown names are ignored. When none are left, the
Keyboard In DAT is turned off.

## Handle methods (called by generated DATs)

These methods are public because the generated module calls them. You normally
do not call them yourself, except in offline tests.

| Method | Signature |
|---|---|
| `HandleChopExec` | `(event_type: ChopExecType, channel: Any, sampleIndex: int, val: Any, prev: Any) -> None` |
| `HandleDatExec` | `(event_type: DatExecType, dat: DAT, rows=None, cols=None, cells=None, prev=None) -> None` |
| `HandleParExec` | `(event_type: ParExecType, parameter: Par, value: Any = None, prev: Any = None) -> None` |
| `HandleKeyboardShortcut` | `(shortcut: str) -> None` |

Routing rules:

- `HandleChopExec` finds the CHOP from `channel.owner`. It calls every callback
  whose pattern matches `channel.name`. The same `(channel name, callback)`
  pair runs at most once per event, even if two patterns match.
- `HandleDatExec` calls the one callback registered for that DAT and event.
- `HandleParExec` finds the owner from `parameter.owner` and matches by
  `parameter.name`.
- Unregistered events do nothing. Exceptions raised by your callback are not
  caught.

The `rows` and `cols` arguments are annotated as `int`, but the generated DAT
passes the change **lists** described in [DAT events](#dat-events).

## Callback arguments

td-tools counts your callback's positional parameters and passes the matching
arguments. For bound methods, `self` is not counted.

| Event | 0 args | 1 arg | 2 args | 3 args | 4 args |
|---|---|---|---|---|---|
| CHOP (all types) | `()` | `(val)` | `(channel, val)` | `(channel, sampleIndex, val)` | `(channel, sampleIndex, val, prev)` |
| DAT `TableChange`, `SizeChange` | `()` | `(dat)` | | | |
| DAT `RowChange` | `()` | `(dat)` | `(dat, rows)` | | |
| DAT `ColChange` | `()` | `(dat)` | `(dat, cols)` | | |
| DAT `CellChange` | `()` | `(dat)` | `(dat, cells)` | `(dat, cells, prev)` | |
| Parameter `ValueChange` | `()` | `(value)` | `(par, value)` | `(par, value, prev)` | |
| Parameter `OnPulse` | `()` | `(par)` | | | |
| Keyboard | always `()` | | | | |

If your callback takes more arguments than the largest form, the largest form
is used and the call fails with `TypeError` for the missing ones. The count
comes from `callback.__code__.co_argcount`:

- Parameters with defaults are counted.
- `*args` and keyword-only parameters are not counted. `def cb(*args)` gets `()`.
- Objects without `__code__` (for example `functools.partial` objects or
  callable class instances) raise `AttributeError` when the event fires. Wrap
  them in a `def` or `lambda`.

This rule is simpler than BaseEXT's signature-aware dispatch. See
[API-Callbacks](API-Callbacks) for BaseEXT's rules.

## Generated network

Everything is created on demand, in the owner's **parent** network:

```text
<parent network>/
  <owner>                         your extension COMP (not modified)
  <owner>_tdtools_callbacks       baseCOMP, docked to <owner>, placed 200 units below it
    tdtools_NoNode                Text DAT: routing module, docked to the helper
    nonodeChop<Event>Exec         CHOP Execute DATs   (row y = -600)
    nonodeDat<Event>Exec          DAT Execute DATs    (row y = -800)
    nonodePar<Event>Exec          Parameter Execute DATs (row y = -1000)
    nonodeKeyboardIn_callbacks    Text DAT            (x = 400, y = -1000)
    nonodeKeyboardIn              Keyboard In DAT     (x = 600, y = -1000)
```

Within a row, each event type has its own 200-unit column, in enum order.

How routing works: a generated Execute DAT calls `mod(me.dock.name)`, which is
`tdtools_NoNode`. That module reads the owner from the helper's dock, then
`owner.fetch("td_tools_nonode_ext", search=False)`, then calls the matching
`Handle*` method. No class-level state is used, so clones and copies each route
to their own instance.

Externalization tags:

- The helper COMP gets `tdxn_exclude`. Older `tox` and `tdn_exclude` tags are
  removed from it.
- Each generated DAT with generated text gets `tdxn_exclude:dat_content`.

These tags are read by [Embody](https://github.com/dylanroscover/Embody).
td-tools does not read them.

## Class constants

| Constant | Value |
|---|---|
| `STORAGE_KEY` | `"td_tools_nonode_ext"` |
| `CALLBACK_HELPER_SUFFIX` | `"tdtools_callbacks"` |
| `CALLBACK_MODULE_NAME` | `"tdtools_NoNode"` |
| `CHOP_EXEC_PREFIX`, `DAT_EXEC_PREFIX`, `PAR_EXEC_PREFIX` | `"nonodeChop"`, `"nonodeDat"`, `"nonodePar"` |
| `KEYBOARD_IN_NAME`, `KEYBOARD_CALLBACKS_NAME` | `"nonodeKeyboardIn"`, `"nonodeKeyboardIn_callbacks"` |
| `CALLBACK_EXCLUDE_TAG` | `"tdxn_exclude"` |
| `CALLBACK_DAT_CONTENT_EXCLUDE_TAG` | `"tdxn_exclude:dat_content"` |
| `CALLBACK_TOX_TAG`, `LEGACY_EXCLUDE_TAG` | `"tox"`, `"tdn_exclude"` (removed from the helper) |

Treat these as read-only. Names that start with `_` are private.

## Lifecycle and cleanup

- **Reinit:** each `__init__` turns off and clears existing generated watchers
  before you register again. Register in `__init__` (or a method it calls) so a
  reinit rebuilds the same set.
- **No `onDestroyTD`:** the mixin does not delete the helper COMP. Deregister
  calls turn DATs off; they do not delete them. Delete
  `<owner>_tdtools_callbacks` yourself if you remove the extension for good.
- **Threading:** callbacks run on TD's main thread, during cook, from Execute
  DATs. Do not call `Register*` from a background thread.
- **TDN import:** if the owner sits inside a TDN-externalized COMP, its children
  can be rebuilt after `onInitTD`. Wait until the target children exist before
  registering callbacks. If the import replaces them, register against the
  rebuilt operators.

## Using it with BaseEXT

```python
from td_tools import BaseEXT, NoNodeMixin


class MeterEXT(BaseEXT, NoNodeMixin):
    def __init__(self, ownerComp):
        self.ownerComp = ownerComp
        BaseEXT.__init__(self, ownerComp, par_callback_on=True)
        NoNodeMixin.__init__(self, ownerComp)
        self._threshold = 0.5
        self.RegisterChopExec(
            NoNodeMixin.ChopExecType.ValueChange,
            ownerComp.op('audio_analyze'),
            'rms peak',
            self._onLevel,
        )
        self.RegisterKeyboardShortcut('ctrl.k', self._onReset)

    def onParThreshold(self, par, val, prev):   # BaseEXT owner parameter callback
        self._threshold = float(val)

    def _onLevel(self, channel, val):            # 2 args -> (channel, val)
        if float(val) >= self._threshold:
            debug(f'{channel.name} over threshold: {val}')

    def _onReset(self):                          # keyboard -> ()
        self._threshold = 0.5
```

- Call both `__init__` methods explicitly. `NoNodeMixin.__init__` does not call
  `super().__init__()`.
- In BaseEXT's default sibling mode, both share `<owner>_tdtools_callbacks` and
  keep separate modules (`tdtools_BaseEXT`, `tdtools_NoNode`) and storage keys.
- `BaseEXT.SuspendCallbacks()` also turns off NoNode's generated Execute DATs
  while the block runs.

## Offline example

Runs outside TD with the mock. Expected output is shown in comments.

```python
from td_tools import NoNodeMixin
from td_tools.td_mock import CHOP, COMP

network = COMP('network')
owner = network.create('baseCOMP', 'meter')
levels = CHOP('levels')
levels._parent = owner          # mock-only wiring; COMP.create() makes plain OPs for CHOP types
owner.children['levels'] = levels


class MeterEXT(NoNodeMixin):
    def __init__(self, ownerComp):
        NoNodeMixin.__init__(self, ownerComp)
        self.seen = []
        self.RegisterChopExec(NoNodeMixin.ChopExecType.ValueChange,
                              ownerComp.op('levels'), 'rms peak', self.onLevel)

    def onLevel(self, channel, val):
        self.seen.append((channel.name, val))


class Channel:                  # stands in for a TD Channel
    def __init__(self, owner, name):
        self.owner, self.name = owner, name


ext = MeterEXT(owner)
helper = network.op('meter_tdtools_callbacks')
print(sorted(helper.children))  # ['nonodeChopValueChangeExec', 'tdtools_NoNode']
ext.HandleChopExec(NoNodeMixin.ChopExecType.ValueChange, Channel(levels, 'rms'), 0, 0.5, 0.0)
ext.HandleChopExec(NoNodeMixin.ChopExecType.ValueChange, Channel(levels, 'other'), 0, 0.9, 0.0)
print(ext.seen)                 # [('rms', 0.5)]
ext.DeregisterChopExec(NoNodeMixin.ChopExecType.ValueChange)
print(helper.op('nonodeChopValueChangeExec').par.active.val)  # False
```

Cleanup: none needed; the mock network lives in memory.

## Limits

- Callback argument selection counts positional parameters only. See
  [Callback arguments](#callback-arguments).
- Generated DATs are turned off, never deleted, by deregistration.
- The `rows`/`cols` annotations on `HandleDatExec` do not match the lists the
  generated DAT passes.
- `SetMarkColor` and FunctionStore's operator color marking are not ported.
- Registries are plain dictionaries keyed by TD operators and in-memory only.
  They do not persist; register again on init.
