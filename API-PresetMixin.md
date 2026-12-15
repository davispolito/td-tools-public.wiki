# API: PresetMixin (`td_tools.presets.mixin`)

`PresetMixin` gives one [COMP](https://docs.derivative.ca/COMP_Class) its own presets. It adds a **Presets** [custom parameter](https://docs.derivative.ca/Custom_Parameters) page. It saves the COMP's authored state into a [PresetLibrary](API-PresetLibrary), and recalls it with checks and rollback.

There is no project-wide preset controller, no discovery, and no target parameter. Each COMP that wants presets opts in through its extension class.

Source: [`src/td_tools/presets/mixin.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/presets/mixin.py)

```python
from td_tools import PresetMixin, BaseEXT          # both exported by td_tools
from td_tools.presets import PresetMixin            # same class
```

## Terms

- **Owner:** the COMP whose extension uses `PresetMixin`.
- **Authored state:** what a person set: each parameter's mode, constant, expression text and bind text. Evaluated results are not saved.
- **Record:** one saved parameter (or adapter item). Seven fields: `owner`, `parameter`, `style`, `mode`, `constant`, `expression`, `bind`. See [API-PresetLibrary](API-PresetLibrary#records).
- **Kind:** a preset category such as `drum` or `kit`. Recall only accepts a preset of the owner's kind.
- **Identity:** the owner's current preset: `(preset_id, revision)`. Stored in `config.state.yaml`.
- **Child:** another COMP with its own `PresetMixin`, declared by the owner. Its state is saved inside the owner's preset.
- **Adapter / transaction:** pluggable capture and recall for state that is not a custom parameter. For example, rows of a [Table DAT](https://docs.derivative.ca/Table_DAT). See [API-Preset-Adapters](API-Preset-Adapters).

## Composition

List `PresetMixin` **before** `BaseEXT` in the class bases. Call `BaseEXT.__init__` first, then `PresetMixin.__init__`.

```python
# TD, extension: Extension DAT of a drum COMP.
from td_tools import BaseEXT, ParTemplate, PresetMixin

class DrumEXT(PresetMixin, BaseEXT):
    presetKind = "drum"

    def __init__(self, ownerComp):
        page = ownerComp.appendCustomPage("Drum")
        ParTemplate("Gain", par_type="Float", default=0.5, min=0.0, max=1.0,
                    help="Output level, 0 to 1.").createPar(page)
        BaseEXT.__init__(self, ownerComp, par_callback_on=True)
        PresetMixin.__init__(self, ownerComp)
```

Why the order matters:

- `PresetMixin` overrides BaseEXT's `Handle*` callback bridges. It forwards each call to BaseEXT, then notes the change for the status display. With `BaseEXT` first in the bases, these overrides never run. The constructor checks this and raises `TypeError`.
- The Presets buttons (`Presetsave`, `Presetrecall`, ...) are handled by `onParPreset*` methods. BaseEXT's parameter callbacks call them. In TouchDesigner you need `par_callback_on=True` (or other BaseEXT callback wiring), or the buttons and live "modified" tracking do nothing. You can still call the public methods directly.
- `PresetMixin` also works without `BaseEXT`. Then only direct method calls work.

If your class overrides `HandleParValueChange`, `HandleParValuesChanged`, `HandleParGroupValuesChanged`, `HandleSeqValuesChanged` or `HandleCustomParsChanged`, call `super()` so the mixin still sees the change.

## Constructor

```python
PresetMixin.__init__(self, ownerComp: COMP, *, library_file: str | None = None) -> None
```

- `ownerComp`: the owner COMP.
- `library_file`: default value for the new `Presetlibrary` parameter. `None` or `""` leaves it empty, which means "use the project setting" (see [Library path](#library-path)). It only applies when the parameter is created. An existing `Presetlibrary` keeps its value.

What it does, in order:

1. Sets `ownerComp`, and `Me` if not set yet.
2. Checks the class order. Raises `TypeError` if `BaseEXT` comes before `PresetMixin` in the MRO.
3. Gets or creates the `Presets` page and creates any missing Presets parameters. Existing parameters keep their values.
4. Calls `HandleCustomParsChanged()` if it exists, so BaseEXT watches the new parameters.
5. Resets the per-instance "modified" tracking state.
6. Stores the extension in owner [storage](https://docs.derivative.ca/OP_Class) under `td_tools_preset_ext`, with a startup value of `None`. TouchDesigner cannot reload an extension instance from a saved file. A `None` startup value keeps the owner's other storage keys safe on save and reopen.
7. Loads the library. It creates the library's parent folder if needed. A load error goes to `Presetstatus`, and `PresetLibrary` stays `None`.
8. Schedules a full status refresh one frame later with [`run(...)`](https://docs.derivative.ca/Td_Module).

It never recalls a preset. **Traced:** yes, as `PresetMixin.__init__`.

## Presets page

All parameters are created with help text. The page and every parameter are created only if missing.

| Parameter | Style | Default | Help text (from source) |
|---|---|---|---|
| `Preset` | StrMenu | `""` | Saved preset of this kind to recall. Selecting alone does not recall; pulse Recall. |
| `Presetname` | Str | `""` | Name used by Save As. Names are unique per preset kind within one library. |
| `Presetsave` | Pulse | | Overwrite this COMP's current preset, keeping its name and identity. |
| `Presetsaveas` | Pulse | | Save the current authored state as a new independent named preset. |
| `Presetrecall` | Pulse | | Restore the selected preset. Every participant is checked first; any failure rolls back. |
| `Presetrefresh` | Pulse | | Reload the library from disk and recompare the current state. Writes nothing. |
| `Presetlibrary` | File | `library_file or ""` | Preset library folder for this COMP, with one file per preset. Empty: presets.library from config.yaml (active mode), else presets/. Relative paths resolve from the project folder. Legacy JSON files remain readable. |
| `Presetcurrent` | Str, read-only | `""` | Current preset name. An asterisk means the authored state differs from its saved record. |
| `Presetmodified` | Toggle, read-only | `0` | On when the authored state differs from this COMP's current preset. |
| `Presetstatus` | Str, read-only | `"Starting"` | Latest command result or error. |

`Presetsave`, `Presetlibrary` and `Presetcurrent` start new sections when they are created.

The `Preset` menu lists the names of this owner's kind in the library, sorted without case. If `Preset` holds a preset ID (older projects), it is replaced by that preset's name.

## Hooks you can override

| Hook | Default | Called |
|---|---|---|
| `presetKind: str` (class attribute) | `"comp"` | On every command. Stripped and lowercased. Empty raises `PresetError`. |
| `presetParameters(self) -> list[Par]` | Custom parameters outside the Presets page, minus Pulse, Momentary, Header and Sequence styles and read-only ones | Each capture |
| `presetChildren(self) -> dict[str, COMP]` | `{}` | Each capture, recall, and status refresh |
| `presetAdapters(self) -> list[PresetAdapter]` | `[]` | Each capture and recall |
| `presetPrepare(self, context: dict) -> bool` | `True` | Recall, before anything is written |
| `presetWriteParameter(self, par, value, record) -> bool` | `False` | Recall, for each parameter write |
| `onPresetChildrenMismatch(self, expected, actual) -> None` | nothing | Recall, when child membership differs |
| `onPresetSaved(self, preset_id: str, revision: int)` | not defined | After a successful save or save-as |
| `onPresetRecalled(self, preset_id: str)` | not defined | After a successful recall |

The hooks and the `onParPreset*` / `Handle*` methods are excluded from call tracing on purpose.

### `presetParameters`

Return the parameters to capture. The default leaves out the Presets page so presets never save themselves. Parameters that are bound to a parameter a child already captures are removed automatically. See [Bind facades](#bind-facades).

### `presetChildren`

Return `{key: COMP}` for the child owners whose state belongs in this preset. See [Child membership](#child-membership).

### `presetAdapters`

Return extra adapters, for Table DAT rows, a sub-operator's parameters, or your own state. Each adapter needs a unique `name` other than `"."`; `"."` already holds the owner's own records. A `ParameterAdapter()` with `names=None` captures **all** editable custom parameters, including the Presets page's `Preset`, `Presetname` and `Presetlibrary`. Pass explicit names. See [API-Preset-Adapters](API-Preset-Adapters).

### `presetPrepare`

Prepare structure before a recall writes. Return `True` when ready.

- Called for the recalling owner, then for each child that is both in the preset and in a fresh `presetChildren()`, recursively.
- `context` is relative to the owner being asked:
  - `preset_id`, `name`: the preset being recalled.
  - `records`: records for this owner and below. Owners are `"."`, adapter names, and `child/<key>/...`.
  - `selection`: the saved selection metadata for this owner and below.
  - `children`: child rows with `child_key` / `parent_key` relative to this owner.
  - `frames`: `0` on the first poll, then the count of deferred frames.
- If any owner returns `False`, the recall waits one frame and asks every reachable owner again. All owners are polled each time, so independent work can start in the same frame. Start structural work once, then report readiness.
- While an owner is not ready, its children that have no `PresetMixin` yet are skipped. Once it is ready, such a child fails the recall.
- After `RECALL_PREPARE_FRAMES` deferred frames (1200, about 20 s at 60 fps), the recall fails with `"<path> did not finish preparing"`.
- An exception fails the recall: `"<path>: presetPrepare raised <Type>: <message>"`. A return value that is not a `bool` fails the recall.
- Prepare failures happen before any transaction exists, so nothing is written and nothing is rolled back.
- **What prepare writes is never journaled and never rolled back.** Creating or deleting operators here is your structural policy. td-tools never creates or deletes operators for presets.

### `presetWriteParameter`

Write one recalled parameter yourself.

- Called in `begin()` of this owner's own parameter transaction, and of its target `ParameterAdapter` transactions. It runs after the parameter's before-state is journaled and before the default write.
- `par`: the receiving parameter.
- `value`: the decoded value. For an operator reference, the resolved operator, or `""` when empty. For an expression record, the raw constant.
- `record`: a copy of the record, with its owner relative to the transaction.
- Return `True` to skip the default write. Return `False` to let the default write happen.
- Rollback and read-back still apply when you return `True`. Rollback restores the journaled parameter and its bind root. Verify reads the parameter back as the default write would (through its bind when it is bound).
- Any other return value fails the recall with `PresetError`.

Each owner's hook handles its own parameters. A child's parameters go to the child's hook.

### `onPresetChildrenMismatch`

Fix child membership before a recall. `expected` and `actual` map child key to kind. `expected` comes from the preset. `actual` comes from `presetChildren()`.

After the hook returns, `presetChildren()` is read again. A remaining mismatch fails the recall with `PresetError` before any write. The default does nothing, so a mismatch fails.

### `onPresetSaved` / `onPresetRecalled`

Optional notifications. They run after the work is done:

- `onPresetSaved(preset_id, revision)` runs after the library write and the identity write.
- `onPresetRecalled(preset_id)` runs after verify, commit, identity writes and release.

If one of them raises, the command reports failure, but the saved file or the recalled values stay. See [Rollback limits](#rollback-limits).

## Public methods

All return a plain `dict` and catch their own errors. A command on a busy owner returns `{"success": False, "error": "Preset owner is busy"}`.

### `CapturePreset`

```python
CapturePreset(self) -> dict[str, Any]
```

Snapshot the owner, its adapters and its children without writing anything.

**Returns** `{"records": [...], "selection": {...}, "children": [...]}` in the same shape `PresetLibrary.save_as` takes.

**Raises** `PresetError` (for example, a child without `PresetMixin`) and adapter errors. Unlike the commands below, it does not catch errors.

**Side effects:** updates the cached "capturable" set used by status tracking, and registers this owner as each child's parent. **Traced:** yes.

### `SavePresetAs`

```python
SavePresetAs(self, name: str | None = None) -> dict[str, Any]
```

Save the current state as a **new** preset of this owner's kind.

1. Reload the library if the files changed on disk.
2. Capture (see [CapturePreset](#capturepreset)).
3. `library.save_as(name, kind, records, selection, children=...)`. `name=None` uses `Presetname`. Names are trimmed and unique per kind, ignoring case.
4. Write the identity `(new_id, 1)` to the state file.
5. Refresh the menu and set `Preset` to the new name.
6. Call `onPresetSaved` if defined.
7. Run a full status refresh.

**Returns** `{"success": True, "action": "save_as", "preset_id": str, "revision": 1}`, or on failure `{"success": False, "action": "save_as", "published": bool, "error": str}`. The error also goes to `Presetstatus`.

Typical errors: duplicate name (`ConflictError`), blank name (`ValidationError`), a held writer lock or a disk change (`ConflictError`), a missing library. When `published` is `True`, the file was written but its durability is unconfirmed; the library is reloaded from disk.

**Traced:** yes.

### `SavePreset`

```python
SavePreset(self) -> dict[str, Any]
```

Overwrite the owner's current preset.

- Needs an identity. Without one: `"No current preset for this COMP; use Save As"`.
- Saves at the accepted revision. If the saved preset's revision changed since this owner last saved or recalled it, it fails with `ConflictError`: `"Preset changed since the last Recall/Save; Recall or use Save As"`.
- On success the revision goes up by one, and the identity is updated.
- Child presets are never saved or revised by the parent's save. Only the parent's record (with the children's state embedded) is written.

**Returns** like `SavePresetAs`, with `"action": "save"` and the new revision. **Traced:** yes.

### `RecallPreset`

```python
RecallPreset(self, preset_id: str | None = None) -> dict[str, Any]
```

Restore a preset. See [Recall phases](#recall-phases).

- `preset_id`: an ID or a name. `None` uses the `Preset` parameter. The value is matched first as an ID, then as a name within this owner's kind.
- An empty choice fails: `"Choose a preset before recalling"`. An unknown one fails: `"Preset not found: ..."`. A preset of another kind fails.

**Returns**

- Finished now: `{"success": True, "action": "recall", "pending": False, "preset_id": str, "revision": int}`, plus `"warning"` when a `release()` raised.
- Waiting for prepare: `{"success": True, "action": "recall", "pending": True, "phase": "prepare", "preset_id": ..., "revision": ...}`.
- Waiting for adapters to settle: the same with `"pending": True` and no `phase`.
- Failed: `{"success": False, "action": "recall", "published": False, "error": str}`.

A pending recall finishes in later frames. The final result is not returned to the caller. Watch `Presetstatus`, or use `onPresetRecalled`. The owner stays busy until the recall ends.

**Traced:** yes.

### `RefreshPresetStatus`

```python
RefreshPresetStatus(self, check_disk: bool = True) -> dict[str, Any]
```

Compare the current state with the saved preset and update `Presetcurrent`, `Presetmodified` and `Presetstatus`. It writes no owner state.

- With `check_disk=True`, it follows a changed library path (for example after a mode change), and reloads the library if the files changed.
- If the identity points to a preset that no longer exists, the identity is cleared (stored as `null`) and the status says `"Saved preset no longer exists; use Save As"`.
- It rebuilds the incremental tracking state used by later value changes.

**Returns** `{"ready": True, "current": str, "modified": bool, "count": int, "preset_id": str}`. On error, `{"ready": False, "error": str}`. When busy, `{"ready": False, "busy": True}`. **Traced:** yes.

Status texts: `"Ready: N authored parameters; use Save As"`, `"Matches saved preset"`, `"Modified"`, `"Saved preset no longer exists; use Save As"`. Suffixes may follow: `"; saved revision changed, Recall or Save As before Save"`, `"; N bound facades deduplicated"`, `"; identity kept in owner storage (<reason>)"`.

## Properties

- `PresetLibrary -> PresetLibrary | None`: the loaded library. `None` when `Presetlibrary` could not load. Not traced.
- `PresetIdentity -> tuple[str, int]`: `(preset_id, revision)` for this owner in the active mode, or `("", 0)`. It is `("", 0)` when the stored identity belongs to another library file or folder. Not traced.

## Parameter handlers

BaseEXT calls these by name. You can call them directly too.

| Method | Does |
|---|---|
| `onParPresetsave()` | `SavePreset()` |
| `onParPresetsaveas()` | `SavePresetAs()` |
| `onParPresetrecall()` | `RecallPreset()` |
| `onParPresetrefresh()` | `RefreshPresetStatus(check_disk=True)` |
| `onParPresetlibrary(par=None, val=None, prev=None)` | Reload the library from the new path, then `RefreshPresetStatus(check_disk=False)` |
| `HandleCustomParsChanged()` | Forward to BaseEXT, then schedule a full compare |
| `HandleParValueChange(par, prev=None)`, `HandleParValuesChanged(changes)`, `HandleParGroupValuesChanged(changes)`, `HandleSeqValuesChanged(changes)` | Forward to BaseEXT, then note the changed parameters |

## Class constants

| Name | Value | Meaning |
|---|---|---|
| `PRESET_PAGE` | `"Presets"` | Page name |
| `PRESET_STORAGE_KEY` | `"td_tools_preset_ext"` | Owner storage key of the extension |
| `IDENTITY_KEY` | `"td_tools_preset_identity"` | Pre-0.6.0 identity in owner storage; fallback and migration source |
| `PRESET_STATE_KEY` | `"preset"` | Key in `config.state.yaml` under `ops: <owner path>:` |
| `LIBRARY_DIR` | `"presets"` | Fallback library, relative to the project folder |
| `CHILD_PREFIX` | `"child"` | Record owner prefix for children: `child/<key>` |
| `RECALL_SETTLE_FRAMES` | `1200` | Frames a recall waits for adapters to settle before rollback |
| `RECALL_PREPARE_FRAMES` | `1200` | Frames a recall waits for prepare before failing |

---

## Library path

The library location comes from the first source that is set:

1. The `Presetlibrary` parameter.
2. `presets.library` in `config.yaml`, merged for the active mode ([project_config](API-Config#project_config)).
3. `presets` (`LIBRARY_DIR`).

`~` is expanded. A relative path resolves from the project folder (the process working directory when there is no project folder). The parent folder is created when the library loads.

A path ending in `.json` is a **one-file library**: all presets in one file. Any other path is a **folder library**: one file per preset. The default, `presets`, is a folder library. See [API-PresetLibrary](API-PresetLibrary#one-file-and-folder-libraries).

When `config.yaml` cannot be read, the library does not load. `Presetstatus` shows `"Cannot load preset library: Cannot read presets.library: ..."`.

A full refresh with `check_disk=True` resolves the path again. So editing `config.yaml`, or launching with another mode, switches the library.

## Identity

The owner's current preset lives in [config.state.yaml](API-Config-State), in the active mode:

```yaml
<mode>:
  ops:
    '<owner.path>':
      preset: {id: <preset id>, revision: <int>, library: <library>}
```

- `library` is project-relative (POSIX slashes) when the library is inside the project folder, otherwise absolute.
- Because the key is the mode, `dev` and `release` each remember their own last preset.
- The identity survives a `.tox` rebuild, lost owner storage and extension reinit, because it is not in storage. It does not survive renaming or moving the owner, because the key is the owner's path.
- `PresetIdentity` is `("", 0)` when the stored `library` does not match the loaded library. Switching libraries therefore drops the identity.
- No current preset is stored as `preset: null`.
- A recall writes the owner's identity and its children's identities in one locked write. A child gets an identity only when it uses the same library path as the parent.

**Migration from older versions.** If the state file has no `preset` entry for this owner and mode, and owner storage has a well-formed identity under `td_tools_preset_identity`, it is copied into the state file once. Later reads use the state entry, even when it is `null`.

**Fallback.** If the state file cannot be read (no project folder, no PyYAML, invalid file), the identity is read from owner storage. `Presetstatus` ends with `"; identity kept in owner storage (<reason>)"`. If a write fails, the identity goes to owner storage (with an absolute library path), and the state write is retried on the next identity read. A corrupt state file is never overwritten.

## Snapshot contents

A capture builds three things:

- **records**: the owner's own parameters (owner `"."`), each adapter's records (owner = adapter name, or nested under it), and each child's records with owners prefixed `child/<key>`. Nested children use `child/<key>/child/<subkey>`.
- **selection**: metadata, per owner. Keys: `kind`, `source_path` (the owner's path at capture), `parameters` (space-separated captured names), and `deduplicated` when facades were removed. Children use prefixed keys such as `child/kick.kind`. `source_path` keys never count as a change.
- **children**: one row per child: `child_key` (`kick`, or `kick/sub` when nested), `parent_key` (`""` at the top), `kind`, and `child_preset_id` (the child's current identity at capture). The ID is an association only. Changing it does not mark the parent modified.

### Bind facades

A **facade** is an owner parameter in bind mode whose bind chain reaches a parameter that a declared child already captures. Saving both would store the same state twice. So the owner's facade is left out of its own records. The chain is followed through several binds. Facades whose master is not captured stay in, and their bound value is saved.

## Child membership

- `presetChildren()` decides membership. td-tools never creates, deletes or finds children by itself.
- Keys must be nonempty, contain no `/`, and have no surrounding spaces.
- Each child COMP must hold a `PresetMixin` extension in its storage (`td_tools_preset_ext`). Otherwise capture and recall fail with `"Child <key> (<path>) has no PresetMixin extension"`.
- On recall, the preset's children (key and kind) must match `presetChildren()`. If not, `onPresetChildrenMismatch` runs once. A remaining mismatch fails before any write.
- Each parent-to-child walk registers the parent on the child. A child's value change then updates the parent's modified state without a full parent snapshot.

## Recall phases

```
RecallPreset
  ├─ reload library if changed; resolve ID or name; check kind
  ├─ prepare: presetPrepare on owner and preset children     (may wait frames)
  ├─ build transactions: own parameters, adapters, children
  │     └─ child membership check (onPresetChildrenMismatch)
  ├─ preflight every transaction                             (no writes)
  ├─ begin every transaction, in order                       (journal, then write)
  ├─ settle: wait until every ready() is True                (may wait frames)
  ├─ verify every transaction                                (read back)
  ├─ commit every transaction
  ├─ write identities (owner and same-library children), update menus
  ├─ release every transaction                               (errors become warnings)
  ├─ onPresetRecalled(preset_id)
  └─ full status refresh
```

Details:

- **Prepare** may defer by frames (see [presetPrepare](#presetprepare)).
- **Build.** The owner's own records go to a `ParameterTransaction`. Each adapter gets the records whose owner equals or is nested under its name, rewritten relative to the adapter. Adapters with no matching records get no transaction. Children build theirs recursively.
- **Preflight** checks everything without writing: parameters exist, styles match, modes are restorable, menu values are valid, operator paths resolve, sequence counts fit `maxBlocks`, and expression/bind records can be applied (see [API-Preset-Adapters](API-Preset-Adapters#how-parameter-records-are-written)).
- **Begin.** Each transaction is added to the rollback list **before** its `begin()` is called.
- **Settle.** If any `ready()` is `False`, the recall waits one frame and asks again. After `RECALL_SETTLE_FRAMES` frames it fails with `"Recall did not settle in time"` and rolls back.
- **Deferred steps** run with `run(..., delayFrames=1, fromOP=ownerComp)`. Each deferred step first checks that this extension instance is still the one stored on the owner. A replaced instance stops without rolling back.

## Rollback guarantees

Any failure after the first `begin()` and before identities are written rolls back **every** transaction on the rollback list:

- in reverse order;
- including a transaction whose `begin()` raised partway, or before it wrote anything;
- each `rollback()` is attempted even if an earlier one failed.

The error then reads `"<cause>; rollback failed: <details>"` when a rollback failed, or just `"<cause>"`.

The built-in transactions:

- **ParameterTransaction** restores sequence block counts first, then each journaled parameter's mode, expression, bind text and constant, then the sequence block parameters. When a recall wrote a value through a bind, the bind root is restored too. Every item is attempted; failures are raised together as `"rollback incomplete"`.
- It refuses to overwrite a parameter that was retired or replaced during the recall, or a sequence row that someone else edited after the recall wrote it. That edit is kept, and the refusal is reported.
- **TableTransaction** writes back each journaled table. A table that no longer exists is skipped.

See [API-Preset-Adapters](API-Preset-Adapters) for the rollback contract your own transactions must follow.

## Rollback limits

- Prepare writes are never rolled back.
- Failures in preflight or child-membership checks happen before any write. Nothing is rolled back because nothing was written.
- Rollback restores authored state (mode, expression, bind, constant, table rows). It does not undo side effects: callbacks that ran, operators that cooked, files or devices your code touched.
- td-tools suspends BaseEXT callbacks only while it changes a sequence's block count. Other recall writes and rollback writes reach your parameter callbacks like any edit.
- After identities are written, the recall is final. If `onPresetRecalled` (or anything after it) raises, the recall is reported as failed and `rollback()` is called on every transaction, but `release()` already cleared the built-in journals, so the recalled values stay. Your own transactions must treat `rollback()` after `release()` as a no-op.
- Likewise, if `onPresetSaved` raises, the save is reported as failed, but the preset file and identity were already written.
- Rollback is not TouchDesigner undo, and it is not crash-safe. A TouchDesigner crash during a recall leaves whatever was written.

## Modified tracking

- A value change on a captured parameter (or a facade) compares **one record** with the saved preset, one frame later. The owner's parent is notified with the fresh records.
- A structural change, a deleted parameter, a command, the Refresh pulse, or `HandleCustomParsChanged` runs the full compare.
- State outside parameters (adapters) is not observed. Call `RefreshPresetStatus()` after changing it.
- Changes to Presets page parameters and to parameters left out by `presetParameters()` schedule nothing.
- A parameter added after the last snapshot is unknown until a full compare. Call `HandleCustomParsChanged()` after adding parameters.

## TD/offline boundary

- In TouchDesigner, deferred steps use `run()`. The Presets buttons and live tracking need BaseEXT callbacks.
- Offline with `td_mock`, `run()` does nothing. Synchronous saves and recalls work. Deferred prepare or settle never continues, and the queued initial refresh never runs; call `RefreshPresetStatus()` yourself.
- Identity needs a project folder and PyYAML. Offline, set `td_mock.project.folder`.
- There is no public teardown method. Queued work checks that the stored extension is still this instance before it runs.

## Example

<!-- offline-check -->
```python
import os, tempfile
from pathlib import Path
from td_tools import td_mock, BaseEXT, ParTemplate, PresetMixin

class DrumEXT(PresetMixin, BaseEXT):
    presetKind = "drum"
    def __init__(self, ownerComp):
        ParTemplate("Gain", par_type="Float", default=0.5, min=0.0, max=1.0,
                    help="Output level, 0 to 1.").createPar(ownerComp.appendCustomPage("Drum"))
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)  # offline: no callback DATs
        PresetMixin.__init__(self, ownerComp)

class KitEXT(PresetMixin, BaseEXT):
    presetKind = "kit"
    def __init__(self, ownerComp):
        ParTemplate("Swing", par_type="Float", default=0.0,
                    help="Swing amount, 0 to 1.").createPar(ownerComp.appendCustomPage("Kit"))
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)
        PresetMixin.__init__(self, ownerComp)
    def presetChildren(self):
        return {"kick": self.ownerComp.op("kick"), "snare": self.ownerComp.op("snare")}

