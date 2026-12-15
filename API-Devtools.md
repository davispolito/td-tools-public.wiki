# API: Devtools (VS Code workspace)

`td_tools.devtools` creates or updates a VS Code `.code-workspace` file for a
TouchDesigner project. The workspace tells the Python and Pylance extensions
to use TD's Python and the project's `typings/` folder. TouchDesigner's own
editor support is described in the [TDI Library](https://docs.derivative.ca/TDI_Library)
page.

Source: [`src/td_tools/devtools.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/devtools.py)

```python
from td_tools import devtools          # not re-exported from td_tools.__all__
from td_tools.devtools import write_workspace, workspace_document, WorkspaceError
from td_tools.devtools import setup_vscode, SetupReport, StubOutcome
```

Two entry points:

- [`setup_vscode`](#setup_vscode) is the one-call flow: interpreter and analysis paths, `typings/`, extension stubs, workspace file, and a report. [`ConfigLoaderEXT.SetupVSCode`](API-Config#setupvscode) and its `Vscodesetup` toggle call it.
- [`write_workspace`](#write_workspace) (and the command line) update only the workspace file.

Step-by-step editor setup: [VS-Code-Setup](VS-Code-Setup).

On this page:

- [What it owns and what it keeps](#what-it-owns-and-what-it-keeps)
- [What it never does](#what-it-never-does)
- [setup_vscode](#setup_vscode)
- [SetupReport](#setupreport)
- [StubOutcome](#stuboutcome)
- [Command line](#command-line)
- [write_workspace](#write_workspace)
- [workspace_document](#workspace_document)
- [workspace_path](#workspace_path)
- [td_python_executable](#td_python_executable)
- [main](#main)
- [WorkspaceResult](#workspaceresult)
- [WorkspaceError](#workspaceerror)
- [Constants](#constants)
- [Private helpers](#private-helpers)
- [Examples](#examples)
- [Limits](#limits)

## What it owns and what it keeps

| Workspace key | td-tools behavior |
|---|---|
| `folders` | Adds the project folder once, as a path relative to the workspace file. If an entry already points to the project (`"."`, `"./"`, an absolute path, `"../MyShow"`, ...), nothing is added. Other entries, including `uri` entries, stay in order. |
| `settings["python.defaultInterpreterPath"]` | **Owned.** Set to the interpreter you pass, or to TD's `app.pythonExecutable` when called inside TD. If neither is available, the existing value is kept. |
| `settings["python.analysis.stubPath"]` | **Owned, but never overwritten.** Set to `<project>/typings` if missing. If it already points somewhere else, td-tools refuses (`WorkspaceError`) and writes nothing. An equal path in another spelling (for example `"typings"`) is kept as written. |
| `settings["python.analysis.extraPaths"]` | Existing entries stay, in order. Each requested path is appended if no existing entry is the same path. The key is only created when you pass at least one path. |
| Everything else (`settings` keys, `extensions`, `launch`, `tasks`, ...) | Kept unchanged. |

"Same path" means equal after `~` expansion, resolving relative paths against
the project folder, `realpath`, and case folding on Windows only
(`os.path.normcase`; macOS and Linux comparisons remain case-sensitive). For `stubPath` and `extraPaths` only, a leading
bare `${workspaceFolder}` (alone, or followed by `/` or `\`) is read as the
project folder, so `"${workspaceFolder}/typings"` matches `<project>/typings`.
Expansion is only used to compare paths. Existing strings are kept exactly as
written. Named forms such as `${workspaceFolder:MyShow}` and other VS Code
variables (`${workspaceFolderBasename}`, `${userHome}`, `${env:...}`, ...) are
**not** expanded. They are compared as literal text, so a `stubPath` written
that way is reported as a conflict.

## What it never does

- It never installs packages or creates environments. It does not call `pip`,
  `uv`, or [tdPyEnvManager](https://docs.derivative.ca/Palette:tdPyEnvManager).
  TD's environment manager owns side environments.
- It never downloads typings, launches VS Code, or changes user or global
  VS Code settings.
- It never syncs, writes, or clears DATs. It does not take over
  externalization (that stays with [Embody](https://github.com/dylanroscover/Embody)
  or your own tool).
- `write_workspace`, `workspace_document` and the command line never write
  `typings/`. Stubs come from [API-Typing-Stubs](API-Typing-Stubs); only
  [`setup_vscode`](#setup_vscode) calls them for you.
- It never edits your extension source. Missing class annotations are reported
  as text for you to paste, never applied.
- It never touches files outside the project folder, except the workspace file
  when you give a `destination` elsewhere.

## setup_vscode

```python
setup_vscode(
    project_folder: str | os.PathLike[str] | None = None,
    *,
    scope: Any = None,
    extensions: Iterable[Any] = (),
    python_path: str | os.PathLike[str] | None = None,
    extra_paths: Iterable[str | os.PathLike[str]] = (),
    destination: str | os.PathLike[str] | None = None,
    dry_run: bool = False,
) -> SetupReport
```

Prepares VS Code completion for a TouchDesigner project and reports what it
did. The steps are independent, so one problem does not hide the others.

| Argument | Meaning |
|---|---|
| `project_folder` | The folder that holds the `.toe`. `None` uses TD's `project.folder`. |
| `scope` | A COMP. Every BaseEXT extension stored on it and on every COMP below it is stubbed. `None` searches nothing. |
| `extensions` | BaseEXT instances to stub in addition to those found under `scope`. Each instance is handled once. |
| `python_path` | TD's Python. `None` uses `app.pythonExecutable` inside TD. |
| `extra_paths` | Extra analysis paths, for example a tdPyEnvManager `site-packages` folder. |
| `destination` | Workspace file or existing folder, as in [`workspace_path`](#workspace_path). |
| `dry_run` | Compute and report, write nothing. |

What it does, in order:

1. **Resolve prerequisites.** The interpreter is `python_path` or TD's
   `app.pythonExecutable`. It also reads the TD build and makes a best-effort
   check that TDI (`tdi`) is importable or sits beside the interpreter.
   Analysis paths are `extra_paths`, the folder `td_tools` is imported from
   (for an editable install, the checkout's `src`; skipped when it already lies
   inside the interpreter's tree), and an existing `<project>/.venv`
   `site-packages`.
2. **Typings and stubs.** [`ensure_typings`](API-Typing-Stubs#ensure_typings)
   makes `typings/__builtins__.pyi` extend `tdi`. Then
   [`write_extension_stub`](API-Typing-Stubs#write_extension_stub) runs for each
   extension. Classes defined inside `td_tools` are skipped with the reason
   `td_tools library class`. Unchanged files are not rewritten.
3. **Workspace.** [`write_workspace`](#write_workspace) updates the
   `.code-workspace` file. A `WorkspaceError` (different `stubPath`, JSONC,
   symbolic link, ...) is caught and turned into a problem plus a manual step
   that gives the exact setting to change. The file stays untouched.
4. **Annotations.** For each stubbed extension, it computes the annotations its
   defining class still lacks ([`plan_class_annotations`](API-Typing-Stubs#plan_class_annotations))
   and lists them in `manual_steps` as optional text. Source files are never
   edited.

Problems and manual steps you may see:

| When | Problem | Manual step |
|---|---|---|
| No interpreter (not in TD, no `python_path`) | TD's interpreter is unknown | Pass `python_path` or run inside TD |
| Interpreter path does not exist | The path does not exist on this machine | Check the path; it must be TD's own Python |
| `tdi` not found beside the interpreter | TDI could not be confirmed (best effort) | none; confirm your TD build ships TDI if `op`, `me` or `parent` do not complete |
| TD build number below `30000` (`TDI_MINIMUM_BUILD`) | The build predates documented TDI | Upgrade TouchDesigner |
| Workspace conflict | `Workspace not updated: ...` | Fix the file or set the three settings by hand |
| Workspace written (not a dry run) | none | Open the workspace in VS Code and trust the folder; reload the window if Pylance misses new stubs |
| A class lacks annotations | none | Optional: paste the listed annotations and imports into the class |

**Raises** `WorkspaceError` when there is no project folder (none passed and not
in TD), when the folder does not exist, or when `extra_paths` is a single string
or path instead of a list. Problems that can be reported are reported, not
raised. `OSError` from writing `typings/` or stubs is not wrapped.

**Side effects:** unless `dry_run`, writes `typings/__builtins__.pyi`,
`typings/custom_typings/td_tools/<Class>.pyi` for each stubbed extension, and
the workspace file. Nothing else. It never installs packages, edits extension
source, edits global VS Code settings or launches an editor.

Traced as `devtools.setup_vscode`.

Example (outside TouchDesigner, with a stand-in project folder):

```python
import tempfile
from pathlib import Path
from td_tools.devtools import setup_vscode

with tempfile.TemporaryDirectory() as tmp:
    project = Path(tmp) / "MyShow"
    project.mkdir()

    report = setup_vscode(project, python_path="/path/to/td/python3", dry_run=True)
    print(report.changed, report.ok)     # True True
    print(report.problems)               # says the interpreter path does not exist on this machine
    print(report.summary())
```

`ok` is true because an interpreter value was given and the workspace could be
computed. The interpreter path does not exist here, so `problems` says so: `ok`
does not check the path. Nothing was written (dry run). Inside TouchDesigner, `setup_vscode(scope=parent())` needs no
arguments for the interpreter or the folder:

```python
from td_tools.devtools import setup_vscode

report = setup_vscode(scope=parent(), dry_run=True)   # preview
print(report.summary())
report = setup_vscode(scope=parent())                 # write
```

Run it again: a repeat run on an unchanged project reports
`already up to date`.

## SetupReport

```python
@dataclass(frozen=True)
class SetupReport:
    project: Path
    dry_run: bool
    interpreter: str | None
    td_build: str | None
    tdi_found: bool | None
    extra_paths: tuple[str, ...]
    typings_changed: bool
    stub_outcomes: tuple[StubOutcome, ...]
    workspace: WorkspaceResult | None
    problems: tuple[str, ...]
    manual_steps: tuple[str, ...]

    @property
    def ok(self) -> bool
    @property
    def changed(self) -> bool
    def summary(self) -> str
```

The result of [`setup_vscode`](#setup_vscode).

| Field | Meaning |
|---|---|
| `project` | The resolved project folder. |
| `dry_run` | The run only previewed. |
| `interpreter` | The interpreter used, or `None` when unknown. |
| `td_build` | `app.build` inside TD, otherwise `None`. |
| `tdi_found` | `True` or `False` from the best-effort TDI check. `None` when it was not made (no usable interpreter). |
| `extra_paths` | The analysis paths offered to the workspace, deduplicated. |
| `typings_changed` | `typings/__builtins__.pyi` or any stub changed (or would, for a dry run). |
| `stub_outcomes` | One [`StubOutcome`](#stuboutcome) per extension, in discovery order. |
| `workspace` | The [`WorkspaceResult`](#workspaceresult), or `None` when the workspace could not be updated. |
| `problems` | Things that were skipped or cannot be confirmed. |
| `manual_steps` | Actions left to you. |

`problems` and `manual_steps` are both empty on a repeat run with nothing to say.

**`ok`** is `True` when the workspace is up to date (or was written) **and**
the interpreter is known. It does **not** mean there are no problems: a missing
TDI confirmation or a skipped extension leaves `ok` true. Check `problems`
too.

**`changed`** is `True` when the workspace changed, `typings/` changed, or any
stub changed. For a dry run it means "would change".

**`summary()`** returns a multi-line plain-text account:

```text
VS Code Setup for <project>: changed | would change | already up to date
  workspace written | would write | unchanged: <workspace path>
  stub written | would write | unchanged: <Class> (<owner path>)
  stub skipped (<owner path>): <reason>
  problem: <text>
  manual: <text>
```

The first line says `would change` for a dry run that has something to do.
`ConfigLoaderEXT.SetupVSCode` stores this text under storage key `vscode_setup`.

## StubOutcome

```python
@dataclass(frozen=True)
class StubOutcome:
    extension: str                              # class name
    owner: str                                  # path of the owner COMP, "?" if unknown
    stub: Path | None                           # the .pyi path; None when skipped
    changed: bool
    written: bool                               # False for a dry run or when unchanged
    skipped: str                                # "" when a stub was generated; else the reason
    annotations: stubs.AnnotationPlan | None    # see API-Typing-Stubs
```

What `setup_vscode` did for one extension. It is one entry of
`SetupReport.stub_outcomes`.

- `skipped` is empty when a stub was generated. Otherwise it holds the reason:
  `td_tools library class`, or the message of the
  [`StubError`](API-Typing-Stubs#stuberror) raised for that extension (no
  project folder, source not found, source does not parse).
- `annotations` is the [`AnnotationPlan`](API-Typing-Stubs#annotationplan) for
  the defining class: what it still lacks. td-tools never applies it. It is
  `None` when the plan could not be made: the extension was skipped, the source
  was not found, did not parse, or does not define the class.

```python
for item in report.stub_outcomes:
    if item.skipped:
        print("skipped", item.extension, "-", item.skipped)
    elif item.annotations is not None and item.annotations.needed:
        print(item.extension, "can use", item.annotations.lines)
```

## Command line

```text
python -m td_tools.devtools PROJECT_FOLDER [--python PYTHON_PATH]
                            [--extra-path PATH ...] [--destination PATH] [--dry-run]
```

| Option | Meaning |
|---|---|
| `PROJECT_FOLDER` | The TD project folder (the folder that holds the `.toe`). Must exist. |
| `--python PATH` | TD's Python. Get it in the TD [Textport](https://docs.derivative.ca/Textport) with [`app.pythonExecutable`](https://docs.derivative.ca/App_Class). |
| `--extra-path PATH` | Extra analysis path. Repeat for more. Typical: the `site-packages` folder of the project's tdPyEnvManager environment. |
| `--destination PATH` | A `.code-workspace` file, or an existing folder. Default: `<PROJECT_FOLDER>/<folder name>.code-workspace`. |
| `--dry-run` | Print the diff. Do not write. |

Output and exit codes:

| Case | stdout | stderr | Exit |
|---|---|---|---|
| No change needed | `unchanged: <path>` | | 0 |
| Changed | unified diff, then `written: <path>` | | 0 |
| Dry run with changes | unified diff, then `would write: <path>` | | 0 |
| No interpreter given, not in TD | (as above) | `note: no interpreter set; pass --python with TD's app.pythonExecutable` | 0 |
| `WorkspaceError` | | `error: <message>` | 2 |
| Bad arguments | | argparse usage | 2 |

The Python running the command needs `td_tools` importable. It does not have to
be TD's Python.

## write_workspace

```python
write_workspace(
    project_folder: str | os.PathLike[str],
    *,
    destination: str | os.PathLike[str] | None = None,
    python_path: str | os.PathLike[str] | None = None,
    extra_paths: Iterable[str | os.PathLike[str]] = (),
    dry_run: bool = False,
) -> WorkspaceResult
```

Creates or updates the workspace file.

1. Finds the file with [`workspace_path`](#workspace_path).
2. If it exists, reads it as **strict JSON**.
3. Merges with [`workspace_document`](#workspace_document).
4. If the merged document equals the parsed file, returns
   `changed=False` and does not touch the file. Your formatting and the file's
   modification time stay as they are.
5. Otherwise writes tab-indented JSON with a final newline, unless `dry_run`.
   The write is atomic: a temporary file in the same folder, then
   `os.replace`. The old file's permission bits are kept (new files: `0o644`).

Raises `WorkspaceError` when:

- the project folder does not exist;
- the destination is not a `.code-workspace` path and not an existing folder;
- the destination's folder does not exist;
- the workspace path is a symbolic link, including a dangling one (checked
  even for `dry_run`). td-tools does not follow links. Neither the link nor
  its target is changed. Point `destination` at the real file instead;
- the existing file is not strict JSON (comments or trailing commas);
- the existing document has the wrong shape (see `workspace_document`);
- `stubPath` conflicts;
- `python_path` is empty or only spaces;
- `extra_paths` is a single string or path instead of a list.

In every error case the existing file is left untouched. `OSError` from the
file system is not wrapped. A read failure or invalid UTF-8 file can therefore
exit the CLI with a traceback and exit code 1 instead of a WorkspaceError and
exit code 2. The 0/2 table describes handled outcomes only.

Runtime: plain Python or TD. Traced as `devtools.write_workspace`.

## workspace_document

```python
workspace_document(
    project_folder: str | os.PathLike[str],
    *,
    destination: str | os.PathLike[str] | None = None,
    python_path: str | os.PathLike[str] | None = None,
    extra_paths: Iterable[str | os.PathLike[str]] = (),
    existing: dict[str, Any] | None = None,
) -> dict[str, Any]
```

Returns the merged document. It reads no workspace file and writes nothing.
`existing` is deep-copied and never changed. `destination` only affects the
relative `folders` path.

Merge rules are in [What it owns and what it keeps](#what-it-owns-and-what-it-keeps).

`existing` shape checks (each raises `WorkspaceError`):

- the document must be a JSON object (`dict`);
- `folders`, if present, must be a list of objects (`null` is refused);
- `settings`, if present, must be an object (`null` is refused);
- `python.analysis.extraPaths` must be a list of strings;
- `python.analysis.stubPath` must be a string.

Paths written by td-tools:

- `stubPath`: absolute, with forward slashes, after resolving symlinks in the
  project path (on macOS a temp folder may show as `/private/var/...`).
- `extraPaths` you pass: `~` expanded, cleaned by `pathlib` (no trailing
  slash, `.` parts removed), forward slashes. A relative path is compared
  against the project folder but written relative.
- `folders`: relative to the workspace file. On Windows, if the workspace and
  project are on different drives, an absolute path is used.

Traced as `devtools.workspace_document`.

## workspace_path

```python
workspace_path(project_folder: str | os.PathLike[str], *, destination: str | os.PathLike[str] | None = None) -> Path
```

| `destination` | Result |
|---|---|
| `None` | `<project>/<project folder name>.code-workspace` (project path resolved) |
| ends in `.code-workspace` | that path, made absolute (the folder is not checked here) |
| an existing folder | `<folder>/<project folder name>.code-workspace` |
| anything else | raises `WorkspaceError` |

Also raises `WorkspaceError` if the project folder does not exist. Traced as
`devtools.workspace_path`.

## td_python_executable

```python
td_python_executable() -> str | None
```

Returns `str(td.app.pythonExecutable)` inside TouchDesigner. Returns `None`
when the `td` module cannot be imported or the value is empty. It does not
guess install paths. Traced as `devtools.td_python_executable`.

## main

```python
main(argv: Sequence[str] | None = None) -> int
```

The command-line entry point. `argv=None` reads `sys.argv`. Returns `0` or `2`
as in [Command line](#command-line). argparse errors and `--help` raise
`SystemExit`. Traced as `devtools.main`.

## WorkspaceResult

```python
@dataclass(frozen=True)
class WorkspaceResult:
    path: Path      # the workspace file
    changed: bool   # merged content differs from the file (or the file is new)
    written: bool   # the file was written; always False for a dry run
    diff: str       # unified diff of the file text; "" when unchanged
```

## WorkspaceError

```python
class WorkspaceError(Exception)
```

Raised when the workspace cannot be built or written without losing data.
The message says what to fix.

## Constants

| Name | Value |
|---|---|
| `WORKSPACE_SUFFIX` | `".code-workspace"` |
| `TYPINGS_DIRNAME` | `"typings"` |
| `INTERPRETER_SETTING` | `"python.defaultInterpreterPath"` |
| `STUB_PATH_SETTING` | `"python.analysis.stubPath"` |
| `EXTRA_PATHS_SETTING` | `"python.analysis.extraPaths"` |
| `PathLike` | Type alias: `str \| os.PathLike[str]` |
| `TDI_MINIMUM_BUILD` | `30000`. TD builds below this are reported by `setup_vscode`. |
| `BASE_EXT_STORAGE_KEY` | `"td_tools_base_ext"`. Storage key `setup_vscode` reads to find BaseEXT instances. |

## Private helpers

`_require_project`, `_validated_copy`, `_normalized`,
`_expand_workspace_folder`, `_same_path`, `_folder_matches`,
`_relative_folder`, `_atomic_write`, `_td_build`, `_build_number`, `_find_tdi`,
`_td_tools_import_root`, `_resolve_extra_paths`, `_iter_extensions` and
`_stub_outcome` are internal. Do not call them.

## Examples

### Inside TouchDesigner (Textport)

```python
from td_tools import devtools

result = devtools.write_workspace(project.folder, dry_run=True)
print(result.diff)
# Review the diff, then run again without dry_run:
result = devtools.write_workspace(project.folder)
print(result.path, result.written)
```

Inside TD, the interpreter comes from `app.pythonExecutable`, so no path is
typed by hand. Prerequisite: `td_tools` from a build that includes devtools is
importable in TD. `project.folder` is the [project](https://docs.derivative.ca/Project_Class)'s folder.

### From a terminal

```sh
python -m td_tools.devtools /path/to/MyShow \
    --python "<value of app.pythonExecutable>" \
    --extra-path /path/to/MyShow/.venv/lib/python3.11/site-packages \
    --dry-run
```

Remove `--dry-run` to write. Run it twice: the second run prints
`unchanged: ...`.

### Offline, in Python

```python
import tempfile
from pathlib import Path
from td_tools.devtools import write_workspace, workspace_document, WorkspaceError

with tempfile.TemporaryDirectory() as tmp:
    project = Path(tmp) / 'MyShow'
    project.mkdir()

    preview = write_workspace(project, python_path='/path/to/td/python3', dry_run=True)
    print(preview.changed, preview.written)          # True False

    first = write_workspace(project, python_path='/path/to/td/python3')
    print(first.written)                             # True
    print(write_workspace(project).changed)          # False: nothing is lost on a run without options

    try:
        workspace_document(project, existing={'settings': {'python.analysis.stubPath': '/elsewhere'}})
    except WorkspaceError as error:
        print(error)                                 # python.analysis.stubPath is already set to '/elsewhere'; ...
```

Cleanup: the temporary folder is removed automatically.

## Limits

- **Strict JSON only.** VS Code allows comments and trailing commas in
  workspace files (JSONC). td-tools refuses those files instead of dropping
  your comments. Remove comments and trailing commas, or edit by hand.
- **stubPath conflicts are refused, not resolved.** Change or remove the old
  value yourself, then run again.
- **Machine-specific paths.** The interpreter and `stubPath` are absolute. A
  committed workspace file only works on machines with the same paths.
- **Interpreter is replaced each time you pass one.** After a TD upgrade, run
  again with the new `app.pythonExecutable`.
- **`python.defaultInterpreterPath` is a default.** If you already picked an
  interpreter for this workspace in VS Code, VS Code may keep using your pick.
- It does not check that the interpreter or extra paths exist.
- **Symbolic links are refused.** If the workspace file is a link, td-tools
  stops with an error. It does not follow links.
- **Only bare `${workspaceFolder}` is understood** when comparing `stubPath`
  and `extraPaths`. Other VS Code variables are treated as literal text (see
  [What it owns and what it keeps](#what-it-owns-and-what-it-keeps)).
- **Completion inside your own extension class.** In a separate file that
  imports your class, Pylance resolves `BaseEXT` methods and generated
  properties. Completion on `self` inside the same class is not automatic: the
  class needs its own annotations. `setup_vscode` lists the missing ones in
  `manual_steps` and in each `StubOutcome.annotations`; it never applies them.
  See [VS-Code-Setup](VS-Code-Setup).
- **`setup_vscode` finds extensions by storage key.** `scope` discovery reads
  the BaseEXT instance stored on each COMP (`td_tools_base_ext`). An extension
  that is not a BaseEXT, or a COMP outside `scope`, is not stubbed. Pass such
  instances through `extensions`.
- **The TDI check is a heuristic.** `tdi_found=False` means "not confirmed", not
  "missing". `TDI_MINIMUM_BUILD` (`30000`) comes from Derivative's TDI
  documentation; builds that do not parse as `YYYY.NNNNN` are not checked.
- **One interpreter for the whole workspace.** Every run that has an
  interpreter replaces `python.defaultInterpreterPath`.
- **Platforms.** The editor setup was checked on macOS. Windows is untested.

Inspiration: workspace creation and stub deployment ideas from FunctionStore
[VSCodeTools](https://functionstore.tools/docs/fns-vscodetools/). td-tools does
not copy its DAT sync or externalization ownership.
