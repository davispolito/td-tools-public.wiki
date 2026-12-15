# API: Config (`td_tools.config`)

`td_tools.config` reads one hand-written project file, `config.yaml`, and applies it to TouchDesigner. It has two parts:

- **Config (this page):** read and apply `config.yaml`. `load_yaml_config`, `apply_config`, `project_config`, and the `ConfigLoaderEXT` extension.
- **State ([API-Config-State](API-Config-State)):** a second file, `config.state.yaml`, that td-tools writes for you. Preset identities live there.

td-tools never writes `config.yaml`.

The idea of one config file with a `default` section and one section per mode, picked by a mode variable, comes from Volvox Labs ([video](https://www.youtube.com/watch?v=k_1iM8GEbvk)). See [Attribution](Attribution).

Source: [`src/td_tools/config.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/config.py)

## Requirements and imports

- Reading YAML needs PyYAML. Install the `config` extra: `td-tools[config]` (`pyyaml>=6.0`). In a TouchDesigner project, declare it in the project's requirements and let [tdPyEnvManager](https://docs.derivative.ca/Palette:tdPyEnvManager) install it. See [Installation](Installation).
- Importing `td_tools.config` works without PyYAML. Calls that read YAML fail later (see each function).
- Importing does not need TouchDesigner. Outside TouchDesigner, the module uses `td_tools.td_mock` for `op`, `project`, `ui`, `run` and `debug`.

```python
from td_tools import ConfigLoaderEXT          # the only config name exported by td_tools
from td_tools.config import load_yaml_config, apply_config, project_config
```

## Terms

- **Mode:** the name of the active section, for example `dev` or `release`. It comes from `vars.mode` at the top of `config.yaml`.
- **`${VAR}` substitution:** any string `${NAME}` is replaced by the environment variable `NAME`. An unknown name stays as the literal text `${NAME}`.
- **Deep merge:** nested mappings combine key by key. The mode section wins. Lists and scalars are replaced, not combined.
- **Parameter (Par):** a TouchDesigner operator parameter, a [`Par`](https://docs.derivative.ca/Par_Class) object. `par.val` is its constant value. `par.eval()` is its current value in any mode.

## The `config.yaml` layout

```yaml
vars:
  mode: ${MODE}        # picks the active section; usually an environment variable

default:               # always used
  td:
    project: {}        # attributes set on TouchDesigner's project object
    ui: {}             # attributes set on TouchDesigner's ui object
  vars:                # values stored on the root operator with store()
    RESX: 1280
  ops:                 # parameter values for named operators
    output:            # key is passed unchanged to the op resolver (see apply_config)
      par:
        Scale: {val: 1}
  presets:
    library: presets   # optional; read by PresetMixin, never by apply_config

dev:                   # merged over default when the mode is "dev"
  vars:
    RESX: 1920
  ops:
    output:
      par:
        Scale: {val: 2}

release: {}            # every other top-level key is a mode section
```

Notes:

- The top-level `vars:` block only selects the mode. It is not part of the merged result. Put values you want stored in `default.vars` or `<mode>.vars`.
- `presets.library` inside `default` or a mode section sets the preset library for owners whose `Presetlibrary` parameter is empty. See [API-PresetMixin](API-PresetMixin#library-path).

## Mode resolution: three readers, three answers

The functions below resolve the mode differently when `MODE` is empty or unset. This is the current behavior.

| `vars.mode` after substitution | `load_yaml_config(...)["_mode"]` and `ConfigLoaderEXT.Mode` | `current_mode()`, `project_config()`, `ConfigLoaderEXT.CurrentMode()` |
|---|---|---|
| `dev` | `"dev"` | `"dev"` |
| empty string or spaces | `""` (only `default` is used) | `"default"` |
| still `${MODE}` (variable unset) | the literal `"${MODE}"`; no section matches, so only `default` is used | `"default"` |
| `live-${STAGE}` with `STAGE` unset | `"live-${STAGE}"` | `"default"` |
| no `vars.mode` | `""` | `"default"` |

The merged values are the same in all these cases: `default` only. Only the reported mode name differs. The state file and the preset library always use the `current_mode()` answer. See [API-Config-State](API-Config-State#mode-resolution).

---

## `load_yaml_config`

```python
load_yaml_config(path: str | Path, *, env: dict[str, str] | None = None) -> dict[str, Any]
```

Read `config.yaml` and return the merged config for the active mode.

Steps:

1. Read the file as UTF-8 and parse it with `yaml.safe_load`. An empty file is `{}`.
2. Replace `${VAR}` in every string, using `os.environ` with `env` layered on top.
3. Read `vars.mode`. If it is not empty, deep-merge `<mode>` over `default`. Otherwise use `default` alone.
4. Add the key `"_mode"` with the mode string from step 3.

**Arguments**

- `path`: path of the YAML file. A relative path resolves from the Python process's working directory.
- `env`: extra variables for substitution. They override `os.environ`. `os.environ` is not changed.

**Returns** a new `dict`. It contains the merged keys plus `"_mode"`.

**Raises**

- `ImportError` when PyYAML is not installed.
- `FileNotFoundError` (or another `OSError`) when the file cannot be read.
- `yaml.YAMLError` when the file is not valid YAML.
- Ordinary Python errors for other bad shapes. For example, a top-level list raises `AttributeError`.

**Side effects:** none. It only reads the file.

**TD/offline:** works in both. It does not touch TouchDesigner.

**Traced:** yes, as `config.load_yaml_config`.

<!-- offline-check -->
```python
import os, tempfile
from pathlib import Path
from td_tools.config import load_yaml_config

TEXT = "vars:\n  mode: ${MODE}\ndefault:\n  vars: {RESX: 1280}\ndev:\n  vars: {RESX: 1920}\n"
os.environ.pop("MODE", None)
with tempfile.TemporaryDirectory() as folder:
    path = Path(folder) / "config.yaml"
    path.write_text(TEXT, encoding="utf-8")
    print(load_yaml_config(path, env={"MODE": "dev"}))  # {'vars': {'RESX': 1920}, '_mode': 'dev'}
    print(load_yaml_config(path, env={"MODE": ""}))     # {'vars': {'RESX': 1280}, '_mode': ''}
    print(load_yaml_config(path))                       # {'vars': {'RESX': 1280}, '_mode': '${MODE}'}
```

---

## `apply_config`

```python
apply_config(config: dict[str, Any], *, op_fn: Any = None, project: Any = None, ui: Any = None) -> None
```

Apply a merged config to the runtime. It handles three sections, in this order:

1. **`td`**: for each key in `td.project`, `setattr(project, key, value)`. Same for `td.ui` on `ui`. Any error from one attribute is ignored silently.
2. **`vars`**: `op_fn("/")` gives the root operator. Each key/value pair is stored on it with `root.store(key, value)`. If the root is `None`, this section is skipped.
3. **`ops`**: for each key, `op_fn(key)` finds the operator. A missing operator is skipped. For each entry under `par`:
   - A missing parameter is skipped.
   - `{val: x}` assigns `par.val = x`. This switches the parameter to constant mode and removes any expression (see [`Par.val`](https://docs.derivative.ca/Par_Class)).
   - `{expr: "..."}` assigns `par.expr`. TouchDesigner also switches the parameter to expression mode (see [`Par.expr`](https://docs.derivative.ca/Par_Class)).
   - With both keys, `val` is assigned first, then `expr`.
   - A plain value (`Scale: 2`) is the same as `{val: 2}`.

**Arguments**

- `config`: a merged dict, usually from `load_yaml_config`.
- `op_fn`: a callable that maps a key string to an operator or `None`. Default: TouchDesigner's `op`, or `td_mock.op` outside TouchDesigner.
- `project`, `ui`: the objects that receive `td.project` and `td.ui`. Default: TouchDesigner's `project` and `ui`, or the `td_mock` versions.

**Operator keys.** The `ops:` key is passed unchanged to `op_fn`. The default `op` is TouchDesigner's global [`op()`](https://docs.derivative.ca/Td_Module). td-tools does not choose a starting operator for it, so a relative key may not resolve where you expect. Prefer relative keys with your own resolver, as in the example: `op_fn=lambda key: owner if key == "/" else owner.op(key)`. Do not write absolute operator paths into `config.yaml`; they break when the network is renamed or moved.

**Returns** `None`.

**Raises:** errors from `op_fn`, `store`, or parameter assignment are not caught. An `ops` entry that is not a mapping raises `AttributeError`.

**Side effects:** changes project/ui attributes, root storage (each `store()` can trigger recooks) and parameter values.

**TD/offline:** works offline with `td_mock` objects or your own stand-ins. In TouchDesigner it acts on real operators, so results depend on your network.

**Traced:** yes, as `config.apply_config`.

<!-- offline-check -->
```python
from td_tools import td_mock, ParTemplate
from td_tools.config import apply_config

owner = td_mock.COMP("project1")
output = owner.create("baseCOMP", "output")
ParTemplate("Scale", par_type="Float", default=0.0,
            help="Output scale factor. 1 is native size.").createPar(output.appendCustomPage("Config"))

config = {"vars": {"RESX": 1920}, "ops": {"output": {"par": {"Scale": {"val": 2}}}}}
apply_config(config,
             op_fn=lambda key: owner if key == "/" else owner.op(key),
             project=object(), ui=object())
print(output.par.Scale.eval())                       # 2
print(owner.fetch("RESX", None, search=False))       # 1920
```

---

## `project_config`

```python
project_config() -> dict[str, Any]
```

Return `config.yaml` merged for the active mode, without a config COMP and without applying anything.

- The file is `project.folder/config.yaml`. In TouchDesigner, `project.folder` is the folder of the `.toe`. Offline it is `td_mock.project.folder`.
- `${VAR}` uses `os.environ` only. There is no `env` argument.
- The mode is `current_mode()`. When it is `"default"`, only the `default` section is used.
- The result has no `"_mode"` key.
- Reads are cached by the file's inode, modification time and size. Substitution runs on every call, so a changed environment variable is seen at once.

**Returns** a deep copy. It is `{}` when there is no project folder, no `config.yaml`, or the file is not a mapping.

**Raises** `ConfigStateError` when `config.yaml` exists but cannot be read, is not valid YAML, or PyYAML is missing.

**Side effects:** none.

**TD/offline:** both. Offline, set `td_mock.project.folder` first.

**Traced:** yes, as `config.project_config`.

<!-- offline-check -->
```python
import os, tempfile
from pathlib import Path
from td_tools import td_mock
from td_tools.config import project_config, current_mode

TEXT = "vars:\n  mode: ${MODE}\ndefault:\n  vars: {RESX: 1280}\ndev:\n  vars: {RESX: 1920}\n"
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    Path(folder, "config.yaml").write_text(TEXT, encoding="utf-8")
    os.environ["MODE"] = "dev"
    print(current_mode(), project_config())   # dev {'vars': {'RESX': 1920}}
    os.environ.pop("MODE")
    print(current_mode(), project_config())   # default {'vars': {'RESX': 1280}}
```

---

## `ConfigLoaderEXT`

```python
class ConfigLoaderEXT(BaseEXT):
    def __init__(
        self,
        ownerComp,
        config_path: str | Path | None = None,
        *,
        vscode_controls: bool = True,
    ) -> None
```

A [BaseEXT](API-BaseEXT) [extension](https://docs.derivative.ca/Extensions) that loads `config.yaml`, applies it, and keeps the result in the owner's [storage](https://docs.derivative.ca/OP_Class). It also exposes the state functions as extension methods and, unless you turn them off, an opt-in **VS Code** page that prepares editor completion (see [VS Code Setup controls](#vs-code-setup-controls)).



Use it as the extension class of a COMP, or subclass it:

```python
# TD, extension: Extension DAT inside the config COMP.
from td_tools import ConfigLoaderEXT

class ProjectConfigEXT(ConfigLoaderEXT):
    pass
```

### Constructor

- `ownerComp`: the COMP that owns the extension.
- `config_path`: the YAML file. `None` means `project.folder/config.yaml`, found when `Reload()` runs. A relative path resolves from the process working directory, not from the project folder.
- `vscode_controls` (keyword-only, default `True`): create the `VS Code` custom page and its three parameters, and let BaseEXT generate parameter-callback DATs for it. `False` keeps the COMP exactly as it was before this feature: no page, no callback DATs. See [VS Code Setup controls](#vs-code-setup-controls).

What `__init__` does:

1. Sets `ownerComp`, the config path, an empty config, and the `vscode_controls` choice.
2. With `vscode_controls=True`, creates the `VS Code` page if missing (parameters that already exist are left alone).
3. Initializes BaseEXT without activating watchers while TouchDesigner is constructing the extension.
4. Schedules `postInit()` one frame later with `run(...)`.

It does not load the file itself.

**Traced:** yes, as `ConfigLoaderEXT.__init__`.

### `onInitTD()`

```python
onInitTD(self) -> None
```

TouchDesigner calls this after the extension starts (see [Extensions](https://docs.derivative.ca/Extensions)). It schedules `postInit()` five frames later. Together with the constructor, `postInit()` therefore runs twice after a normal start, at about frame 1 and frame 5. Both runs are complete reloads. **Traced:** yes.

### `postInit()`

```python
postInit(self) -> None
```

Initializes BaseEXT again and runs `Reload()`. With `vscode_controls=True`, this step enables package callbacks inside the loader and excludes the read-only status parameter. It is safe to call more than once. **Traced:** yes.

### `Reload()`

```python
Reload(self) -> None
```

Load the file and apply it.

1. Find the path: `config_path`, or `project.folder/config.yaml` inside TouchDesigner. Outside TouchDesigner with no `config_path`, it prints a `debug` message and returns.
2. `load_yaml_config(path)`. On `ImportError` (no PyYAML) or `FileNotFoundError`, it prints a `debug` message and returns. The stored config is not changed.
3. `apply_config(config)` with TouchDesigner's own `op`, `project` and `ui`. Read the operator-key note under [apply_config](#apply_config).
4. `ownerComp.store("config", config)`.
5. Clears the cached reads of `config.yaml` and the state file, so a changed mode is seen by the next state read.
6. If the `Vscodesetup` toggle exists and is on, runs [`SetupVSCode()`](#setupvscode). This step runs even when step 1 or 2 returned early, because the early returns end only the config load, not `Reload()`.

**Raises:** other errors, such as invalid YAML or errors from `apply_config`, are not caught.

**Side effects:** everything `apply_config` does, plus one `store()` on the owner. With the VS Code toggle on, also what `SetupVSCode` does.

**Traced:** yes.

There is no `onParReload` handler. To reload from a pulse parameter, wire the pulse yourself, for example with a [Parameter Execute DAT](https://docs.derivative.ca/Parameter_Execute_DAT) that calls `Reload()`. The generated callbacks described below handle only the `VS Code` page parameters.

### VS Code Setup controls

Unless `vscode_controls=False`, the constructor adds a custom page named `VS Code` (class attribute `VSCODE_PAGE`) with three parameters. Each has help text, and the status is read-only.

| Parameter | Style | Default | Meaning |
|---|---|---|---|
| `Vscodesetup` | Toggle | `0` | Opt in. While off, nothing is generated or written. |
| `Vscoderefresh` | Pulse | | Run the setup again now, for example after adding custom parameters. Does nothing while `Vscodesetup` is off. |
| `Vscodestatus` | Str, read-only | empty | Result of the last run, including how many notes remain. |

The toggle is off by default, so a project that never touches it never gets a workspace, `typings/` or stubs. Turning it off stops refreshing. It leaves existing files where they are: td-tools never deletes the workspace, `typings/` or stubs, never edits extension source, and never installs packages.

Which actions run the setup:

| Action | Result |
|---|---|
| Toggle turned on | `SetupVSCode()` runs once. |
| Toggle turned off | Nothing is written. `Vscodestatus` says the setup is off and files were left in place. |
| `Vscoderefresh` pulsed, toggle on | `SetupVSCode()` runs. |
| `Vscoderefresh` pulsed, toggle off, or `vscode_controls=False` | Nothing happens. |
| `Reload()` or a reinit (`postInit()`) with the toggle on | `SetupVSCode()` runs after the config load. |

The setup is idempotent: files whose content would not change are not rewritten.

Because the page's parameter callbacks come from BaseEXT's generated callback package, the COMP gains a `tdtools_callbacks` package when `vscode_controls=True`. This is the one visible change to a project that upgrades.

### `onParVscodesetup`

```python
onParVscodesetup(self, val) -> None
```

Callback for the `Vscodesetup` toggle. BaseEXT's generated callback calls it with the new value. A true `val` runs [`SetupVSCode()`](#setupvscode). A false `val` only updates `Vscodestatus` with `VS Code Setup is off; existing workspace, typings and stubs were left in place.` It is public so you can call it from your own Parameter Execute DAT, but it is meant for the generated callback. **Traced:** yes.

### `onParVscoderefresh`

```python
onParVscoderefresh(self) -> None
```

Callback for the `Vscoderefresh` pulse. Runs `SetupVSCode()` only when `vscode_controls` is on and the `Vscodesetup` toggle's `eval()` is true. Otherwise it returns without doing anything. **Traced:** yes.

### `SetupVSCode`

```python
SetupVSCode(self, *, dry_run: bool = False) -> SetupReport | None
```

Run the VS Code setup now, **whatever the toggle says**. Use it from a script or the Textport when you want an explicit run or a preview, and the toggle for the standing behavior.

It calls [`td_tools.devtools.setup_vscode`](API-Devtools#setup_vscode) with:

- `project_folder`: the project folder (`project.folder` in TD, `td_mock.project.folder` offline);
- `scope`: `ownerComp.parent()`, so every BaseEXT extension stored at or below the parent of this COMP is stubbed. Classes defined inside `td_tools` (such as `ConfigLoaderEXT` used directly) are skipped, but a subclass you define in your own extension DAT, like `ProjectConfigEXT` above, is stubbed like any other. See [`setup_vscode`](API-Devtools#setup_vscode);
- `dry_run`: as given.

On success it stores `report.summary()` on the owner under the storage key `vscode_setup`, prints it with `debug()`, sets `Vscodestatus`, and returns the [`SetupReport`](API-Devtools#setupreport). `Vscodestatus` reads like `updated`, `up to date`, `needs attention`, or (for a dry run) `Preview: would update`, followed by `; N note(s), see Textport or storage 'vscode_setup'` when there are problems or manual steps. `needs attention` means `report.ok` is false, usually because TD's interpreter is unknown.

Returns `None` when the setup could not start. Any exception from `setup_vscode` (for example no project folder, or an unreadable project) is caught, the status becomes `VS Code Setup failed: <ExceptionType>: <message>`, and nothing is stored. `SetupVSCode` itself does not raise for those cases.

With `vscode_controls=False` there is no `Vscodestatus` parameter, so the status text goes to `debug()` instead. The method still works.

**Side effects:** writes `<project>.code-workspace`, `typings/` and extension stubs unless `dry_run=True`; one `store()` on success. It never edits extension source.

**Limits:** workspace conflicts are not errors here. A different `stubPath`, a JSONC workspace file or a symbolic link is reported inside `report.problems` and `report.manual_steps`, and the file is left untouched. Read `report.problems` and `report.manual_steps` (or the stored summary) after a run.

**Traced:** yes, as `ConfigLoaderEXT.SetupVSCode`.

Example (TD Textport), preview first and then run for real:

```python
ext = op('config').ext.ConfigLoaderEXT      # use your own COMP name and extension class
preview = ext.SetupVSCode(dry_run=True)
print(preview.summary() if preview else op('config').par.Vscodestatus.eval())
report = ext.SetupVSCode()
print(report.ok, report.changed)
for step in report.manual_steps:
    print(step)
```

Then open the `.code-workspace` file in VS Code. The remaining manual steps are listed in `report.manual_steps`. See [VS-Code-Setup](VS-Code-Setup) for the editor side.

### State methods

These call the module functions directly. They work the same with or without this COMP. Full details are on [API-Config-State](API-Config-State).

| Method | Same as | Returns |
|---|---|---|
| `CurrentMode()` | `current_mode()` | `str` |
| `StatePath()` | `state_path()` | `Path \| None` |
| `GetOpState(op_or_path, key, default=None, *, mode=None)` | `get_op_state(...)` | stored value or `default` |
| `SetOpState(op_or_path, key, value, *, mode=None)` | `set_op_state(...)` | `True` when the file changed |
| `GetProjectState(key, default=None, *, mode=None)` | `get_project_state(...)` | stored value or `default` |
| `SetProjectState(key, value, *, mode=None)` | `set_project_state(...)` | `True` when the file changed |

All six are traced.

### Properties

- `Config -> dict[str, Any]`: `ownerComp.fetch("config", {}, search=False)`. It is `{}` before the first successful `Reload()`. Not traced.
- `Mode -> str`: `Config.get("_mode", "")`. This is the raw `load_yaml_config` mode. It can be `""` or the literal `"${MODE}"`. Use `CurrentMode()` for the name the state file uses. Not traced.

### Example (TD, script)

```python
# Inside the config COMP, for example in a Text DAT run by hand.
ext = parent().ext.ProjectConfigEXT
ext.Reload()
print(ext.Mode, ext.CurrentMode())    # 'dev dev' when MODE=dev
print(ext.Config.get("vars"))
```

### Offline example

<!-- offline-check -->
```python
import os, tempfile
from pathlib import Path
from td_tools import td_mock, ConfigLoaderEXT

TEXT = "vars:\n  mode: ${MODE}\ndefault:\n  vars: {RESX: 1280}\nrelease:\n  vars: {RESX: 3840}\n"
with tempfile.TemporaryDirectory() as folder:
    td_mock.project.folder = folder
    path = Path(folder, "config.yaml")
    path.write_text(TEXT, encoding="utf-8")
    os.environ["MODE"] = "release"
    ext = ConfigLoaderEXT(td_mock.COMP("config"), config_path=path)
    ext.Reload()                      # offline, run() is a no-op, so call Reload yourself
    print(ext.Mode, ext.CurrentMode(), ext.Config["vars"])   # release release {'RESX': 3840}
    os.environ.pop("MODE")
```

---

## Module constants

| Name | Value | Use |
|---|---|---|
| `CONFIG_FILENAME` | `"config.yaml"` | File read by `current_mode` and `project_config` |
| `ConfigLoaderEXT.VSCODE_PAGE` | `"VS Code"` | Name of the custom page that holds the VS Code controls |

The state constants (`STATE_FILENAME`, `DEFAULT_MODE`, `STATE_HEADER`) are on [API-Config-State](API-Config-State#constants).

## Related

- [API-Config-State](API-Config-State): mode resolution and `config.state.yaml`.
- [API-Devtools](API-Devtools#setup_vscode): `setup_vscode` and `SetupReport`, which `SetupVSCode` wraps.
- [API-Typing-Stubs](API-Typing-Stubs): the stubs and annotation text the setup produces.
- [VS-Code-Setup](VS-Code-Setup): the editor side.
- [API-PresetMixin](API-PresetMixin): uses `presets.library` and the state file.
- [API-BaseEXT](API-BaseEXT): the base class of `ConfigLoaderEXT`.
- [Attribution](Attribution)
