# VS Code Setup

Set up VS Code so Pylance can complete three things:

1. the TouchDesigner API (`op`, `me`, `parent`, `COMP`, `Par`, ...),
2. the td-tools API (`BaseEXT`, `ParTemplate`, ...),
3. your extension, including the `evalX`/`parX` properties BaseEXT creates.

Use the **VS Code Setup** checkbox on ConfigLoader. The setup adds the directory containing TDI to the analysis paths when it can locate it beside the TD interpreter.

On this page:

- [Requirements](#requirements)
- [Turn on VS Code Setup](#turn-on-vs-code-setup)
- [Check that it works](#check-that-it-works)
- [Completion inside the extension class](#completion-inside-the-extension-class)
- [Keeping it current](#keeping-it-current)
- [Troubleshooting](#troubleshooting)
- [Manual setup](#manual-setup)
- [Platform notes](#platform-notes)
- [Background and credits](#background-and-credits)

## Requirements

- VS Code with the Microsoft **Python** and **Pylance** extensions.
- A TouchDesigner build that ships the TDI library. Derivative documents TDI
  from build **2025.30000**. td-tools stub output was checked live on
  2025.32820 and 2025.33550. Confirm on your build.
- td-tools installed for the project ([Installation](Installation)).
- A `ConfigLoaderEXT` extension on a COMP ([API-Config](API-Config)). Its
  `config.yaml` can be empty; the editor setup does not read it.

## Turn on VS Code Setup

`ConfigLoaderEXT` adds a **VS Code** parameter page. Nothing is written until
you opt in.

| Parameter | What it does |
|---|---|
| **VS Code Setup** (`Vscodesetup`) | Off by default. On: write and keep up to date the project workspace, `typings/` and extension stubs. |
| **Refresh VS Code Setup** (`Vscoderefresh`) | Run the setup again now, for example after adding custom parameters. Does nothing while the checkbox is off. |
| **VS Code Status** (`Vscodestatus`) | Read-only result of the last run, with the number of notes. The full report is in the Textport and in the COMP's storage key `vscode_setup`. |

1. Tick **VS Code Setup**.
2. Read **VS Code Status**. `updated` or `up to date` means the files are in
   place; `needs attention` means a prerequisite is missing. Run
   `op('config').SetupVSCode()` in the Textport (use your COMP's path) to print the
   report with every problem and manual step.
3. Open `<project folder>/<project folder name>.code-workspace` in VS Code
   (File > Open Workspace from File) and trust the folder.

What the checkbox does, in order:

| Step | Result |
|---|---|
| Interpreter | Sets `python.defaultInterpreterPath` to TD's `app.pythonExecutable`. |
| TD build and TDI | Notes a build older than 2025.30000 and a TDI library it cannot find beside the interpreter (a best-effort check, reported as a note). |
| Analysis paths | Adds the folder `td_tools` is imported from (the checkout's `src` for an editable install) unless TD's own Python already sees it, and `<project>/.venv`'s `site-packages` when that folder exists. Entries already present are not repeated. |
| Typings | Creates `typings/__builtins__.pyi` beginning with `from tdi import *`, and sets `python.analysis.stubPath` to `typings/` if it is unset. |
| Extension stubs | For every BaseEXT extension on the loader's parent COMP or below, writes `typings/custom_typings/td_tools/<Class>.pyi` (the same output as `enable_stubs=True`, without changing the extension). Classes inside td_tools itself are skipped. |

When each thing happens:

| Event | Effect |
|---|---|
| Tick the checkbox | Runs the setup. |
| `Reload()`, the **Refresh** pulse, or a reinit of the loader | Runs the setup again, only while the checkbox is on. Unchanged files are not rewritten. |
| Untick the checkbox | Stops refreshing. The workspace, `typings/` and stubs stay on disk; delete them yourself if you want them gone. |

What it never does:

- install packages or download typings,
- change VS Code's global (user) settings,
- edit your extension source (see
  [Completion inside the extension class](#completion-inside-the-extension-class)),
- replace a different `python.analysis.stubPath`, or rewrite a workspace file
  that holds comments or trailing commas (VS Code allows them; td-tools needs
  strict JSON). It reports the conflict and the exact manual change instead,
- remove your other settings, folders, launch or task entries, or reorder
  existing `extraPaths`.

Projects that already use `ConfigLoaderEXT` keep working. Upgrading adds the
`VS Code` page (checkbox off) and BaseEXT's generated callback package inside
the loader COMP, which the checkbox needs to react to clicks. To leave a
project exactly as it was, construct the extension with
`vscode_controls=False`:

```python
from td_tools.config import ConfigLoaderEXT

class ProjectConfigExt(ConfigLoaderEXT):
    def __init__(self, ownerComp):
        super().__init__(ownerComp, vscode_controls=False)
```

## Check that it works

In a file in the project, with the workspace open and TD's interpreter selected
in the status bar (if not, run **Python: Select Interpreter**;
`python.defaultInterpreterPath` is only a default, and an interpreter you chose
earlier can take priority):

| Layer | Try | Expect |
|---|---|---|
| TD API | type `me.` or `op('x').par.` | TD members listed |
| td-tools | hover `BaseEXT` or `ParTemplate` | signature and docstring |
| Generated extension stub | in a separate file, use a parameter typed as your extension class, then type `extension.evalSp` | `evalSpeed: float` (for a Float parameter `Speed`) |

## Completion inside the extension class

Generated stubs help **other** files that use your extension class. In the file
that defines the class, the class statement you wrote takes precedence over the
generated class in `custom_typings`, and Pylance does not see properties BaseEXT
creates at runtime. To complete `self.evalSpeed` while writing the class, add
explicit annotations. Under Python annotation semantics they do not assign
values or replace BaseEXT's runtime properties:

```python
from __future__ import annotations
from typing import TYPE_CHECKING
from td_tools import BaseEXT

if TYPE_CHECKING:
    from tdi import Par, ParGroup

class SpeedExt(BaseEXT):
    evalSpeed: float          # Float parameter Speed
    parSpeed: Par
    evalGroupColor: list[float]   # RGB group Color
    parGroupColor: ParGroup

    def __init__(self, ownerComp):
        super().__init__(ownerComp, par_callback_on=True)

    def onParSpeed(self, value):
        debug(self.evalSpeed)
```

The owner must have `Speed` and `Color` parameters before initialization.
The generated stub file types a group as
`list[Any]`; the annotations the setup suggests use the member type
(`list[float]` for RGB).

The report lists missing declarations and imports for each class. It leaves your extension source untouched. Paste the declarations into your class or
produce the edited text yourself and review the diff:

```python
from td_tools import stubs

# source_text: the extension DAT's text; extension: the live instance.
attributes = stubs.annotation_attributes(extension)
plan = stubs.plan_class_annotations(source_text, "SpeedExt", attributes)
print(plan.lines, plan.imports)
new_text = stubs.annotate_class_source(source_text, "SpeedExt", attributes)
```

`annotate_class_source` only returns text; it never writes a file. It needs a
class whose body is not on the `class` line, and you still add the imports from
the plan. Add annotations for new parameters as you create them; the report
lists whatever is still missing.

## Keeping it current

| Event | Do this |
|---|---|
| You add, rename or delete custom parameters | Pulse **Refresh VS Code Setup**, or call `UpdateStubs()` or reinit the extension. `HandleCustomParsChanged()` does not regenerate stubs. |
| You upgrade td-tools | Pulse **Refresh**, or reinit extensions with `enable_stubs=True`. |
| You upgrade TouchDesigner | Pulse **Refresh**: the interpreter setting follows `app.pythonExecutable`. If TD's Python minor version changed, rebuild the side environment with tdPyEnvManager. TDI updates with TD; `typings/__builtins__.pyi` needs no edits. |
| You move the project folder | Pulse **Refresh**. If `stubPath` now points at the old folder, td-tools reports it and leaves it; remove the old value first. |
| A teammate opens the project | The workspace file contains absolute, machine-specific paths. Each machine ticks the checkbox itself (or does not commit the workspace file). |

## Troubleshooting

`VS Code Status` shows a summary; run `SetupVSCode()` on the loader for the
full report.

| Symptom | Check |
|---|---|
| `needs attention` | The report names the problem. The usual causes are below. |
| `VS Code Setup failed: ... no project folder` | The project is unsaved or has no folder. Save it, then pulse **Refresh**. |
| `Workspace not updated: ... is not strict JSON` | Remove comments and trailing commas from the workspace file, or edit it by hand. |
| `Workspace not updated: python.analysis.stubPath is already set to ...` | Another tool set a different stub folder. Decide which you want; td-tools will not replace it. |
| `Could not confirm TDI` | A best-effort check beside the interpreter. If TD names (`op`, `me`) complete, ignore it. Otherwise confirm your TD build ships TDI (2025.30000+) and that the selected interpreter is TD's. |
| `TD build ... is older than 30000` | TDI is documented from 2025.30000. Upgrade, or expect TD names not to complete. |
| `import td_tools` unresolved | The folder `td_tools` is installed in is not on the analysis path. Add its `site-packages` (or the checkout's `src`) to `python.analysis.extraPaths` and pulse **Refresh**. |
| TD names unresolved (`op`, `me`) | The selected interpreter is not TD's, or your TD build has no TDI. |
| `self.evalX` missing in the defining class | Add [class annotations](#completion-inside-the-extension-class). Refreshing stubs does not add declarations to that class. |
| `evalX` missing in a typed consumer | Stubs out of date. Pulse **Refresh** and check `typings/custom_typings/td_tools/<Class>.pyi`. |
| Old types after a TD upgrade | Interpreter path still points at the old TD. Pulse **Refresh**. |
| No stub for an extension | The setup searches the loader's parent COMP and below. Move the loader up, or call `devtools.setup_vscode(extensions=[...])` with the instances. |

## Manual setup

Use these steps when you do not want a ConfigLoader, with an older td-tools, or
to see exactly what the checkbox does. Everything above uses the same pieces.

**1. Find TD's Python.** In the TD Textport run `app.pythonExecutable` and copy
the printed path. Use the value from **your** install; paths differ by platform,
build and install choice. Derivative's
[TDI Library](https://derivative.ca/UserGuide/TDI_Library) page says to select
this interpreter so Pylance finds TD's type stubs.

**2. Make td-tools importable.** If you use tdPyEnvManager, td-tools is in the
project's side environment, not in TD's own Python, and Pylance does not know
about it unless you add that environment's `site-packages` as an extra analysis
path. Derivative's
[tdPyEnvManager](https://derivative.ca/UserGuide/Palette:tdPyEnvManager) page
shows the same idea. Typical paths for a venv named `.venv` in the project:

| Platform | Path |
|---|---|
| macOS | `<project>/.venv/lib/python3.11/site-packages` |
| Windows | `<project>\.venv\Lib\site-packages` |

Check the real folder name on disk (the Python version part can differ). For an
editable checkout, add the checkout's `src` folder if Pylance does not resolve
`td_tools` through the editable install.

**3. Generate extension stubs.** Pass `enable_stubs=True` to `BaseEXT`:

```python
super().__init__(ownerComp, par_callback_on=True, enable_stubs=True)
```

Reinitialize the extension. Details: [API-Typing-Stubs](API-Typing-Stubs).

**4. Write the workspace file.** With td-tools (current source), inside TD:

```python
from td_tools import devtools
report = devtools.setup_vscode(
    scope=op('config').parent(),   # COMP whose extensions get stubs (your loader's parent)
    dry_run=True,
)
print(report.summary())      # review, then call again without dry_run
```

or the lower-level, workspace-only call:

```python
r = devtools.write_workspace(project.folder, dry_run=True)
print(r.diff)
```

or from a terminal:

```sh
python -m td_tools.devtools /path/to/MyShow \
    --python "<value of app.pythonExecutable>" \
    --extra-path /path/to/MyShow/.venv/lib/python3.11/site-packages \
    --dry-run
```

Review the diff, then run again without `--dry-run`. The default output file is
`<project>/<project folder name>.code-workspace`. Reference:
[API-Devtools](API-Devtools).

**By hand (any version).** Create `MyShow.code-workspace` in the project folder:

```json
{
	"folders": [{ "path": "." }],
	"settings": {
		"python.defaultInterpreterPath": "<value of app.pythonExecutable>",
		"python.analysis.stubPath": "<absolute path to MyShow>/typings",
		"python.analysis.extraPaths": [
			"<absolute path to MyShow>/.venv/lib/python3.11/site-packages"
		]
	}
}
```

`typings/__builtins__.pyi` must exist and start with `from tdi import *`, or
Pylance reports the stub path as missing; generating a stub (step 3) creates it.

## Platform notes

| Platform | Status |
|---|---|
| macOS | Use the interpreter from the TouchDesigner build that runs the project. |
| Windows | **Untested.** td-tools code handles Windows paths (drive letters, case-insensitive comparison, `Lib\site-packages`), but no Windows run has been done. |

## Background and credits

- Derivative: [TDI Library](https://derivative.ca/UserGuide/TDI_Library)
  (TD's editor type stubs, TD 2025.30000+, select TD's interpreter via
  `app.pythonExecutable`) and
  [tdPyEnvManager](https://derivative.ca/UserGuide/Palette:tdPyEnvManager)
  (side environments plus analysis paths).
- FunctionStore [VSCodeTools](https://functionstore.tools/docs/fns-vscodetools/)
  inspired the workspace creation and stub deployment steps. td-tools does not
  take over DAT sync or externalization the way VSCodeTools does; that stays
  with Embody or your own workflow.
- The stub generator ports FunctionStore QuickExt's typings mechanism, which
  wraps Stubser by AlphaMoonbase.berlin.
- The config concept (one file, a `default` section and one section per mode)
  comes from Volvox Labs ([video](https://www.youtube.com/watch?v=k_1iM8GEbvk));
  see [Attribution](Attribution).
