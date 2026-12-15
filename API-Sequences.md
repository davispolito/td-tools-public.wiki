# API: Sequences

Helpers for TouchDesigner parameter [sequences](https://docs.derivative.ca/Sequence_Class)
(each repeated group is a [block](https://docs.derivative.ca/SequenceBlock_Class)):
watch a list of names, make a sequence match a list of names, and copy parameter
metadata.

```python
from td_tools import MonitorSequence, SyncSequenceFromNames, copy_par_metadata
from td_tools.sequence import ChangeReport   # type alias, not exported from td_tools
```

Source: [`src/td_tools/sequence.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/sequence.py)

To create a sequence, see [SeqTemplate](API-Parameters#seqtemplate). For safe
timing of structural changes, see
[Guide-Extension-Lifecycle](Guide-Extension-Lifecycle#structural-changes).

Runtime labels (**Offline**, **TD, extension**) mean the same as on
[API-BaseEXT](API-BaseEXT#how-to-read-the-examples). Offline examples use
`td_tools.td_mock`.

## Contents

- [MonitorSequence](#monitorsequence)
  - [MonitorSequence.update](#monitorsequenceupdate)
- [SyncSequenceFromNames](#syncsequencefromnames)
- [copy_par_metadata](#copy_par_metadata)
- [ChangeReport](#changereport)
- [Internal helpers](#internal-helpers)

## Guarding sequence changes during initialization

Set `network_generating = True` on a `BaseEXT` subclass that generates
operators from a sequence. Assign `self.ownerComp` before calling helpers.
Schedule structural work in a deferred `postInit`. See the
[lifecycle example](Guide-Extension-Lifecycle#the-deferred-postinit-pattern).

During that owner's constructor, `SeqTemplate.createPar` refuses to create
a new sequence and `SyncSequenceFromNames` refuses changes to block membership
or order. Both raise `td_tools.SequenceInitError` before changing the sequence
and try to report a script error on the owner. Checking an existing schema or
syncing an unchanged list remains possible. The independent clone guard still
applies, even for unchanged lists.

The check looks for an active Python `__init__` frame with a `self` bound to
the marked extension and the same owner. It cannot protect work before owner
assignment, direct TD writes, changes to another COMP or unmarked classes.
The marker defaults to false. It does not schedule work for you.

## MonitorSequence

```python
MonitorSequence(publish: Callable[[list[str], dict[str, Any]], None])
```

Watches a DAT of names and calls `publish` when the names change. It keeps only
a tuple of plain strings. It never keeps Par or sequence block objects.

- `publish(keys, change)` receives the new key list and a change dict.
- **Returns:** a monitor instance. Construction has no side effects.
- **Runtime:** Offline and TD. It does not wire DATs or schedule work. You call
  `update()` and decide when.

### MonitorSequence.update

```python
update(dat) -> None
```

Reads column 0 of every row of a [Table DAT](https://docs.derivative.ca/Table_DAT):
`dat[i, 0].val` for `i` in `range(dat.numRows)`.
The DAT has no header row. Every row is a key.

- If the keys equal the last published keys, it does nothing.
- Otherwise it calls `publish(keys, change)` and then saves the keys.
- If `publish` raises, the keys are **not** saved, and the next `update()`
  reports the same change again. The exception propagates.

The `change` dict:

| Key | Value |
|---|---|
| `baseline` | `True` on the first publish. |
| `previous` | Previous keys, `[]` on the baseline. |
| `current` | New keys. |
| `added` | New keys not in `previous`. Empty on the baseline. |
| `removed` | Keys in `previous` that are gone. |
| `moved` | `{"key", "from", "to"}` dicts for keys whose index changed. |

With duplicate keys, `from` uses the first index of the key.

**Example (Offline):**

```python
from types import SimpleNamespace
from td_tools import MonitorSequence

class NameDat:                      # stands in for a Table DAT
    def __init__(self, keys): self.keys = keys
    numRows = property(lambda self: len(self.keys))
    def __getitem__(self, cell): return SimpleNamespace(val=self.keys[cell[0]])

monitor = MonitorSequence(lambda keys, change: print(keys, change))
monitor.update(NameDat(['kick', 'snare']))
monitor.update(NameDat(['kick', 'snare']))          # no output: unchanged
monitor.update(NameDat(['snare', 'kick', 'hat']))
```

Expected output:

```text
['kick', 'snare'] {'baseline': True, 'previous': [], 'current': ['kick', 'snare'], 'added': [], 'removed': [], 'moved': []}
['snare', 'kick', 'hat'] {'baseline': False, 'previous': ['kick', 'snare'], 'current': ['snare', 'kick', 'hat'], 'added': ['hat'], 'removed': [], 'moved': [{'key': 'snare', 'from': 1, 'to': 0}, {'key': 'kick', 'from': 0, 'to': 1}]}
```

**Example (TD, extension).** A [DAT Execute DAT](https://docs.derivative.ca/DAT_Execute_DAT)
inside the owner calls `parent().NamesChanged(dat)` from its table-change
callback. This needs a promoted extension. The extension defers the structural
work to a later frame:

```python
from td import run  # type: ignore
from td_tools import BaseEXT, MonitorSequence, SyncSequenceFromNames


class ItemsExt(BaseEXT):
    def __init__(self, ownerComp):
        super().__init__(ownerComp, par_callback_on=True)
        self._monitor = MonitorSequence(self._namesPublished)

    def NamesChanged(self, dat):
        self._monitor.update(dat)

    def _namesPublished(self, keys, change):
        # Do not change sequence structure inside a callback frame.
        run('args[0].ApplyNames(args[1])', self, keys, delayFrames=1)

    def ApplyNames(self, keys):
        with self.SuspendCallbacks():
            SyncSequenceFromNames(self.ownerComp.seq.Item, keys)
```

## SyncSequenceFromNames

```python
SyncSequenceFromNames(
    seq,
    names,
    key_par="Name",
    *,
    pre_destroy=None,
    clone_guard=True,
) -> ChangeReport
```

Makes the blocks of `seq` match `names`, in order, with the fewest structural
operations. Each block is identified by the value of its key parameter.

| Argument | Meaning |
|---|---|
| `seq` | A TD `Sequence`, for example `ownerComp.seq.Item`. |
| `names` | Iterable of keys. Values are converted with `str()`. Duplicates are dropped; the first one wins. |
| `key_par` | Member that holds the key. It is found as `block.par.<key_par>`, then `block.par[key_par]`, then any block parameter whose name ends with `key_par` in lower case (`Item0name` for `Name`). |
| `pre_destroy` | Optional `pre_destroy(block, key)`. Called before each block is removed. Remove binds and references to that block here. |
| `clone_guard` | `True` refuses to run when `seq.owner` is an armed clone or has armed clones. |

**Steps:**

1. Clone guard (see below).
2. Remove blocks whose key is not wanted or is a duplicate, from the end. If
   every block would go, block 0 is kept as a spare and reused for the first new
   key. `pre_destroy` still runs for it.
3. For each wanted key in order: insert a block and write the key if it is
   missing, or move the existing block to its new index.
4. A move copies the block's member values first and writes them back after
   `moveBlock`, by member suffix.

An empty `names` keeps one block with an empty key. The function always leaves
at least one block.

**Returns:** a [`ChangeReport`](#changereport):
`{"added": [...], "removed": [...], "moved": [...], "unchanged": [...]}`. `moved`
lists kept keys whose index changed. A reused spare block's old key appears in
`removed`.

**Raises:**

- `CloneGuardError("structural sequence work refused: <reason>")` when the guard
  refuses. Before raising, it reports the message with `owner.addScriptError`
  and `debug`. Nothing is changed. See [API-Clone-Guards](API-Clone-Guards).
- `ValueError("Sequence block has no key parameter 'Name'")` when a block has no
  key parameter.
- Exceptions from `pre_destroy` and from TD sequence methods propagate. Blocks
  already changed stay changed.

**Side effects and cautions:**

- Calls `destroyBlock`, `insertBlock`, `moveBlock` and writes key values.
- A read-only key parameter is made writable only while the key is written,
  then restored.
- Restoring values after a move assigns `.val` where the value differs. In TD,
  assigning `.val` switches a parameter to CONSTANT mode. Members with
  expressions or binds in a moved block can lose them.
- It does **not** suspend callbacks. Wrap it in
  [`SuspendCallbacks()`](API-BaseEXT#suspendcallbacks), and do not call it
  from inside a parameter callback.

**Runtime:** Offline with the mock, and TD.

**Example (Offline):**

```python
from td_tools import ParTemplate, SeqTemplate, SyncSequenceFromNames
from td_tools.td_mock import COMP

owner = COMP('demo')
SeqTemplate('Item', help='One block per item.', blocks=[
    ParTemplate('Name', par_type='Str', default='', readOnly=True, help='Stable item key.'),
    ParTemplate('Gain', default=1.0, help='Item gain.'),
]).createPar(owner.appendCustomPage('Items'))
seq = owner.seq.Item

print(SyncSequenceFromNames(seq, ['kick', 'snare', 'hat']))
seq[2].par.Gain.val = 0.25
print(SyncSequenceFromNames(seq, ['hat', 'kick', 'tom'],
                            pre_destroy=lambda block, key: print('destroy', key)))
print([(b.par.Name.eval(), b.par.Gain.eval()) for b in seq])
```

Expected output:

```text
{'added': ['kick', 'snare', 'hat'], 'removed': [''], 'moved': [], 'unchanged': []}
destroy snare
{'added': ['tom'], 'removed': ['snare'], 'moved': ['hat', 'kick'], 'unchanged': []}
[('hat', 0.25), ('kick', 1.0), ('tom', 1.0)]
```

The first call reuses the initial blank block as the spare, so `''` is reported
as removed.

## copy_par_metadata

```python
copy_par_metadata(target, source, menus=False) -> list[str]
```

Copies metadata from the `source` Par to the `target` Par. It writes a field
only when the value differs.

- **Fields:** `label`, `help`, `default`, `min`, `max`, `normMin`, `normMax`,
  `clampMin`, `clampMax`. With `menus=True`, also `menuNames` and `menuLabels`.
- Fields missing on either object are skipped.
- It never copies the value, mode, expression or bind.
- **Returns:** names of the fields it wrote, in the order above. `[]` means no write.
- **Raises:** whatever the attribute write raises. TD rejects some metadata
  writes on built-in parameters, for example clamp flags.
- **Runtime:** Offline and TD.

**Example (Offline):**

```python
from td_tools import copy_par_metadata
from td_tools.td_mock import Par

source = Par('Src', label='Level', help='Output level.', default=0.5, min=0.0, max=1.0)
target = Par('Dst', label='Level', default=0.0)
print(copy_par_metadata(target, source))
print(copy_par_metadata(target, source))
```

Expected output:

```text
['help', 'default', 'min', 'max']
[]
```

## ChangeReport

```python
ChangeReport = dict[str, list[str]]
```

Type alias for the return value of `SyncSequenceFromNames`. Import it from
`td_tools.sequence`. It is not in `td_tools.__all__` and is not traced.

## Internal helpers

| Name | Why it is internal |
|---|---|
| `_insert_block` | Inserts a block. To append, it inserts before the last block and moves the new block to the end. |
| `_key_value`, `_find_key`, `_write_key` | Key reads and writes, including the read-only toggle. |
| `_block_par`, `_iter_block_pars`, `_suffix` | Find block parameters by name or suffix. |
| `_capture_values`, `_restore_values` | Value copy around `moveBlock`. |
