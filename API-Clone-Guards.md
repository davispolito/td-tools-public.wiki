# API: Clone Guards

Helpers that detect **armed clones** before structural parameter work.

An armed clone is a [COMP](https://docs.derivative.ca/COMP_Class) whose
`par.clone` resolves to another COMP (its master) and whose `par.enablecloning`
is on. See [Clone](https://docs.derivative.ca/Clone). TouchDesigner copies every
structural [custom-parameter](https://docs.derivative.ca/Custom_Parameters)
change on the master into its armed clones in the same frame. That includes
sequence block insert, destroy and move, `numBlocks` writes, parameter creation
and metadata writes. This can crash TouchDesigner. These helpers let code check
first.

```python
from td_tools import CloneGuardError, clone_guard_reason, find_clones, is_armed_clone_of
from td_tools.clone_guard import report_clone_guard_error   # not exported from td_tools
```

Source: [`src/td_tools/clone_guard.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/clone_guard.py)

Runtime labels (**Offline**, **TD, extension**) mean the same as on
[API-BaseEXT](API-BaseEXT#how-to-read-the-examples). Offline examples use
`td_tools.td_mock`.

## Contents

- [Where td-tools uses the guards](#where-td-tools-uses-the-guards)
- [find_clones](#find_clones)
- [is_armed_clone_of](#is_armed_clone_of)
- [clone_guard_reason](#clone_guard_reason)
- [CloneGuardError](#cloneguarderror)
- [report_clone_guard_error](#report_clone_guard_error)
- [Offline example](#offline-example)
- [Limitations](#limitations)

## Where td-tools uses the guards

| Caller | Behavior |
|---|---|
| [`BaseEXT.__init__`](API-BaseEXT#constructor) | Warns only. If the owner is an armed clone, or armed clones reference it, it reports a script warning and still initializes fully. |
| [`SyncSequenceFromNames`](API-Sequences#syncsequencefromnames) | With `clone_guard=True` (default), reports a script error and raises `CloneGuardError`. Nothing is changed. |
| [`SeqTemplate.createPar`](API-Parameters#seqtemplatecreatepar), [`ParTemplate`](API-Parameters#partemplate) methods | No guard. Check yourself with `clone_guard_reason`. |

A warning does not make structural writes safe. The extension author decides
whether to do them.

## find_clones

```python
find_clones(master, *, armed_only=True) -> list
```

Returns the clones of `master`, using TouchDesigner's `COMP.clones` list.

- `armed_only=True` keeps only entries for which `is_armed_clone_of(clone)` is
  not `None`.
- `armed_only=False` returns `master.clones` as a list.
- Returns `[]` when `master` has no `clones` attribute or it is empty.
- **Raises:** nothing of its own.
- **Runtime:** Offline and TD.

On TD 2025.33070, `COMP.clones` lists only armed clones.
A clone disappears from it when you turn off `enablecloning`. So in live TD,
`armed_only` makes no difference, and this function cannot find disarmed clones.

## is_armed_clone_of

```python
is_armed_clone_of(op, master=None) -> COMP | None
```

Returns the resolved master when `op` is an armed clone, else `None`.

- Reads `op.par.clone.eval()`. Returns `None` when there is no `clone`
  parameter, it evaluates to `None` or `""`, or evaluation raises
  `AttributeError`, `TypeError` or `ValueError`.
- With `master` given, returns `None` unless the resolved master **is** that object.
- Reads `op.par.enablecloning.eval()`. Returns `None` when it is off or fails to
  evaluate. When there is no `enablecloning` parameter, the clone counts as armed.
- It follows one level only. It does not walk clone chains.
- **Raises:** nothing of its own. **Runtime:** Offline and TD.

```python
# TD, extension
master = is_armed_clone_of(self.ownerComp)
if master is not None:
    debug('this COMP is an armed clone of', master.path)
```

## clone_guard_reason

```python
clone_guard_reason(owner) -> str | None
```

Returns why structural parameter work on `owner` should be refused, or `None`
when no armed clone is involved.

| Situation | Returned text |
|---|---|
| `owner` is an armed clone | `"<owner path> is an armed clone of <master path>"` |
| Armed clones reference `owner` | `"armed clone(s) reference this master: <path>, <path>"` |
| Neither | `None` |

Paths come from `.path`, then `.name`, then `repr()`.

- **Raises:** nothing of its own. **Runtime:** Offline and TD.

```python
# TD, extension
from td_tools import CloneGuardError, ParTemplate, clone_guard_reason

def AddGain(self):
    reason = clone_guard_reason(self.ownerComp)
    if reason is not None:
        raise CloneGuardError(reason)
    with self.SuspendCallbacks():
        ParTemplate('Gain', default=1.0, help='Output gain.').createPar(self.GetPage('Settings'))
```

## CloneGuardError

```python
class CloneGuardError(RuntimeError)
```

Raised when structural parameter work is refused because of an armed clone.
`SyncSequenceFromNames` raises it. You can raise it from your own guards.
Because it is a `RuntimeError`, `except RuntimeError` also catches it.

## report_clone_guard_error

```python
report_clone_guard_error(owner, message, *, warning=False) -> None
```

**Advanced.** Not exported from `td_tools` and not traced. BaseEXT and
`SyncSequenceFromNames` use it. It is a plain function you can import from
`td_tools.clone_guard`, but its output format may change.

- Calls `debug("[td_tools.clone_guard] <message>")`.
- Then calls `owner.addScriptWarning(message)` when `warning=True`, or
  `owner.addScriptError(message)` otherwise.
- If the method is missing, nothing else happens. It does not fall back from
  warning to error.
- It swallows every exception from `debug` and from the report call.
- **Returns:** `None`. **Runtime:** Offline and TD. Offline, `debug` prints.

In TD 2025.33230, `scriptErrors()` returns these script
warnings with a `Warning:` prefix. `warnings()` does not include them.

## Offline example

```python
from td_tools import clone_guard_reason, find_clones, is_armed_clone_of
from td_tools.td_mock import COMP, Par

def make_clone(name, master, armed):
    clone = COMP(name)
    clone.par.add('clone', Par('clone', master, owner=clone))
    clone.par.add('enablecloning', Par('enablecloning', armed, owner=clone))
    return clone

master = COMP('master')
armed = make_clone('armed', master, True)
frozen = make_clone('frozen', master, False)
master.clones = [armed, frozen]      # the mock does not fill this in by itself

print([c.name for c in find_clones(master)])
print([c.name for c in find_clones(master, armed_only=False)])
print(is_armed_clone_of(armed) is master, is_armed_clone_of(frozen))
print(clone_guard_reason(master))
print(clone_guard_reason(armed))
print(clone_guard_reason(COMP('free')))
```

Expected output:

```text
['armed']
['armed', 'frozen']
True None
armed clone(s) reference this master: /armed
/armed is an armed clone of /master
None
```

The `/armed` paths come from the mock. In live TD, `master.clones` would not
contain the disarmed clone at all.

## Limitations

- Disarmed clones cannot be found. See [find_clones](#find_clones).
- `is_armed_clone_of` follows one hop. A clone of a clone is checked against its
  direct master only.
- Renaming a COMP to the name of a
  deleted master can re-arm a dangling clone and crash TD. These helpers do not
  detect a dangling clone whose reference does not resolve.
- `_describe` is an internal helper that formats paths for messages.
