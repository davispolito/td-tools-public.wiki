# API: Config State (`td_tools.config` state layer)

`config.state.yaml` holds settings that td-tools **writes**. `config.yaml` holds settings you **write by hand** (see [API-Config](API-Config)). td-tools never writes `config.yaml`.

The state file has one section per mode. Each section holds project-wide settings and per-operator settings. [PresetMixin](API-PresetMixin#identity) keeps each owner's current preset here, so the identity survives `.tox` rebuilds and [storage](https://docs.derivative.ca/OP_Class) loss, and each mode remembers its own preset.

The module functions need no COMP and no start order. They find files through `project.folder`.

The config concept (a `default` section plus per-mode sections) is credited to Volvox Labs ([video](https://www.youtube.com/watch?v=k_1iM8GEbvk)). See [Attribution](Attribution).

Source: [`src/td_tools/config.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/config.py)

```python
from td_tools.config import (
    ConfigStateError, current_mode, state_path, set_state_path,
    get_op_state, set_op_state, set_op_states,
    get_project_state, set_project_state,
)
```

None of these names are exported from `td_tools` itself. `ConfigLoaderEXT` exposes them as methods ([API-Config](API-Config#state-methods)).

## File layout

```yaml
# Machine-written by td_tools.config (set_op_state / set_project_state).
# Hand-authored settings belong in config.yaml. Top-level sections are modes
# (vars.mode in config.yaml; 'default' when unset); each holds project: and ops:.
default:
  project:
    scene: intro
  ops:
    '<owner.path>':          # the operator's own .path string
      volume: 0.8
      preset: {id: 2d27f6..., revision: 3, library: presets}
dev:
  ops:
    '<owner.path>':
      preset: {id: 91ab0c..., revision: 1, library: presets}
```

- Top-level keys are mode names. Each mode section may have `project:` and `ops:`. Both are mappings.
- `ops:` keys are the operator's absolute `.path` string. Pass the operator object and td-tools builds the key. Do not type paths by hand.
- Values are plain YAML data: `None`, `bool`, `int`, `float`, `str`, lists and string-keyed mappings. Tuples are stored as lists.
- The file is rewritten as a whole, with sorted keys and the header above. Comments you add by hand are lost on the next write.
- Moving or renaming an operator changes its path. Its old entry stays in the file and the new path starts empty.

## Mode resolution

The active mode keys every read and write.

1. Read `project.folder/config.yaml`.
2. Take `vars.mode` and replace `${VAR}` from `os.environ`.
3. Strip spaces.
4. If the result is empty, or still contains any `${...}` placeholder, the mode is `"default"`.

The mode is also `"default"` when there is no project folder, no `config.yaml`, or no `vars.mode`.

This differs from `load_yaml_config`, which keeps an empty mode as `""` and an unresolved one as the literal text. See the table on [API-Config](API-Config#mode-resolution-three-readers-three-answers).

Example: with `vars.mode: ${MODE}`, launching TouchDesigner with `MODE=dev` uses the `dev` section. Launching it without `MODE` uses `default`. Each keeps its own values.

## Reads and caching

- Parsed `config.yaml` and state file contents are cached by inode, modification time and size. A changed file is read again on the next call.
- `${VAR}` substitution runs on every call, so a changed environment variable is seen at once.
- `set_state_path()` and `ConfigLoaderEXT.Reload()` clear the cache.
- Reads return deep copies. Changing a returned value does not change the file or the cache.

## Writes and their guarantees

Every write follows the same path:

1. Validate all arguments first. A bad key, path or value raises before any file is touched.
2. Create the state file's folder if needed.
3. Take the writer lock on `.<state file name>.lock` beside the file. The lock uses `fcntl.flock` on macOS/Linux and `msvcrt.locking` on Windows. It is retried for about 0.2 s (20 tries, 10 ms apart). The lock file is kept on disk on purpose.
4. Read the file again from disk inside the lock, not from the cache. Keys written by another process are kept.
5. If the file is not valid YAML or has the wrong shape, raise `ConfigStateError` and **do not overwrite it**.
6. Apply the change. If nothing changed, return `False` and write nothing.
7. Write a temporary file in the same folder, flush and `fsync` it, then read it back. If the bytes or the parsed data differ, raise and keep the old file.
8. Move it into place with `os.replace`, then `fsync` the folder (not on Windows).
9. Return `True`.

A failure before step 8 leaves the old file unchanged and removes the temporary file.

Limits:

- The lock is advisory. Other programs that edit the file must honor it.
- There is no undo. A successful write is final.

---

## `ConfigStateError`

```python
class ConfigStateError(Exception)
```

The state file or `config.yaml` cannot be resolved, read or written. Raised for: no project folder, PyYAML missing, unreadable file, invalid YAML, wrong file shape, a held lock, or a failed write. Not exported from `td_tools`. Not traced.

## `current_mode`

```python
current_mode() -> str
```

Return the active mode name, as described in [Mode resolution](#mode-resolution).

**Raises** `ConfigStateError` when `config.yaml` exists but cannot be read or parsed, or PyYAML is missing while the file exists.

**TD/offline:** both. Offline, set `td_mock.project.folder`. **Traced:** yes.

## `state_path`

```python
state_path() -> Path | None
```

Return the state file path.

- Default: `project.folder/config.state.yaml`.
- After `set_state_path(p)`: `p` if absolute; otherwise `project.folder/p`. With no project folder, a relative override resolves from the process working directory.
- `None` when there is no override and no project folder.

It does not check that PyYAML is installed or that the file exists. **Raises:** nothing of its own. **Traced:** yes.

## `set_state_path`

```python
set_state_path(path: str | os.PathLike[str] | None) -> None
```

Use another state file for this Python process. `~` is expanded. `None` restores the default. The read cache is cleared.

This is process-wide. It moves the identity of every [PresetMixin](API-PresetMixin) owner too. Use it in tests or tools, and reset it with `set_state_path(None)` when done.

**Returns** `None`. **Traced:** yes.

## `get_op_state`

```python
get_op_state(op_or_path: Any, key: str, default: Any = None, *, mode: str | None = None) -> Any
```

Return one setting stored for one operator.

- `op_or_path`: an operator (its `.path` is used) or an absolute path string.
- `key`: a nonempty string.
- `default`: returned when the key is absent. A key stored as `null` returns `None`, not `default`.
- `mode`: read another mode's section. `None` uses `current_mode()`. Surrounding spaces are stripped.

**Returns** a deep copy of the stored value, or `default`. A missing file reads as empty.

**Raises**

- `ValueError`: `op_or_path` has no absolute path, `key` is empty, or `mode` is empty or not a string.
- `ConfigStateError`: no project folder (and no absolute override), PyYAML missing, or the file is unreadable or has the wrong shape.

**Side effects:** none. **Traced:** yes.

## `set_op_state`

```python
set_op_state(op_or_path: Any, key: str, value: Any, *, mode: str | None = None) -> bool
```

Store one setting for one operator in the `ops:` section of the mode. `None` is stored as an explicit `null`. Same as `set_op_states([(op_or_path, key, value)], mode=mode)`.

**Returns** `True` when the file changed, `False` when the value was already stored.

**Raises**

- `TypeError`: `value` is not plain YAML data, or a mapping key is not a string.
- `ValueError`: bad operator, key or mode, as for `get_op_state`.
- `ConfigStateError`: see [Writes and their guarantees](#writes-and-their-guarantees).

**Side effects:** one locked file write. `config.yaml` is never written. **Traced:** yes.

## `set_op_states`

```python
set_op_states(items: Iterable[tuple[Any, str, Any]], *, mode: str | None = None) -> bool
```

Store several `(op_or_path, key, value)` settings in **one** locked write. All items go to the same mode section. Later items win over earlier ones with the same operator and key.

All items are validated before the file is touched. An empty iterable returns `False` without touching any file.

**Returns** `True` when the file changed. **Raises** as `set_op_state`. **Traced:** yes.

PresetMixin uses this to write a kit's identity and all its children's identities together.

## `get_project_state`

```python
get_project_state(key: str, default: Any = None, *, mode: str | None = None) -> Any
```

Return a project-wide setting from the `project:` section of the mode, or `default`.

**Returns** a deep copy. **Raises** `ValueError` (empty key or bad mode) and `ConfigStateError`. **Traced:** yes.

## `set_project_state`

```python
set_project_state(key: str, value: Any, *, mode: str | None = None) -> bool
```

Store a project-wide setting in the `project:` section of the mode.

**Returns** `True` when the file changed. **Raises** `TypeError`, `ValueError`, `ConfigStateError`. **Traced:** yes.

## Example

<!-- offline-check -->
```python
import os, tempfile
from td_tools import td_mock
from td_tools.config import (current_mode, state_path, get_op_state, set_op_state, set_op_states,
                             get_project_state, set_project_state, ConfigStateError)

os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder                      # in TouchDesigner, project.folder is used
    mixer = td_mock.COMP("project1").create("baseCOMP", "mixer")
    print(current_mode(), state_path().name)             # default config.state.yaml
    print(set_op_state(mixer, "volume", 0.5))            # True: file written
    print(set_op_state(mixer, "volume", 0.5))            # False: nothing changed
    print(get_op_state(mixer, "volume"), get_op_state(mixer, "missing", "fallback"))  # 0.5 fallback
    print(set_op_states([(mixer, "volume", 0.8), (mixer, "muted", False)]))           # True
    print(set_project_state("scene", "intro"), get_project_state("scene"))            # True intro
    print(get_project_state("scene", mode="dev"))        # None: another mode is separate
    try:
        set_op_state("mixer", "volume", 1)               # not an absolute path
    except ValueError as exc:
        print("ValueError:", exc)
    td_mock.project.folder = ""
    try:
        get_op_state(mixer, "volume")
    except ConfigStateError as exc:
        print("ConfigStateError:", exc)                  # no project folder to hold config.state.yaml
```

In TouchDesigner, use the same calls with real operators, for example `set_op_state(me.parent(), "volume", 0.8)`.

## Constants

| Name | Value | Use |
|---|---|---|
| `STATE_FILENAME` | `"config.state.yaml"` | Default state file name, beside `config.yaml` |
| `DEFAULT_MODE` | `"default"` | Mode used when none resolves |
| `STATE_HEADER` | three comment lines | Written at the top of every state file |
| `CONFIG_FILENAME` | `"config.yaml"` | See [API-Config](API-Config#module-constants) |

## TD/offline boundary

- In TouchDesigner, files resolve from `project.folder`.
- Offline, files resolve from `td_mock.project.folder`. `td_mock.project` has no folder until you set one. Or call `set_state_path()` with an absolute path. With an absolute override and no folder, reads and writes work and the mode is `"default"`.
- No function touches operators. Passing an operator only reads its `.path`.

## Related

- [API-Config](API-Config)
- [API-PresetMixin](API-PresetMixin#identity): preset identity in this file.
- [Attribution](Attribution)
