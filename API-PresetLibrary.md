# API: PresetLibrary (`td_tools.presets.library`, `td_tools.presets.directory`)

`PresetLibrary` stores presets as four tables of string cells and publishes them to disk with conflict checks. It imports no TouchDesigner objects and runs anywhere Python runs. [PresetMixin](API-PresetMixin) uses it; you can also use it directly from tools and tests.

Libraries in the `volumes-presets` format (`format: "volumes-presets"`) are read, and published again with that same format string.

Sources:
[`src/td_tools/presets/library.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/presets/library.py),
[`src/td_tools/presets/directory.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/presets/directory.py)

```python
from td_tools import PresetLibrary, PresetError                 # exported by td_tools
from td_tools.presets import (ConflictError, DurabilityError, ValidationError,
                              canonical_records, canonical_children,
                              record_differences, snapshot_differences)
from td_tools.presets.library import scalar_cells, read_scalar, validate_tables  # module-level helpers
from td_tools.presets.directory import export_directory                           # folder migration
```

## Data model

### Tables

A library is four tables. Each is a list of rows; the first row is the header; every cell is a `str`.

| Table | Header | One row per |
|---|---|---|
| `catalog` | `id, kind, name, revision` | preset |
| `selection` | `preset_id, key, type, value` | selection metadata entry |
| `state` | `preset_id, owner, parameter, style, mode, constant_type, constant, expression, bind` | record |
| `children` | `preset_id, child_key, parent_key, kind, child_preset_id` | child row |

Rules checked on every load and save:

- IDs are unique and nonempty. Generated IDs are `uuid4().hex`.
- `kind` is stored stripped and lowercased. `name` is stored stripped. A name is unique within its kind, ignoring case.
- `revision` is a positive integer written without leading zeros or signs.
- Every `selection`, `state` and `children` row belongs to a catalog row.

### Records

A record is one saved parameter or adapter item. It has exactly seven fields:

| Field | Type | Meaning |
|---|---|---|
| `owner` | nonempty `str` | `"."` for the owner itself, an adapter name, or `child/<key>/...` |
| `parameter` | nonempty `str` | parameter name, or an adapter-defined name |
| `style` | nonempty `str` | parameter style such as `Float`, or `Sequence` / `Table` for adapter records |
| `mode` | `str` | `CONSTANT`, `EXPRESSION`, `BIND` or `EXPORT`; any case on input, stored uppercase |
| `constant` | JSON scalar | `None`, `bool`, `int`, finite `float`, or `str` |
| `expression` | `str`, may be empty | expression text, exactly as written |
| `bind` | `str`, may be empty | bind expression text, exactly as written |

Evaluated values are never part of a record. The pair `(owner, parameter)` is the record key and must be unique within a preset.

### Scalar encoding

A constant is stored as two cells, `type` and `value`, so types survive a round trip:

| Python value | `type` | `value` |
|---|---|---|
| `None` | `null` | `""` |
| `True` / `False` | `bool` | `true` / `false` |
| `int` (exact type) | `int` | `str(v)` |
| `float` (finite, exact type) | `float` | `repr(v)` |
| `str` | `str` | the string |

`1`, `1.0` and `True` stay different, also when comparing for "modified". Subclasses such as `IntEnum` or numpy numbers are rejected.

### Selection

A mapping of nonempty string keys to JSON scalars. It carries metadata such as `kind` and `parameters`. `source_path` must be a string when present. Keys named `source_path` or ending in `.source_path` record where state was captured; they never count as a change.

### Children

A child row has exactly `child_key`, `parent_key`, `kind`, `child_preset_id`.

- `child_key` is a relative path such as `kick` or `kick/sub`. No backslashes, no control characters, no empty, `.` or `..` parts, no spaces around parts.
- `parent_key` is `""` for a top-level child, or another row's `child_key`.
- `kind` must already be stripped and lowercase.
- `child_preset_id` may be empty. It is an association with a separate preset, not a reference that must exist.
- No duplicate keys, no orphans, no cycles.

### Bundle file

On disk a bundle is UTF-8 JSON with sorted keys, two-space indent and a trailing newline:

```json
{"format": "td-tools-presets", "generation": 3, "schema": 1, "tables": {"catalog": [...], "children": [...], "selection": [...], "state": [...]}}
```

- `format` is `td-tools-presets`, or `volumes-presets` for libraries read in that format. Other values are rejected.
- `schema` is `1`.
- `generation` is a nonnegative integer that goes up by one with each publish (one-file mode).
- Duplicate JSON keys, `NaN` and infinity are rejected.

## One-file and folder libraries

