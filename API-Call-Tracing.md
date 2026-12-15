# API: Call Tracing

Call tracing prints one line each time a supported td-tools public call starts.
Use it to see which td-tools route ran while you debug a change. It is off by
default. Lines go to TouchDesigner's
[`debug()`](https://docs.derivative.ca/Td_Module), which prints to the
[Textport](https://docs.derivative.ca/Textport).

Source: [`src/td_tools/call_debug.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/call_debug.py)

```python
from td_tools import set_call_debug, is_call_debug_enabled
```

On this page:

- [set_call_debug](#set_call_debug)
- [is_call_debug_enabled](#is_call_debug_enabled)
- [BaseEXT.SetCallDebug](#baseextsetcalldebug)
- [Which calls are traced](#which-calls-are-traced)
- [How the on/off state is chosen](#how-the-onoff-state-is-chosen)
- [Output format](#output-format)
- [Examples](#examples)
- [Maintainer API (not for application code)](#maintainer-api-not-for-application-code)
- [Limits](#limits)

## set_call_debug

```python
set_call_debug(enabled: bool | None, *, target: object | None = None) -> None
```

| Call | Effect |
|---|---|
| `set_call_debug(True)` / `set_call_debug(False)` | Turns global tracing on or off. |
| `set_call_debug(True, target=obj)` | Forces tracing on for calls on `obj`, even when global is off. |
| `set_call_debug(False, target=obj)` | Forces tracing off for calls on `obj`, even when global is on. |
| `set_call_debug(None, target=obj)` | Removes the override. `obj` follows the global state again. |

Raises `TypeError`:

- global state that is not a `bool` (including `None`);
- a target state that is not `bool` or `None`;
- a target that cannot hold Python attributes (the override is stored as the
  attribute `_td_tools_call_debug_override` on the target).

Side effects: changes module state or sets/deletes one attribute on `target`.
Global state resets to off whenever the `td_tools` package is imported or
reloaded.

Runtime: TD or offline. Not traced itself.

## is_call_debug_enabled

```python
is_call_debug_enabled(*, target: object | None = None) -> bool
```

Returns the effective state for `target`: its override if set, otherwise the
global state. With no `target`, it uses the target of the traced call that is
currently running (if any), otherwise the global state.

## BaseEXT.SetCallDebug

```python
BaseEXT.SetCallDebug(self, enabled: bool | None) -> None
```

Same as `set_call_debug(enabled, target=self)`. See [API-BaseEXT](API-BaseEXT).
Not traced itself.

## Which calls are traced

Only names in `td_tools.call_debug.SUPPORTED_PUBLIC_CALLS` are traced. The registry covers these calls.

| Group | Entries |
|---|---|
| `BaseEXT` | `__init__`, `GetPage`, `SuspendCallbacks`, `EnableStubs`, `DisableStubs`, `UpdateStubs`, five `dispatch_*` methods, six `Handle*` methods |
| `ConfigLoaderEXT` | `__init__`, `onInitTD`, `postInit`, `Reload`, `SetupVSCode`, `onParVscodesetup`, `onParVscoderefresh`, `CurrentMode`, `StatePath`, `GetOpState`, `SetOpState`, `GetProjectState`, `SetProjectState` |
| `NoNodeMixin` | `__init__`, four `Register*`, four `Deregister*`, four `Handle*` |
| Presets | `PresetMixin` (6), `PresetLibrary` (10), `ParameterAdapter` (5), `ParameterTransaction` (8), `TableAdapter` (4), `TableTransaction` (8) |
| Parameters | `ParTemplate` (5), `SeqTemplate` (2), `callbacks.*` decorators (6) |
| Repair | `params.inspect_broken_pars`, `params.clear_broken_pars`, `BrokenPar.__init__`, `ParIssue.__init__`, `ClearBrokenParsReport.__init__` |
| Sequences | `sequence.SyncSequenceFromNames`, `sequence.copy_par_metadata`, `MonitorSequence.__init__`, `MonitorSequence.update` |
| Clone guard | `clone_guard.find_clones`, `clone_guard.is_armed_clone_of`, `clone_guard.clone_guard_reason` |
| Config | 11 `config.*` functions |
| Editor | `devtools.td_python_executable`, `devtools.workspace_path`, `devtools.workspace_document`, `devtools.write_workspace`, `devtools.setup_vscode`, `devtools.main`, `stubs.ensure_typings`, `stubs.write_extension_stub`, `stubs.annotation_attributes`, `stubs.plan_class_annotations`, `stubs.annotate_class_source`, `stubs.stubify_source`, `stubs.inject_class_attributes`, `stubs.extension_source`, `stubs.project_folder`, `stubs.place_typing` |

Read the exact list in the source file. It is checked by an exact-inventory
test (`tests/test_call_debug.py`).

Not traced: property access, private helpers, `SetCallDebug`, the tracing
functions themselves, PresetMixin hooks, generated Execute DAT code, your own
callbacks, `td_mock`, the imported `ExtUtils` reference code,
`stubs.eval_type_for_style`, and `stubs.StubsTransformer`.

## How the on/off state is chosen

| Kind of call | Traced when |
|---|---|
| Constructor (`X.__init__`) | **Global** tracing is on. A target override cannot apply yet, because the instance does not exist. |
| Method on an instance | The instance's override, if set. Otherwise global. |
| Module function (`params.*`, `stubs.*`, `devtools.*`, ...) | The override of the traced call that is currently running, if any. Otherwise global. |

The "currently running" target is a `contextvars.ContextVar`. While a traced
method runs on `ext`, nested td-tools calls inherit `ext`'s override. Example:
`ext.UpdateStubs()` with `ext.SetCallDebug(True)` also traces the
`stubs.project_folder()` call it makes. The scope ends when the method returns,
so one instance's override does not leak to another.

## Output format

Each traced call writes one line through TD's `debug()` (outside TD, the
mock's `debug()`, which is `print`):

```text
[td_tools.call] BaseEXT.dispatch_par_value_change(par=Par('Threshold'), prev=0.5)
```

- `self` and `cls` are left out. Only arguments you actually passed are shown.
- `None`, `bool`, `int`, `float`: `repr`.
- `str`: `repr`, cut to 96 characters.
- `bytes`: `<bytes len=N>`. Mappings, lists, tuples, sets: `<type len=N>`.
- Objects with a string `name` (TD operators, parameters): `Type('name')`.
- Other callables: `<callable qualname>`. Anything else: `repr`, cut to 96
  characters, or `<Type repr unavailable>`.
- An argument whose name contains `password`, `passwd`, `secret`, `token`,
  `api_key`/`api-key`/`apikey`, or `credential` is shown as `<redacted>`.
- A `par` argument whose `valid` is `False` is shown as `<retired Par>`.
- The whole argument list is cut to 480 characters.
- Return values are not logged.

Failure rules: if formatting fails, the line ends with
`(<arguments unavailable>)`. If `debug()` itself fails, the error is ignored.
Exceptions from the traced call pass through unchanged. Wrapped functions keep
their signatures (`functools.wraps`).

## Examples

### Trace one extension instance (TD)

```python
class ExampleEXT(BaseEXT):
    def onParDebugcalls(self, par, val, prev):   # a Toggle on the owner
        self.SetCallDebug(bool(val) or None)      # off -> clear the override
```

### Trace a module call, then turn it off (TD or offline)

```python
import td_tools

td_tools.set_call_debug(True)
try:
    td_tools.stubify_source('x = 1')
finally:
    td_tools.set_call_debug(False)
# Textport: [td_tools.call] stubs.stubify_source(source='x = 1')
```

### Trace one instance, then clear the override (offline)

```python
import td_tools
from td_tools import BaseEXT
from td_tools.td_mock import COMP

ext = BaseEXT(COMP('demo'), defer_ready=False)
ext.SetCallDebug(True)
try:
    ext.GetPage('Controls')       # [td_tools.call] BaseEXT.GetPage(name='Controls')
finally:
    ext.SetCallDebug(None)
print(td_tools.is_call_debug_enabled(target=ext))  # False
```

Cleanup rule: always turn global tracing off or clear the target override in
`finally`. Do not save a `.toe` or commit a project with tracing on.

## Maintainer API (not for application code)

These names are public in Python but are for td-tools maintainers and its
tests. They can change without notice.

| Name | Signature | Purpose |
|---|---|---|
| `trace_public_call` | `(name: str, *, target_resolver=None, constructor: bool = False) -> Callable[[F], F]` | Decorator. Registers `name` and wraps one function. |
| `trace_public_class` | `(cls=None, *, class_target_attr: str \| None = None, exclude: set[str] \| None = None)` | Class decorator. Wraps `__init__` and public functions, classmethods and staticmethods defined directly on the class. |
| `registered_public_calls` | `() -> tuple[str, ...]` | Sorted names that are actually wrapped. Used by the inventory test. |
| `SUPPORTED_PUBLIC_CALLS` | `tuple[str, ...]` | The intended inventory. Must equal the wrapped set. |
| `_set_debug_sink(sink)` | private | Replaces `debug()` with a callable taking one string. Used by tests and replay scripts to collect lines. Reset by `_reset_call_debug_on_package_load()`. |

Rule for contributors: every new or renamed supported public callable must be
wrapped, added to `SUPPORTED_PUBLIC_CALLS`, and kept green in the
exact-inventory test in `tests/test_call_debug.py`.

## Limits

- Tracing shows that a public route started. It does not prove the call did
  the right work. Keep normal assertions and checks in your project.
- Only call entry is logged. There is no exit line, timing, or return value.
- There are no levels, filters, or log files. This is not a logger.
- Global state is per Python process and resets on package reload.