os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    kit = td_mock.COMP("project1").create("baseCOMP", "kit")
    kick, snare = kit.create("baseCOMP", "kick"), kit.create("baseCOMP", "snare")
    DrumEXT(kick); DrumEXT(snare)
    ext = KitEXT(kit)

    print(ext.SavePresetAs("Session")["success"])              # True
    print(sorted({r["owner"] for r in ext.CapturePreset()["records"]}))
    # ['.', 'child/kick', 'child/snare']
    kick.par.Gain.val = 0.9
    print(ext.RefreshPresetStatus()["current"])                # Session*
    result = ext.RecallPreset("Session")
    print(result["success"], result["pending"], kick.par.Gain.eval())   # True False 0.5
    print(ext.PresetIdentity[1], kit.par.Presetstatus.eval())  # 1 Matches saved preset
    print(sorted(p.relative_to(folder).as_posix() for p in Path(folder).rglob("*.json")))
    # ['presets/drumkits/Session.json']
```

### Rollback example

<!-- offline-check -->
```python
import os, tempfile
from td_tools import td_mock, BaseEXT, ParTemplate, PresetMixin
from td_tools.presets import PresetError

class DeviceTransaction:            # a participant that always fails its read-back
    def preflight(self): pass
    def begin(self): pass
    def ready(self): return True
    def verify(self): raise PresetError("device did not confirm")
    def rollback(self): pass
    def commit(self): pass
    def release(self): pass