The path given to `PresetLibrary(path)` picks the storage mode, once, at construction:

| Path | Mode | Layout |
|---|---|---|
| ends in `.json` (any case) and is not a folder | **one-file** | all presets in one bundle file |
| anything else, or an existing folder | **folder** | one bundle file per preset |

`PresetMixin`'s default library, `presets`, is a folder library.

### One-file mode

- Reading a missing file gives an empty library. Nothing is written until the first save.
- Each save publishes the whole bundle.
- The parent folder must exist. `PresetMixin` creates it; direct users must create it, or the save fails with `PresetError`.
- The lock file is `.<file name>.lock` beside the bundle.

### Folder mode

- Each preset is its own bundle with exactly one catalog row, at `<root>/<kind folder>/<encoded name>.json`.
- The kind folder is `KIND_FOLDERS[kind]` when listed (`kit` → `drumkits`, `drum` → `drumunits`, `keyboard` → `keyboards`, the folder names used by `volumes-presets` libraries), else the encoded kind.
- Names and kinds are percent-encoded into one safe path part. `.` and `..` are escaped. Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM0`–`COM9`, `LPT0`–`LPT9`) get a `_` prefix. Preset IDs never appear in file names.
- Only `*/*.json` one level down is read. JSON files directly in the root are ignored (old backups may live there).
- Every file must sit at the path its own kind and name produce. A renamed or moved file fails the load with `ValidationError`. Symlinks fail too.
- A missing root folder reads as an empty library. The first save creates it.
- A save must change **exactly one** preset. Only that one file is replaced. Removing presets is refused.
- The `generation` of the loaded library is the sum of the files' revisions.
- The conflict digest covers every file's relative path and bytes.
- The lock file is `<root>/.presets.lock`.
- In folder mode, `adopt_tables()` edits to other presets are not published by a save; the library is reloaded from disk after each save.

Moving a one-file library to a folder library: use [`export_directory`](#export_directory), then point the owner's `Presetlibrary` (or `presets.library`) at the new folder.

## Publish guarantees

Both modes publish the same way:

1. Take a nonblocking exclusive lock (`fcntl.flock` on macOS/Linux, `msvcrt.locking` on Windows). A held lock raises `ConflictError` at once. The lock is advisory; other writers must use it too.
2. Compare the disk digest with the digest this instance last loaded or wrote. A difference raises `ConflictError` ("changed on disk; reload before saving"). This also catches a deleted file.
3. Write a temporary file in the same folder, `fsync` it, and read it back. A mismatch raises `ValidationError`.
4. Check the digest again, then `os.replace` the temporary file into place.
5. Update memory from the published data, then `fsync` the folder (not on Windows).

A failure before step 4 leaves the disk and the in-memory library as they were, and raises `PresetError` or a subclass. A failure in step 5 after the replace raises `DurabilityError`: the new data is published, but its durability is not confirmed.

---

## Errors

| Class | Base | Raised when |
|---|---|---|
| `PresetError` | `Exception` | Base class. Also: a save failed before publication (I/O error). |
| `ValidationError` | `PresetError` | Bad input, bad stored data, unknown preset ID. |
| `ConflictError` | `PresetError` | Duplicate name, stale revision, held lock, changed disk, file name collision. |
| `DurabilityError` | `PresetError` | Published, but folder `fsync` failed. Has `published = True`. |

`PresetError` is exported from `td_tools`. All four are in `td_tools.presets`.

## `PresetLibrary`

```python
class PresetLibrary:
    def __init__(self, path: str | os.PathLike[str]) -> None
```

Create a library for `path` and call `load()`.

- **Raises** `ValidationError` when the existing file or folder holds invalid data, and `OSError` for other read errors (a missing file is fine).
- **Side effects:** reads disk only.
- **Traced:** yes, `PresetLibrary.__init__`.

Attribute: `path: Path`, the path as given.

### Properties

None of the properties are traced.

| Property | Type | Value |
|---|---|---|
| `tables` | `dict[str, list[list[str]]]` | Deep copy of the four tables. Safe to render into Table DATs. |
| `generation` | `int` | Generation last loaded or published by this instance. |
| `format` | `str` | Format string this library reads and republishes. |
| `digest` | `str \| None` | SHA-256 of what this instance expects on disk. `None` when nothing is on disk. |

### `load`

```python
load(self) -> dict[str, Any]
```

Read and validate the disk state, replacing memory. On error, memory is kept as it was and the error is raised. **Returns** a deep copy of the bundle (`format`, `schema`, `generation`, `tables`). **Traced:** yes.

### `refresh_if_changed`

```python
refresh_if_changed(self) -> bool
```

Load the disk state only if its digest differs from the one this instance holds. A deleted file reads as an empty library. **Returns** `True` when memory changed. **Raises** `ValidationError` for invalid disk data, and keeps memory as it was. **Traced:** yes.

### `adopt_tables`

```python
adopt_tables(self, tables: dict[str, list[list[str]]]) -> None
```

Use tables from elsewhere (for example Table DATs) as the in-memory library. They are validated and copied. The disk digest is **not** reset, so the next save still detects disk changes. Nothing is written. **Raises** `ValidationError` and keeps the old tables. **Traced:** yes.

### `catalog`

```python
catalog(self, kind: str | None = None) -> list[dict[str, Any]]
```

**Returns** `[{"id": str, "kind": str, "name": str, "revision": int}, ...]` in table order. `kind` is stripped and lowercased before matching. **Raises** `ValidationError` for a blank `kind`. **Traced:** yes.

### `get`

```python
get(self, preset_id: str) -> dict[str, Any]
```

**Returns** one detached snapshot:

```python
{"id", "kind", "name", "revision": int,
 "records": [...],          # canonical, sorted by (owner, parameter)
 "children": [...],         # canonical, sorted by child_key
 "selection": {...},
 "source_path": selection.get("source_path")}
```

**Raises** `ValidationError("Preset not found: ...")`. **Traced:** yes.

### `modified_keys`

```python
modified_keys(self, preset_id: str, records, selection, *, children=()) -> set[tuple[str, str]]
```

Compare a current state with the saved preset. **Returns** the `(owner, parameter)` keys that differ or exist on one side only, plus `("", "selection")` when the selection differs (ignoring `source_path` keys) and `("", "children")` when the child structure differs (keys, parents, kinds; not `child_preset_id`). Empty means unchanged. **Raises** `ValidationError` for an unknown ID or invalid input. **Traced:** yes.

### `is_modified`

```python
is_modified(self, preset_id: str, records, selection, *, children=()) -> bool
```

`bool(modified_keys(...))`. Call `refresh_if_changed()` first to compare against changes from other processes. **Traced:** yes.

### `save_as`

```python
save_as(self, name: str, kind: str, records, selection, *, children=()) -> str
```

Publish a **new** preset with revision 1. **Returns** the new ID. **Raises** `ConflictError` when the name already exists in the kind (ignoring case and outer spaces), `ValidationError` for invalid input, plus the [publish errors](#publish-guarantees). Existing presets, including child presets, are not changed. **Traced:** yes.

### `save`

```python
save(self, preset_id: str, expected_revision: int, records, selection, *, children=()) -> int
```

Replace one preset at the revision you expect. **Returns** the new revision (`expected_revision + 1`). Kind and name stay.

- `expected_revision` must be an `int` equal to the stored revision, else `ConflictError("Preset changed since the last Recall/Save; Recall or use Save As")`.
- Leaving out `children` saves an empty child graph.
- Child presets named in `children` are never saved or revised.

**Raises** `ValidationError` for an unknown ID or invalid input, plus the publish errors. **Traced:** yes.

### Example

<!-- offline-check -->
```python
import tempfile
from pathlib import Path
from td_tools import PresetLibrary
from td_tools.presets import ConflictError

record = {"owner": ".", "parameter": "Gain", "style": "Float", "mode": "CONSTANT",
          "constant": 0.5, "expression": "", "bind": ""}
with tempfile.TemporaryDirectory() as folder:
    lib = PresetLibrary(Path(folder) / "presets.json")       # one-file mode
    preset_id = lib.save_as("Soft", "drum", [record], {"kind": "drum"})
    print(lib.catalog("Drum"), lib.generation, lib.format)
    # [{'id': '...', 'kind': 'drum', 'name': 'Soft', 'revision': 1}] 1 td-tools-presets
    louder = {**record, "constant": 0.6}
    print(lib.save(preset_id, 1, [louder], {"kind": "drum"}))          # 2
    print(lib.modified_keys(preset_id, [record], {"kind": "drum"}))   # {('.', 'Gain')}
    try:
        lib.save(preset_id, 1, [record], {"kind": "drum"})             # stale revision
    except ConflictError as exc:
        print(exc)
    try:
        lib.save_as("soft ", "drum", [record], {})                     # same name, other case
    except ConflictError as exc:
        print(exc)                                                     # Preset already exists in drum: soft
```

---

## Module functions (`td_tools.presets.library`)

None of these are traced. The first four are also in `td_tools.presets.__all__`.

### `canonical_records`

```python
canonical_records(records: Iterable[Mapping[str, Any]]) -> list[Record]
```

Validate records and return copies sorted by `(owner, parameter)`. Modes become uppercase. **Raises** `ValidationError` for missing or extra fields, empty required strings, unknown modes, non-scalar or non-finite constants, and duplicate keys.

### `canonical_children`

```python
canonical_children(children: Iterable[Mapping[str, Any]]) -> list[dict[str, str]]
```

Validate child rows (see [Children](#children)) and return them sorted by `child_key`. **Raises** `ValidationError`.

### `record_differences`

```python
record_differences(saved: Iterable[Mapping], current: Iterable[Mapping]) -> set[tuple[str, str]]
```

Keys whose record differs, or exists on one side only. It does not validate input.

### `snapshot_differences`

```python
snapshot_differences(saved: Mapping[str, Any], records, selection, *, children=()) -> set[tuple[str, str]]
```

Like `modified_keys`, but `saved` is a snapshot you already have from `get()`. Validates `records` and `selection`.

### `record_key`, `record_signature`, `records_differ`

```python
record_key(record: Mapping[str, Any]) -> tuple[str, str]          # (owner, parameter)
record_signature(record: Mapping[str, Any]) -> tuple[str, ...]    # comparable form, keeps scalar types
records_differ(current: Mapping[str, Any], saved: Mapping[str, Any]) -> bool
```

`records_differ` compares signatures, so `1`, `1.0` and `True` differ. `record_signature` raises `ValidationError` for a constant that is not a JSON scalar.

### `scalar_cells`, `read_scalar`

```python
scalar_cells(value: Any) -> tuple[str, str]
read_scalar(kind: str, value: str) -> Scalar
```

Encode and decode the two-cell scalar form (see [Scalar encoding](#scalar-encoding)). `read_scalar` accepts only the exact form `scalar_cells` produces. Both raise `ValidationError`.

### `validate_tables`

```python
validate_tables(tables: Any) -> Tables
```

Return a validated deep copy of the four tables. **Raises** `ValidationError`.

<!-- offline-check -->
```python
from td_tools.presets import canonical_records, record_differences
from td_tools.presets.library import scalar_cells, read_scalar, records_differ

a = {"owner": ".", "parameter": "Gain", "style": "Float", "mode": "constant",
     "constant": 1, "expression": "", "bind": ""}
b = {**a, "constant": 1.0}
print(canonical_records([a])[0]["mode"])            # CONSTANT
print(records_differ(a, b))                         # True: int and float differ
print(record_differences([a], [b]))                 # {('.', 'Gain')}
print(scalar_cells(0.1), read_scalar("bool", "true"))   # ('float', '0.1') True
```

### Constants and types

| Name | Value |
|---|---|
| `FORMAT` | `"td-tools-presets"` |
| `LEGACY_FORMATS` | `frozenset({"volumes-presets"})` |
| `ACCEPTED_FORMATS` | `FORMAT` plus `LEGACY_FORMATS` |
| `SCHEMA_VERSION` | `1` |
| `HEADERS` | the four table headers shown above |
| `RECORD_FIELDS` | the seven record fields |
| `CHILD_FIELDS` | the four child fields |
| `MODES` | `frozenset({"CONSTANT", "EXPRESSION", "BIND", "EXPORT"})` |
| `SELECTION_KEY` | `("", "selection")`, the key `modified_keys` uses for selection changes |
| `CHILDREN_KEY` | `("", "children")`, the key for child structure changes |
| `Scalar` | `str \| int \| float \| bool \| None` |
| `Record` | `dict[str, Any]` |
| `Tables` | `dict[str, list[list[str]]]` |

## Folder functions (`td_tools.presets.directory`)

These were added for folder libraries. None are traced. `PresetLibrary` calls `read_directory` and `publish_directory` for you.

### `KIND_FOLDERS`

`{"kit": "drumkits", "drum": "drumunits", "keyboard": "keyboards"}`. Folder names for these kinds. They match the folder names used by `volumes-presets` libraries. Other kinds use their encoded name. Because of this map, a kind named `drumkits` and the kind `kit` share one folder; a save that would overwrite another preset's file raises `ConflictError("Preset filename collision ...")`.

### `preset_path`

```python
preset_path(root: Path, row: list[str]) -> Path
```

The file of one preset. `row` is a catalog row `[id, kind, name, revision]`. **Returns** `root / <kind folder> / <encoded name>.json`.

### `split_bundle`

```python
split_bundle(bundle: dict[str, Any]) -> dict[str, dict[str, Any]]
```

Split a full bundle into one validated bundle per preset, keyed by ID. Each part's `generation` is that preset's revision. **Raises** `ValidationError`.

### Directory snapshots

These low-level helpers work outside TouchDesigner. Use them when several
owners need the same validated view. For ordinary reads, use `PresetLibrary`.

- `capture_directory(root: Path) -> tuple[str | None, list[tuple[Path, bytes]]]`
  reads sorted `*/*.json` paths once. It returns a SHA-256 digest of relative
  names and bytes plus the captured files. An empty folder returns `(None, [])`.
  A symlinked file or containing kind folder raises `ValidationError`. File
  reads can raise `OSError`. This step does not parse JSON.
- `snapshot_from_capture(root: Path, digest: str | None, files: list[tuple[Path, bytes]]) -> DirectorySnapshot`
  uses the resolved root and digest to find a validated bundle. On a miss it
  checks the captured data and caches a valid result. Invalid presets raise
  `ValidationError`. Pass the digest and files from the same capture unchanged.
  A cache hit skips parsing, and a missing digest selects an empty bundle.
- `DirectorySnapshot(bundle: dict[str, Any], digest: str | None)` is a named
  tuple. Its constructor stores the supplied fields without validation.
  Owners may share the nested dictionary. Never edit it in place.
- `clear_directory_cache() -> None` drops all cached versions in this process.
  It leaves disk files and snapshots already held by owners intact.

```python
from pathlib import Path
from td_tools.presets.directory import (
    DirectorySnapshot, capture_directory, clear_directory_cache, snapshot_from_capture,
)

