# API: BaseEXT

`BaseEXT` is the base class for td-tools TouchDesigner
[extensions](https://docs.derivative.ca/Extensions). It adds Python properties
for the owner [COMP](https://docs.derivative.ca/COMP_Class)'s
[custom parameters](https://docs.derivative.ca/Custom_Parameters). It routes
parameter changes to methods on your extension. It can also create the
[Parameter Execute DATs](https://docs.derivative.ca/Parameter_Execute_DAT) that
deliver those changes.

```python
from td_tools import BaseEXT
```

Source: [`src/td_tools/base.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/base.py)

Related pages: [API-Callbacks](API-Callbacks) (hook names and arities),
[API-Parameters](API-Parameters), [API-Sequences](API-Sequences),
[API-Clone-Guards](API-Clone-Guards), [Guide-Extension-Lifecycle](Guide-Extension-Lifecycle).

## Contents

- [How to read the examples](#how-to-read-the-examples)
- [Constructor](#constructor)
- [Attributes and class constants](#attributes-and-class-constants)
- [Generated parameter properties](#generated-parameter-properties)
- [Filters](#filters)
- [Methods](#methods): [GetPage](#getpage), [SuspendCallbacks](#suspendcallbacks),
  [SetCallDebug](#setcalldebug), [EnableStubs / DisableStubs / UpdateStubs](#enablestubs--disablestubs--updatestubs),
  [IsCloneGuardBlocked](#iscloneguardblocked)
- [Dispatchers](#dispatchers)
- [TD bridge methods (Handle*)](#td-bridge-methods-handle)
- [HandleCustomParsChanged](#handlecustomparschanged)
- [Hooks you can define](#hooks-you-can-define)
- [Callback DAT topology](#callback-dat-topology)
- [Internal and maintainer helpers](#internal-and-maintainer-helpers)
- [Limitations](#limitations)

## How to read the examples

Each example has a runtime label.

- **Offline**: plain Python outside TouchDesigner. `td_tools` falls back to
  `td_tools.td_mock`. The mock models Python logic only, not TD behavior.
- **TD, extension**: code inside an extension class in an extension
  [Text DAT](https://docs.derivative.ca/Text_DAT) on the owner COMP.
  TouchDesigner passes the owner COMP as `ownerComp`.
- **TD, script**: a Text DAT in the owner's parent network, run with *Run Script*.
  `op('demo')` then resolves to the sibling COMP named `demo`.

TD examples need a running TouchDesigner project. The offline mock cannot run them.

## Constructor

```python
BaseEXT(
    myop,
    *,
    par_callback_on=False,
    expose_public=False,
    defer_ready=True,
    enable_properties=True,
    enable_parGroups=True,
    enable_seq=True,
    par_properties=None,
    par_callbacks=None,
    except_properties=None,
    except_sequences=None,
    except_callbacks=None,
    except_pages=None,
    general_callback_enable=True,
    direct_extension_callbacks=False,
    callback_dat_mode="sibling",
    enable_stubs=False,
)
```

Call it from your subclass's `__init__` with `super().__init__(ownerComp, ...)`.
All arguments after `myop` are keyword-only.

| Argument | Default | Effect |
|---|---|---|
| `myop` | required | The owner COMP. Stored as `self.Me` and `self.ownerComp`. |
| `par_callback_on` | `False` | `True` creates or reuses generated Parameter Execute DATs. `False` sets existing generated DATs to inactive. It never deletes them. See [Callback DAT topology](#callback-dat-topology). |
| `expose_public` | `False` | `True` capitalizes generated names: `Eval<Par>`, `Par<Par>`, `EvalGroup<G>`, `ParGroup<G>`, and hook names `OnPar<Par>`, `OnValueChange`, and so on. |
| `defer_ready` | `True` | If the class defines `OnExtensionsReady`, schedule `me.OnExtensionsReady()` one frame later with `run(..., delayFrames=1, fromOP=myop)`. `False` never calls it. |
| `enable_properties` | `True` | `False` creates no `eval`/`par` properties. |
| `enable_parGroups` | `True` | Group properties and the group DAT. `False` skips both. |
| `enable_seq` | `True` | Sequence properties, the sequence DAT and sequence dispatch. `False` skips them. |
| `par_properties` | `None` → `["*"]` | Name patterns that get properties. An empty list also means `["*"]`. |
| `par_callbacks` | `None` → `["*"]` | Name patterns that get callbacks. An empty list also means `["*"]`. |
| `except_properties` | `None` → `[]` | Name patterns that get no properties. |
| `except_sequences` | `None` → `[]` | Exact sequence names to skip for properties and callbacks. |
| `except_callbacks` | `None` → `[]` | Name patterns that get no callbacks. |
| `except_pages` | `None` → `[]` | Page-name patterns to skip. Always added to `["Version Ctrl", "About", "Info"]`. |
| `general_callback_enable` | `True` | `False` disables only the `onValueChange` and `onPulse` fallbacks. |
| `direct_extension_callbacks` | `False` | With `par_callback_on=True` in sibling mode, generate one DAT that calls a promoted method named after the parameter. See [Direct mode](#direct-mode). |
| `callback_dat_mode` | `"sibling"` | `"sibling"` or `"package"`. |
| `enable_stubs` | `False` | Write a typing stub during init. See [EnableStubs](#enablestubs--disablestubs--updatestubs). |

**Returns:** `None`.

**Raises:** `ValueError("callback_dat_mode must be one of ['package', 'sibling']")`
for another mode. The check runs after the armed-clone warning and before any
storage or DAT work. Problems with decorator declarations only warn. See
[API-Callbacks](API-Callbacks#declaration-rules).

**Side effects, in source order:**

1. Reports a script warning if the owner is an armed clone. See [API-Clone-Guards](API-Clone-Guards).
2. Harvests decorator declarations. Reports problems with `addScriptWarning`.
3. Removes legacy `extParPropDatExec` and `extParameter` DATs from an existing package.
4. Stores the instance: `ownerComp.store("td_tools_base_ext", self)` and
   `ownerComp.storeStartupValue("td_tools_base_ext", None)`.
5. Installs properties when `enable_properties` is true.
6. Enables or deactivates generated callback DATs.
7. If a `SuspendCallbacks()` block is open, keeps every generated DAT inactive.
8. Calls `UpdateStubs()` when `enable_stubs` is true.
9. Schedules `OnExtensionsReady` when `defer_ready` is true and the method exists.
10. Reports a script warning if armed clones reference this owner.

**Reinit:** You can call `BaseEXT.__init__(self, ownerComp, ...)` again, for
example from a deferred `postInit`. It reuses existing DATs, replaces stale
decorator aliases, and keeps an open suspension. See
[Guide-Extension-Lifecycle](Guide-Extension-Lifecycle#reinitialization).

**Runtime boundary:** Offline and TD. Generated DATs and `run` only do real work in TD.

**Example (TD, extension):**

```python
from td_tools import BaseEXT, ParTemplate


class DemoExt(BaseEXT):
    def __init__(self, ownerComp):
        page = next((p for p in ownerComp.customPages if p.name == 'Settings'), None) \
            or ownerComp.appendCustomPage('Settings')
        ParTemplate('Speed', par_type='Float', label='Speed', default=1.0,
                    help='Playback speed multiplier. 1.0 is normal speed.').createPar(page)
        super().__init__(ownerComp, par_callback_on=True)

    def onParSpeed(self, val):
        debug('Speed is now', val)
```

Create parameters before `super().__init__()` so their properties exist. If you
create them later, call [`HandleCustomParsChanged()`](#handlecustomparschanged).

## Attributes and class constants

| Name | Value | Notes |
|---|---|---|
| `Me`, `ownerComp` | the owner COMP | Instance attributes. Both point to `myop`. |
| `STORAGE_KEY` | `"td_tools_base_ext"` | Owner storage key. Generated DATs fetch the instance with it. |
| `EXCEPT_PAGES_STATIC` | `["Version Ctrl", "About", "Info"]` | Pages always excluded. |
| `sequence_pattern` | `re.compile(r"(\w+?)(\d+)(.+)")` | Splits `Band1gain` into `Band`, `1`, `gain`. |
| `PAR_EXEC_SUFFIX`, `PAR_GROUP_EXEC_SUFFIX`, `SEQ_EXEC_SUFFIX` | `"extParExec"`, `"extParGroupExec"`, `"extSeqParExec"` | Generated DAT names. |
| `CALLBACK_HELPER_SUFFIX` | `"tdtools_callbacks"` | Sibling helper is `<owner>_tdtools_callbacks`. |
| `CALLBACK_MODULE_NAME` | `"tdtools_BaseEXT"` | Sibling module DAT. |
| `PACKAGE_NAME`, `PACKAGE_SUFFIX` | `"tdtools_callbacks"` | Package COMP inside the owner. |
| `PACKAGE_MODULE_NAME` | `"BaseEXTCallbacks"` | Package module DAT. |
| `CALLBACK_EXCLUDE_TAG` | `"tdxn_exclude"` | Added to generated helper and package COMPs. |
| `CALLBACK_DAT_CONTENT_EXCLUDE_TAG` | `"tdxn_exclude:dat_content"` | Added to every generated script DAT. |
| `CALLBACK_TOX_TAG`, `LEGACY_PACKAGE_EXCLUDE_TAG` | `"tox"`, `"tdn_exclude"` | Removed from generated COMPs on init. |
| `CALLBACK_DAT_MODES` | `{"sibling", "package"}` | Valid `callback_dat_mode` values. |
| `CALLBACK_DAT_OFFSETS` | `extParExec (0, -200)`, `extParGroupExec (200, -200)`, `extSeqParExec (400, -200)` | Sibling helper layout. |

Treat these constants as read-only. Generated DAT code and expressions depend
on them. Changing them in a subclass is not tested.

## Generated parameter properties

For each custom parameter that passes the [property filters](#filters):

| Property | Get | Set |
|---|---|---|
| `eval<Name>` | `owner.par.<Name>.eval()` | Assigns `.val`. This switches the parameter to CONSTANT mode and removes an expression. |
| `par<Name>` | the [`Par`](https://docs.derivative.ca/Par_Class) object | Assigns `.val` only when the mode is CONSTANT or BIND. In any other mode, the write is ignored silently. |
| `evalGroup<G>` | `owner.parGroup.<G>.eval()` (a list) | Assigns `.val` to each member, paired with the values in order. |
| `parGroup<G>` | the [`ParGroup`](https://docs.derivative.ca/ParGroup_Class) | Same as `evalGroup<G>`, but skips members that are not in CONSTANT or BIND mode. |

Group properties exist only for groups with more than one member and only when
`enable_parGroups` is true. With `expose_public=True`, the prefixes are `Eval`,
`Par`, `EvalGroup` and `ParGroup`.

**Important:** properties are set on the **class**, not the instance. Two owners
that use the same class share one property set. A getter always reads the
owner of the instance it runs on. Properties are never removed when a parameter
is deleted. Do not use a property after its parameter is gone.

**Example (Offline):**

```python
from td_tools import BaseEXT, ParTemplate
from td_tools.td_mock import COMP, ParMode

owner = COMP('demo')
page = owner.appendCustomPage('Settings')
ParTemplate('Speed', default=1.0, help='Speed multiplier.').createPar(page)
ParTemplate('Pos', par_type='XYZ', default=0.0, help='Position.').createPar(page)

class DemoExt(BaseEXT):
    pass

ext = DemoExt(owner, defer_ready=False)
print(ext.evalSpeed, ext.parSpeed.name, ext.evalGroupPos)
owner.par.Speed.mode = ParMode.EXPRESSION
ext.parSpeed = 9.0          # ignored: not CONSTANT or BIND
print(owner.par.Speed.val)
ext.evalSpeed = 3.0         # writes and switches to CONSTANT
print(owner.par.Speed.val, owner.par.Speed.mode)
```

Expected output:

```text
1.0 Speed [0.0, 0.0, 0.0]
1.0
3.0 ParMode.CONSTANT
```

## Filters

- `par_properties`, `par_callbacks`, `except_properties`, `except_callbacks` and
  `except_pages` use `fnmatch.fnmatch`. It is case-sensitive on macOS and Linux
  and case-insensitive on Windows.
- `except_sequences` uses exact names.
- Property filter order: must match `par_properties`; must not match
  `except_pages`; must not match `except_properties`. Any name that matches
  `sequence_pattern` is then skipped when `enable_seq` is false or its first
  group is in `except_sequences`. This name check does not look at
  `par.sequence`, so a plain parameter named `Out1level` is skipped when
  `enable_seq=False`.
- Callback filter order: must match `par_callbacks`; must not match
  `except_pages`; must not match `except_callbacks`.
- Dispatch reads the filters each time. Generated DAT selectors read them when
  the `pars` expression evaluates. After you edit a filter list, call
  [`HandleCustomParsChanged()`](#handlecustomparschanged).

## Methods

### GetPage

```python
GetPage(name: str) -> Page
```

Returns the owner's custom page named `name`. If it does not exist, it calls
`self.Me.appendCustomPage(name)` and returns the new page.

- **Raises:** whatever `appendCustomPage` raises.
- **Side effects:** may create a page.
- **Runtime:** Offline and TD.

```python
# Offline, continuing the properties example above
print(ext.GetPage('Settings').name, ext.GetPage('Extra').name)
# Settings Extra
```

### SuspendCallbacks

```python
SuspendCallbacks() -> ContextManager[None]
```

Use it as `with self.SuspendCallbacks():`. It turns off this extension's
generated callback DATs during structural parameter changes.

On the outermost entry it:

1. Records a snapshot of custom parameter names, styles, pages, callback filter
   results and groups.
2. For each generated watcher DAT, saves the `active` parameter's mode, value,
   expression and bind expression.
3. Sets `active` to CONSTANT mode and `False`. The mode change comes first so a
   bound `active` does not write to its bind master.

Watcher DATs are the generated `extParExec`, `extParGroupExec` and
`extSeqParExec` for the current mode, plus NoNodeMixin exec DATs found in the
sibling helper.

Nested blocks only change a depth counter. On the outermost exit, even after an
exception, it:

1. Calls `HandleCustomParsChanged()`. Selectors refresh only if the snapshot changed.
2. Restores each saved `active` state, for DATs that are still valid.

- **Returns:** a context manager that yields `None`.
- **Raises:** exceptions from the block propagate after restore.
- **Limits:** it does not stop direct Python calls to dispatch methods. It does
  not affect Parameter Execute DATs that td-tools did not generate. It does not
  protect against TouchDesigner renderer problems caused by other structural
  changes. `HandleCustomParsChanged()` does nothing while suspended.
- **Runtime:** Offline and TD.

**Example (Offline):**

```python
from td_tools import BaseEXT, ParTemplate
from td_tools.td_mock import COMP

net = COMP('net')
owner = COMP('demo')
owner._parent = net               # mock-only wiring of the parent
net.children['demo'] = owner
ParTemplate('Speed', default=1.0, help='Speed.').createPar(owner.appendCustomPage('Settings'))

class DemoExt(BaseEXT):
    pass

ext = DemoExt(owner, par_callback_on=True, defer_ready=False)
watcher = net.op('demo_tdtools_callbacks').op('extParExec')
with ext.SuspendCallbacks():
    with ext.SuspendCallbacks():
        print('inside', watcher.par.active.val)
print('after', watcher.par.active.val)
```

Expected output:

```text
inside False
after True
```

### SetCallDebug

```python
SetCallDebug(enabled: bool | None) -> None
```

Sets this instance's call-trace override. `True` traces calls on this
instance. `False` silences them even when global tracing is on. `None` clears
the override. It calls `set_call_debug(enabled, target=self)`. The method itself
is not traced. See [API-Call-Tracing](API-Call-Tracing).

- **Runtime:** Offline and TD. Offline output goes to `print`; in TD it goes to `debug`.

```python
# TD, extension
self.SetCallDebug(True)
try:
    self.HandleCustomParsChanged()   # prints a [td_tools.call] line
finally:
    self.SetCallDebug(None)
```

### EnableStubs / DisableStubs / UpdateStubs

```python
EnableStubs() -> None
DisableStubs() -> None
UpdateStubs() -> None
```

- `EnableStubs()` turns stub generation on and calls `UpdateStubs()`.
- `DisableStubs()` turns it off. It does not delete existing stub files.
- `UpdateStubs()` writes `typings/custom_typings/td_tools/<ClassName>.pyi` in the
  project folder and registers it in `typings/__builtins__.pyi`. The stub
  contains the stubified extension source plus the generated property names.

`UpdateStubs()` does nothing when stubs are disabled, when there is no project
folder (always the case offline), when the extension source cannot be found, or
when the source has a `SyntaxError`. It can raise file-system errors from
writing. Files are only rewritten when their content changes.

- **Runtime:** TD only for real output. See [API-Typing-Stubs](API-Typing-Stubs).

```python
# TD, extension
super().__init__(ownerComp, enable_stubs=True)
# later, after adding parameters:
self.HandleCustomParsChanged()
self.UpdateStubs()
```

### IsCloneGuardBlocked

```python
IsCloneGuardBlocked -> bool   # read-only property
```

Always `False`. It remains for compatibility. Clone relationships no longer
block initialization. Not in the trace registry.

## Dispatchers

The dispatchers decide which hook to call. The generated DATs reach them
through the [bridge methods](#td-bridge-methods-handle). You can also call them
directly, for example in tests. Hook names and accepted signatures are on
[API-Callbacks](API-Callbacks).

Every dispatcher first skips a retired parameter (`par.valid` is false) and a
parameter that fails the [callback filter](#filters).

### dispatch_par_value_change

```python
dispatch_par_value_change(par, prev=None) -> None
```

1. If `par.sequence` is set and the name matches `sequence_pattern`: skip when
   `enable_seq` is false or the sequence is excluded. Otherwise call the matching
   `onSeq<S>N<Member>` hook, if any, and stop. Sequence members never fall back
   to `onValueChange`.
2. Else call `onPar<Name>` if it exists, and stop.
3. Else call `onValueChange` if it exists and `general_callback_enable` is true.

The value passed is `par.eval()` at dispatch time.

### dispatch_par_pulse

```python
dispatch_par_pulse(par) -> None
```

Same order as the value dispatcher: `onSeq<S>N<Member>`, then `onPar<Name>`,
then `onPulse`.

### dispatch_par_values_changed

```python
dispatch_par_values_changed(changes: list[tuple[Par, Any]]) -> None
```

Copies `changes` once. Calls `dispatch_par_value_change(par, prev)` for each
entry, then `dispatch_par_group_values_changed(changes)`. Entries retired by an
earlier handler are skipped.

### dispatch_par_group_values_changed

```python
dispatch_par_group_values_changed(changes: list[tuple[Par, Any]]) -> None
```

Calls `onParGroup<G>` once per group that has more than one member. It does
not check `enable_parGroups`.

### dispatch_seq_values_changed

```python
dispatch_seq_values_changed(changes: list[tuple[Par, Any]]) -> None
```

Calls `onSeq<S>N(idx)` once per changed block, in first-seen order. Skips
entries without `par.sequence` and excluded sequences.

**All dispatchers:**

- **Returns:** `None`.
- **Raises:** `TypeError` when a hook signature matches no payload. Exceptions
  from hooks propagate. A hook's own `TypeError` is not retried.
- **Runtime:** Offline and TD.

**Example (Offline):**

```python
from td_tools import BaseEXT, ParTemplate, SeqTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Settings')
ParTemplate('Speed', default=1.0, help='Speed.').createPar(page)
ParTemplate('Other', default=0.0, help='Other value.').createPar(page)
ParTemplate('Pos', par_type='XYZ', default=0.0, help='Position.').createPar(page)
ParTemplate('Reset', par_type='Pulse', help='Reset state.').createPar(page)
SeqTemplate('Band', help='One block per band.', blocks=[ParTemplate('Gain', default=1.0, help='Band gain.')],
            numBlocks=2).createPar(page)

class DemoExt(BaseEXT):
    def onParSpeed(self, par, val, prev): print('onParSpeed', val, prev)
    def onParReset(self): print('onParReset')
    def onParGroupPos(self, vals): print('onParGroupPos', vals)
    def onSeqBandNgain(self, idx, val): print('onSeqBandNgain', idx, val)
    def onSeqBandN(self, idx): print('onSeqBandN', idx)
    def onValueChange(self, par): print('onValueChange', par.name)

ext = DemoExt(owner, defer_ready=False)
owner.par.Speed.val = 2.0
ext.dispatch_par_value_change(owner.par.Speed, prev=1.0)
ext.dispatch_par_value_change(owner.par.Other)
ext.dispatch_par_pulse(owner.par.Reset)
ext.dispatch_par_group_values_changed([(owner.par.Posx, 1.0), (owner.par.Posy, 1.0)])
ext.dispatch_par_value_change(owner.par.Band1gain)
ext.dispatch_seq_values_changed([(owner.par.Band1gain, 1.0), (owner.par.Band1gain, 0.5)])
```

Expected output:

```text
onParSpeed 2.0 1.0
onValueChange Other
onParReset
onParGroupPos [0.0, 0.0, 0.0]
onSeqBandNgain 1 1.0
onSeqBandN 1
```

## TD bridge methods (Handle*)

Generated callback DATs call these methods. Each forwards to one dispatcher.
Override one to add behavior, and call the `BaseEXT` version to keep dispatch.

| Method | Signature | Forwards to |
|---|---|---|
| `HandleParValueChange` | `(par, prev=None) -> None` | `dispatch_par_value_change` |
| `HandleParValuesChanged` | `(changes) -> None` | `dispatch_par_values_changed` |
| `HandleParGroupValuesChanged` | `(changes) -> None` | `dispatch_par_group_values_changed` |
| `HandleSeqValuesChanged` | `(changes) -> None` | `dispatch_seq_values_changed` |
| `HandleParPulse` | `(par) -> None` | `dispatch_par_pulse` |

Errors, side effects and runtime are the same as the target dispatcher.

```python
# TD, extension
def HandleParPulse(self, par):
    debug('pulse', par.name)
    super().HandleParPulse(par)
```

## HandleCustomParsChanged

```python
HandleCustomParsChanged() -> None
```

Refreshes BaseEXT after you add, remove or rename custom parameters, or after
you edit a filter list. Nothing watches the schema for you. Call it yourself,
reinitialize, or let the outer exit of `SuspendCallbacks()` call it.

It does nothing while a `SuspendCallbacks()` block is open. Otherwise it:

1. Clears the callback signature cache.
2. Harvests decorator declarations again and removes stale aliases.
3. Installs properties for new parameters, when properties are enabled.
4. Resets each generated DAT's `pars` expression (CONSTANT, then EXPRESSION) and
   forces one cook so the DAT receives pulses.

- **Returns:** `None`.
- **Raises:** errors from writing DAT parameters.
- **Runtime:** Offline and TD.

```python
# TD, extension
def AddGain(self):
    with self.SuspendCallbacks():
        ParTemplate('Gain', default=1.0, help='Output gain.').createPar(self.GetPage('Settings'))
    # SuspendCallbacks exit already called HandleCustomParsChanged().
    debug(self.evalGain)
```

## Hooks you can define

| Hook | Called for | Details |
|---|---|---|
| `onPar<Name>` | value change or pulse of one parameter | [API-Callbacks](API-Callbacks#scalar-and-pulse-hooks) |
| `onValueChange`, `onPulse` | fallback for parameters without `onPar<Name>` | [API-Callbacks](API-Callbacks#general-fallbacks) |
| `onParGroup<G>` | a multi-member group changed | [API-Callbacks](API-Callbacks#group-hooks) |
| `onSeq<S>N<Member>` | one member in any block of sequence `S` | [API-Callbacks](API-Callbacks#sequence-hooks) |
| `onSeq<S>N` | a block of sequence `S` changed | [API-Callbacks](API-Callbacks#sequence-hooks) |
| `OnExtensionsReady()` | once per init, one frame later | [API-Callbacks](API-Callbacks#onextensionsready) |

With `expose_public=True`, the first letter is `O` (`OnPar<Name>` and so on).
`OnExtensionsReady` is spelled the same in both cases.

## Callback DAT topology

Nothing is generated unless `par_callback_on=True`. Generated DATs find the
extension with `owner.fetch("td_tools_base_ext", search=False)`. Each owner
therefore routes to its own instance, including clones.

Every generated COMP gets the `tdxn_exclude` tag and loses `tox` and
`tdn_exclude`. Every generated script DAT gets `tdxn_exclude:dat_content`, so
Embody does not save its text. BaseEXT writes the text again on each init. If
you rebuild the owner from a `.tdxn` file, reinitialize the extension so the
DATs get their code back.

Each Parameter Execute DAT watches the owner (`op` and `ops`), with *Custom* on
and *Built-in* off. Its `pars` parameter is an expression built on
[`tdu.tryExcept(...)`](https://docs.derivative.ca/TDU_Class) that lists the
selected parameter names. After setup, BaseEXT forces one cook, because a new
DAT drops pulses before its first cook.

### Sibling mode (default)

`par_callback_on=True`, `callback_dat_mode="sibling"`.

- A [Base COMP](https://docs.derivative.ca/Base_COMP) named `<owner>_tdtools_callbacks` in the owner's parent network.
  It is docked to the owner, hidden (`showDocked = False`), and placed 200 units
  below the owner.
- Inside it:
  - `tdtools_BaseEXT`: Text DAT module with `HandleParValueChange`,
    `HandleParValuesChanged`, `HandleSeqValuesChanged` and `HandleParPulse` functions.
  - `extParExec` at (0, -200): value change and pulse. Selects parameters that
    pass the callback filter.
  - `extParGroupExec` at (200, -200), if `enable_parGroups`: values changed.
    Selects members of multi-member groups. Routes to `HandleParValuesChanged`.
  - `extSeqParExec` at (400, -200), if `enable_seq`: values changed. Selects
    names that match `sequence_pattern`. Routes to `HandleSeqValuesChanged`.
- The exec DATs dock to the module DAT.

**Group members may dispatch twice in sibling mode.** The group DAT routes to
`HandleParValuesChanged`, which also runs value dispatch for each member. Those
members are also selected by `extParExec`. Package mode does not do it.

### Direct mode

`par_callback_on=True`, `direct_extension_callbacks=True`, sibling mode.

- The same helper COMP, with only `extParExec`, not docked, and no module DAT.
- Existing group and sequence DATs are set inactive.
- On value change or pulse, the DAT calls `getattr(comp, par.name)()` when the
  owner COMP has an attribute with the parameter's exact name. For a parameter
  `Connect`, define a promoted method `Connect(self)`.
- On expression or export change, it calls the same method with `(par, val, prev)`.
- BaseEXT hooks such as `onParConnect` are not called in this mode.

Value-change delivery in direct mode is not tested. The generated
`onValueChange` takes `(par, val, prev)`, while the other generated DATs use
`(par, prev)`.

### Package mode

`par_callback_on=True`, `callback_dat_mode="package"`.

- A Base COMP named `tdtools_callbacks` **inside** the owner at (0, -200), not docked.
- Inside it:
  - `BaseEXTCallbacks`: Text DAT module with a `BaseEXTCallbacks` class.
  - `extParExec`, `extParGroupExec` (if `enable_parGroups`) and `extSeqParExec`
    (if `enable_seq`), docked to the module.
- The group DAT routes to `HandleParGroupValuesChanged` only.

### Turning callbacks off

`par_callback_on=False` sets `active` to `False` on generated DATs that exist.
In sibling mode it also handles older `<owner>_extParExec`-style DATs in the
parent. It never deletes anything. To remove a sibling helper, delete
`<owner>_tdtools_callbacks` yourself.

## Internal and maintainer helpers

These names exist in `base.py` but are not supported API. Do not call or
override them.

| Name | Why it is internal |
|---|---|
| `_call_by_arity` | Signature resolution and cache. Behavior is documented on [API-Callbacks](API-Callbacks#how-arity-is-chosen). |
| `_refresh_callback_declarations` | Decorator harvesting. Runs from init and `HandleCustomParsChanged`. |
| `_should_include_property`, `_should_include_callback` | Filter checks. Generated `pars` expressions call `_should_include_callback` by name, so do not rename or override it. |
| `_install_custom_par_properties`, `_create_*_property` | Property installation. |
| `_enable_*`, `_disable_*`, `_ensure_*`, `_configure_parameter_execute`, `_position_*`, `_dock_*`, `_prime_exec_dat`, `_set_par_expr`, `_add_tag`, `_remove_tag` | Generated DAT management. |
| `_*_code`, `_*_pars_expr` | Text of generated DATs and selector expressions. The generated `BaseEXTCallbacks` class and `tdtools_BaseEXT` module are runtime output, not importable API. |
| `_selector_state`, `_active_state`, `_restore_active` | `SuspendCallbacks` state. |
| `_store_instance_on_owner`, `_remove_legacy_schema_observers` | Storage and migration. |
| module `_is_retired_par`, `_can_set_par_value`, `_matches_any` | Small private checks. |

## Limitations

- Properties live on the class. See [Generated parameter properties](#generated-parameter-properties).
- `BaseEXT` defines no `onInitTD` or `onDestroyTD`. It does not delete generated DATs.
- Sibling mode can deliver group-member values twice. See [Sibling mode](#sibling-mode-default).
- Direct-mode value changes are not tested.