class DeviceAdapter:
    name = "device"
    def capture(self, owner):
        return [{"owner": "device", "parameter": "state", "style": "Str", "mode": "CONSTANT",
                 "constant": "on", "expression": "", "bind": ""}]
    def transaction(self, owner, records, *, source_path=None):
        return DeviceTransaction()

class LampEXT(PresetMixin, BaseEXT):
    presetKind = "lamp"
    def __init__(self, ownerComp):
        ParTemplate("Level", par_type="Float", default=0.5,
                    help="Lamp level, 0 to 1.").createPar(ownerComp.appendCustomPage("Lamp"))
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)
        PresetMixin.__init__(self, ownerComp)
    def presetAdapters(self):
        return [DeviceAdapter()]

os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    lamp = td_mock.COMP("project1").create("baseCOMP", "lamp")
    ext = LampEXT(lamp)
    ext.SavePresetAs("Bright")                 # saves Level 0.5
    lamp.par.Level.val = 0.1
    result = ext.RecallPreset("Bright")        # Level is written, then verify fails
    print(result["success"], result["error"])  # False device did not confirm
    print(lamp.par.Level.eval())               # 0.1: the write was rolled back
    print(lamp.par.Presetstatus.eval())        # recall failed: device did not confirm
```

### Child mismatch example

<!-- offline-check -->
```python
import os, tempfile
from td_tools import td_mock, BaseEXT, ParTemplate, PresetMixin

