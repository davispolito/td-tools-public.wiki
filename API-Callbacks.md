# API: Callbacks

This page lists the methods [BaseEXT](API-BaseEXT) calls when
[custom parameters](https://docs.derivative.ca/Custom_Parameters) change, and the
decorators that declare them.

There are two ways to declare a handler:

1. **Naming convention.** Define a method with the expected name, such as `onParSpeed`.
2. **Decorators.** Mark any method with `@on_parameter('Speed')` and similar.
   BaseEXT adds an instance alias with the conventional name.

```python
from td_tools import (on_parameter, on_group, on_sequence_member,
                      on_sequence_block, on_value_change, on_pulse)
```

Sources: [`src/td_tools/callbacks.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/callbacks.py),
dispatch in [`src/td_tools/base.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/base.py#L409-L504),
arity in [`base.py` `_call_by_arity`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/base.py#L1171-L1205).

Runtime labels (**Offline**, **TD, extension**) mean the same as on
[API-BaseEXT](API-BaseEXT#how-to-read-the-examples).

## Contents

- [Dispatch order](#dispatch-order)
- [Scalar and pulse hooks](#scalar-and-pulse-hooks)
- [General fallbacks](#general-fallbacks)
- [Group hooks](#group-hooks)
- [Sequence hooks](#sequence-hooks)
- [OnExtensionsReady](#onextensionsready)
- [How arity is chosen](#how-arity-is-chosen)
- [Decorators](#decorators)
- [Declaration rules](#declaration-rules)
- [Internal helpers](#internal-helpers)

## Dispatch order

For one parameter change, BaseEXT calls at most one of these, in this order:

1. Sequence member parameter: `onSeq<S>N<Member>`. Nothing else, even if no
   member hook exists.
2. `onPar<Name>`.
3. `onValueChange` or `onPulse`, if `general_callback_enable` is true.

Group hooks and block hooks run from batch callbacks, separately from this order.

With `expose_public=True`, every hook name starts with `On` instead of `on`.

## Scalar and pulse hooks

`onPar<Name>`, where `<Name>` is the exact parameter name. One method handles
value changes and pulses for that parameter.

| Event | Payloads BaseEXT can pass |
|---|---|
| Value change | `(val)`, `(par, val)`, `(par, val, prev)` |
| Pulse | `()`, `(par)` |

`val` is [`par.eval()`](https://docs.derivative.ca/Par_Class) at dispatch time.
`prev` is the previous value from TD, or `None` when not given.

```python
# TD, extension
def onParSpeed(self, par, val, prev):
    debug(par.name, prev, '->', val)

def onParReset(self):
    self.evalSpeed = 1.0
```

## General fallbacks

Called for parameters that have no `onPar<Name>` hook and are not sequence members.

| Hook | Payloads |
|---|---|
| `onValueChange` | `(par)`, `(par, val)`, `(par, val, prev)` |
| `onPulse` | `()`, `(par)` |

Note: a one-argument `onValueChange` receives the **Par**, not the value. This
differs from `onPar<Name>`.

## Group hooks

`onParGroup<G>`, where `<G>` is the group name, for groups with more than one
member (for example an XYZ or RGB parameter). TouchDesigner calls such a set a
[`ParGroup`](https://docs.derivative.ca/ParGroup_Class).

| Payloads |
|---|
| `(vals)`, `(group, vals)` |

`vals` is `group.eval()`, a list. The hook runs once per group per batch, even
when several members changed.

## Sequence hooks

BaseEXT reads sequence parameter names with `sequence_pattern`
(`(\w+?)(\d+)(.+)`): `Band1gain` gives sequence `Band`, block `1`, member `gain`.
The parameter must also have `par.sequence` set. See
[Sequence](https://docs.derivative.ca/Sequence_Class) and
[SequenceBlock](https://docs.derivative.ca/SequenceBlock_Class).

### Member hook: `onSeq<S>N<Member>`

BaseEXT looks for these names, in order, and uses the first one found:

1. `onSeq<S>N<member>` with the member exactly as in the parameter name (`onSeqBandNgain`).
2. The same with the member capitalized (`onSeqBandNGain`).
3. If the member starts with the sequence name (`Band0bandgain`), the same two
   forms with that prefix removed.

| Event | Payloads |
|---|---|
| Value change | `(idx)`, `(idx, val)`, `(par, idx, val)`, `(par, idx, val, prev)` |
| Pulse | `(idx)`, `(idx, par)` |

Note the order: pulse passes `(idx, par)`, value passes `(par, idx, ...)`.

### Block hook: `onSeq<S>N`

| Payloads |
|---|
| `(idx)` |

Runs once per changed block, from the sequence batch DAT.

**Example (Offline):**

```python
from td_tools import BaseEXT, ParTemplate, SeqTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Bands')
SeqTemplate('Band', help='One block per band.', blocks=[ParTemplate('Gain', default=1.0, help='Band gain.')],
            numBlocks=2).createPar(page)

class DemoExt(BaseEXT):
    def onSeqBandNGain(self, par, idx, val, prev):
        print('gain', idx, val, prev)
    def onSeqBandN(self, idx):
        print('block', idx)

ext = DemoExt(owner, defer_ready=False)
owner.par.Band1gain.val = 0.5
ext.HandleParValueChange(owner.par.Band1gain, 1.0)
ext.HandleSeqValuesChanged([(owner.par.Band1gain, 1.0), (owner.par.Band0gain, 1.0)])
```

Expected output:

```text
gain 1 0.5 1.0
block 1
block 0
```

## OnExtensionsReady

```python
def OnExtensionsReady(self) -> None
```

If your class defines it and `defer_ready=True` (the default), each
`BaseEXT.__init__` call schedules
[`run("me.OnExtensionsReady()", delayFrames=1, fromOP=ownerComp)`](https://docs.derivative.ca/Td_Module).
`me` is the owner COMP, so the method must be reachable from the COMP. That means
the extension must be promoted. The name is the same with or without `expose_public`.

- It runs again after every reinit.
- With `defer_ready=False`, BaseEXT never calls it.
- Offline, `run` does nothing, so it never runs.

```python
# TD, extension. Requires a promoted extension.
def OnExtensionsReady(self):
    debug('ready', self.evalSpeed)
```

## How arity is chosen

Each hook family has a fixed set of payloads (the tables above). BaseEXT picks
the **largest** payload that `inspect.signature(method).bind(...)` accepts.

- Only the **count** of positional parameters matters, not their names.
  `def onParSpeed(self, val, par=None)` accepts two arguments, so it receives
  `(par, val)`: `val` gets the Par.
- `*args` receives the largest payload.
- Defaults, `functools.wraps` wrappers, callable objects and positional-only
  parameters work.
- A required keyword-only parameter, or no matching count, raises
  `TypeError("Unsupported callback signature ...")`.
- If your hook raises `TypeError`, BaseEXT does not retry it with another payload.
- Results are cached per function and receiver, up to 512 entries.
  `HandleCustomParsChanged()` and reinit clear the cache.

```python
# Offline
from td_tools import BaseEXT, ParTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
ParTemplate('Speed', default=1.0, help='Speed.').createPar(owner.appendCustomPage('S'))

class BadExt(BaseEXT):
    def onParSpeed(self, a, b, c, d):
        pass

try:
    BadExt(owner, defer_ready=False).HandleParValueChange(owner.par.Speed)
except TypeError as exc:
    print(exc)
```

Expected output:

```text
Unsupported callback signature BadExt.onParSpeed(a, b, c, d); available positional payload lengths: (1, 2, 3)
```

## Decorators

Decorators add a marker to the function and return the **same** function. The
name and signature do not change. BaseEXT reads the markers when it initializes
and when `HandleCustomParsChanged()` runs. It then sets an alias with the
conventional name on the **instance**.

Every decorator raises `TypeError('Callback declarations require a callable')`
when applied to something that is not callable. Each decorator call is traced
when call tracing is on. Runtime: Offline and TD.

### on_parameter

```python
on_parameter(name: str) -> Callable[[F], F]
```

Declares the scalar value or pulse handler for the parameter `name`. Alias:
`onPar<name>`. Target check: `name` is a custom parameter of the owner.

### on_group

```python
on_group(name: str) -> Callable[[F], F]
```

Declares the handler for the multi-member group `name`. Alias:
`onParGroup<name>`. Target check: the group exists and has more than one member.

### on_sequence_member

```python
on_sequence_member(sequence: str, member: str) -> Callable[[F], F]
```

Declares the handler for one member in every block of `sequence`. Alias:
`onSeq<sequence>N<member in lower case>`. Target check: some sequence parameter
matches that sequence and member, ignoring member case.

### on_sequence_block

```python
on_sequence_block(sequence: str) -> Callable[[F], F]
```

Declares the block handler for `sequence`. Alias: `onSeq<sequence>N`. Target
check: a custom parameter belongs to a sequence with that name.

### on_value_change

```python
on_value_change(func: F) -> F
```

Bare decorator, no parentheses. Declares the general value fallback. Alias:
`onValueChange`. No target check.

### on_pulse

```python
on_pulse(func: F) -> F
```

Bare decorator, no parentheses. Declares the general pulse fallback. Alias:
`onPulse`. No target check.

**Example (Offline):**

```python
from td_tools import (BaseEXT, ParTemplate, SeqTemplate, on_parameter, on_group,
                      on_sequence_member, on_sequence_block, on_value_change, on_pulse)
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Settings')
ParTemplate('Speed', default=1.0, help='Speed.').createPar(page)
ParTemplate('Other', default=0.0, help='Other value.').createPar(page)
ParTemplate('Pos', par_type='XYZ', default=0.0, help='Position.').createPar(page)
ParTemplate('Reset', par_type='Pulse', help='Reset state.').createPar(page)
SeqTemplate('Band', help='One block per band.',
            blocks=[ParTemplate('Gain', default=1.0, help='Band gain.')]).createPar(page)

class DemoExt(BaseEXT):
    @on_parameter('Speed')
    def speed_changed(self, val): print('speed_changed', val)
    @on_group('Pos')
    def pos_changed(self, group, vals): print('pos_changed', group.name, vals)
    @on_sequence_member('Band', 'Gain')
    def band_gain(self, idx, val): print('band_gain', idx, val)
    @on_sequence_block('Band')
    def band_block(self, idx): print('band_block', idx)
    @on_value_change
    def any_value(self, par): print('any_value', par.name)
    @on_pulse
    def any_pulse(self): print('any_pulse')

ext = DemoExt(owner, defer_ready=False)
ext.HandleParValueChange(owner.par.Speed)
ext.HandleParValueChange(owner.par.Other)
ext.HandleParPulse(owner.par.Reset)
ext.HandleParGroupValuesChanged([(owner.par.Posx, 0.0)])
ext.HandleParValueChange(owner.par.Band0gain)
ext.HandleSeqValuesChanged([(owner.par.Band0gain, 1.0)])
print(sorted(name for name in vars(ext) if name.startswith('on')))
```

Expected output:

```text
speed_changed 1.0
any_value Other
any_pulse
pos_changed Pos [0.0, 0.0, 0.0]
band_gain 0 1.0
band_block 0
['onParGroupPos', 'onParSpeed', 'onPulse', 'onSeqBandN', 'onSeqBandNgain', 'onValueChange']
```

## Declaration rules

- **Timing.** Declarations are checked against the owner's parameters at init
  and at each `HandleCustomParsChanged()`. Create the parameters first, or call
  `HandleCustomParsChanged()` after creating them.
- **Missing target.** No alias is set. BaseEXT reports
  `Missing callback target '<target>' for <method>` with `ownerComp.addScriptWarning`.
- **Duplicates.** Two declarations for the same alias set no alias. Warning:
  `Duplicate callback declarations for <alias>`.
- **Conventional method wins.** If the class already has a method with the alias
  name, the declaration is ignored. Warning:
  `Callback collision for <alias>; conventional method wins`. For sequence members,
  the exact and capitalized conventional spellings both count.
- **Overrides.** A subclass method that overrides a decorated method without
  the decorator has no declaration.
- **Stale aliases.** Refresh removes aliases whose target is gone, but keeps a
  method you assigned yourself.
- **Instances.** Aliases live on each instance. Two instances do not share them.
- Static and class methods can be decorated.

```python
# Offline: a missing target warns and sets no alias
from td_tools import BaseEXT, on_parameter
from td_tools.td_mock import COMP

class DemoExt(BaseEXT):
    @on_parameter('Missing')
    def missing(self, val):
        pass

ext = DemoExt(COMP('demo'), defer_ready=False)
print(hasattr(ext, 'onParMissing'))
# False
```

## Internal helpers

| Name | Why it is internal |
|---|---|
| `callbacks._marker(kind, target)` | Builds the decorators. The marker format is private. |
| `callbacks._MARKERS` | Attribute name `'_td_tools_callback_declarations'` that stores markers on a function. |
| `callbacks.F` | `TypeVar` used in signatures. |
| `BaseEXT._callback_declaration_issues` | Tuple of the warning messages from the last harvest. Tests read it; it is not supported API. |