root = Path("presets")
digest, files = capture_directory(root)
view: DirectorySnapshot = snapshot_from_capture(root, digest, files)
print(view.digest, len(view.bundle["tables"]["catalog"]) - 1)
clear_directory_cache()  # Optional cleanup for an isolated test process
```

### `read_directory`

```python
read_directory(root: Path) -> tuple[dict[str, Any], str | None]
```

Read every `*/*.json` under `root`. Unchanged contents can reuse a validated bundle. Treat the returned dictionary as read-only because other owners may share it. **Returns** `(bundle, digest)`; `digest` is `None` when there are no files. **Raises** `ValidationError` for symlinks, a file with more or fewer than one preset, duplicate IDs, a file at the wrong path, or invalid data. `OSError` from reading is not wrapped.

### `publish_directory`

```python
publish_directory(library: Any, candidate: dict[str, Any]) -> None
```

Replace the one changed preset file of a folder library. It reads and sets the library's private state, so call `library.save()` or `library.save_as()` instead of calling this directly. **Raises** `ValidationError` unless exactly one preset changed and none were removed; `ConflictError` for disk changes or a file name collision; `PresetError` for I/O errors before publication; `DurabilityError` after.

### `export_directory`

```python
export_directory(library: Any, destination: str | os.PathLike[str]) -> None
```

Write every preset of `library` (any mode) to a **new** folder library at `destination`. The source is never changed.

1. Refuse an existing `destination` (`ConflictError`).
2. Write all files into a temporary folder beside `destination`, with `fsync`.
3. Read them back and compare with the source tables (`ValidationError` on mismatch).
4. Refuse if `destination` appeared, or the source changed on disk meanwhile (`ConflictError`).
5. Rename the temporary folder to `destination`.

Switch your configuration to the new folder only after it returns.

<!-- offline-check -->
```python
import tempfile
from pathlib import Path
from td_tools import PresetLibrary
from td_tools.presets.directory import export_directory, preset_path

record = {"owner": ".", "parameter": "Gain", "style": "Float", "mode": "CONSTANT",
          "constant": 0.5, "expression": "", "bind": ""}
with tempfile.TemporaryDirectory() as folder:
    old = PresetLibrary(Path(folder) / "legacy.json")
    old.save_as("Soft", "drum", [record], {})
    export_directory(old, Path(folder) / "presets")
    new = PresetLibrary(Path(folder) / "presets")              # folder mode
    print(new.catalog() == old.catalog())                      # True
    print(sorted(p.relative_to(folder).as_posix() for p in Path(folder).rglob("*.json")))
    # ['legacy.json', 'presets/drumunits/Soft.json']
    print(preset_path(Path("presets"), ["id", "fx", "a/b", "1"]).as_posix())   # presets/fx/a%2Fb.json
```

## TD/offline boundary

Nothing here touches TouchDesigner. Everything runs offline. Inside TouchDesigner it runs as ordinary Python in the extension's thread.

## Related

- [API-PresetMixin](API-PresetMixin)
- [API-Preset-Adapters](API-Preset-Adapters)