class LampEXT(PresetMixin, BaseEXT):
    presetKind = "lamp"
    def __init__(self, ownerComp):
        ParTemplate("Level", par_type="Float", default=0.5,
                    help="Lamp level, 0 to 1.").createPar(ownerComp.appendCustomPage("Lamp"))
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)
        PresetMixin.__init__(self, ownerComp)

class RigEXT(PresetMixin, BaseEXT):
    presetKind = "rig"
    def __init__(self, ownerComp):
        self.lamps = {}
        BaseEXT.__init__(self, ownerComp, par_callback_on=False, defer_ready=False)
        PresetMixin.__init__(self, ownerComp)
    def presetChildren(self):
        return dict(self.lamps)
    def onPresetChildrenMismatch(self, expected, actual):
        # Membership is the owner's policy. Here: adopt existing lamps by key, drop extras.
        for key in expected.keys() - actual.keys():
            self.lamps[key] = self.ownerComp.op(key)
        for key in actual.keys() - expected.keys():
            self.lamps.pop(key)

os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    rig = td_mock.COMP("project1").create("baseCOMP", "rig")
    a, b = rig.create("baseCOMP", "a"), rig.create("baseCOMP", "b")
    LampEXT(a); LampEXT(b)
    ext = RigEXT(rig)
    ext.lamps = {"a": a, "b": b}
    ext.SavePresetAs("Two")
    ext.lamps = {"a": a}                       # b is no longer a member
    print(ext.RecallPreset("Two")["success"], sorted(ext.lamps))   # True ['a', 'b']
```

## Notes on the examples

- The offline examples use `par_callback_on=False` because `td_mock` has no callback DATs.
- The composition example at the top is for TouchDesigner. Callbacks, deferred frames and pulses need a running project.

## Related

- [API-PresetLibrary](API-PresetLibrary): storage, file formats, conflicts.
- [API-Preset-Adapters](API-Preset-Adapters): adapters, transactions, write rules.
- [API-Config-State](API-Config-State): where identity lives.
- [API-BaseEXT](API-BaseEXT): callbacks that drive the Presets page.
