# Installation

td-tools is a pure-Python package. It has no required dependencies. The
optional `config` extra adds PyYAML for the YAML config loader.

- Python: 3.11 or newer (`requires-python = ">=3.11"`).
- TouchDesigner: td-tools runs inside TD's Python. Use a TD build whose Python
  is 3.11 or newer. Check in the TD [Textport](https://docs.derivative.ca/Textport):
  `import sys; sys.version`.
- This project is **not published to PyPI**. Do not `pip install td-tools`
  by name; a package with that name on PyPI, if one exists, is not this
  project. Install from GitHub, or from a local checkout.

## Install a tagged release (v0.8.1)

Pin the tag. Use HTTPS.

```sh
python -m pip install "td-tools @ git+https://github.com/davispolito/td-tools-public.git@v0.8.1"
```

With the YAML config extra:

```sh
python -m pip install "td-tools[config] @ git+https://github.com/davispolito/td-tools-public.git@v0.8.1"
```

In a `requirements.txt`:

```text
td-tools[config] @ git+https://github.com/davispolito/td-tools-public.git@v0.8.1
```

Notes:

- `git` must be installed and on `PATH`; pip clones the repository.

## Install for TouchDesigner

Install td-tools into the Python environment TD uses for your project. Use
TouchDesigner's own environment manager,
[tdPyEnvManager](https://docs.derivative.ca/Palette:tdPyEnvManager). It
creates a side environment for the project and adds it to TD's Python path.
td-tools does not run installers for you.

A common layout:

```text
MyShow/
  MyShow.toe
  requirements.txt                 td-tools[config] @ git+https://github.com/davispolito/td-tools-public.git@v0.8.1
  TDPyEnvManagerContext.yaml       written by tdPyEnvManager
  .venv/                           side environment created by tdPyEnvManager
```

Follow Derivative's tdPyEnvManager page for the current steps and options.
The steps and paths change between TD builds. After setup, check the install
in TD (below).

Do not install packages that TD already bundles (for example `numpy` or
`opencv`). td-tools does not depend on them.

## Editable checkout (current work)

Use an editable checkout to work on a local copy of the release.

```sh
git clone https://github.com/davispolito/td-tools-public.git td-tools
cd td-tools
git checkout v0.8.1
python -m pip install -e ".[config]"
```

Run the tests:

```sh
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src python -m unittest discover -s tests
```

To use the checkout from a TD project, point the project's `requirements.txt`
at it with a relative path, and let tdPyEnvManager install it:

```text
-e ../td-tools[config]
```

The path is relative to the folder where tdPyEnvManager runs pip (the project
folder in the layout above).

Editors and editable installs: Pylance may not follow every editable-install
mechanism. If `import td_tools` is unresolved in VS Code, add the checkout's
`src` folder as an extra analysis path (see [VS-Code-Setup](VS-Code-Setup)).
Automatic editable-install discovery by Pylance is not assumed. A source path
or an installed-wheel path works as an analysis path. Always check the resolved
module path (see [Check the install](#check-the-install)) before trusting a run
in TouchDesigner.

## Check the install

In plain Python:

```sh
python -c "import td_tools, sys; print(td_tools.__file__, sys.version)"
python -c "import yaml; print(yaml.__version__)"          # only with the config extra
```

In the TD Textport:

```python
import td_tools; print(td_tools.__file__)
```

The path must point at the environment or checkout you expect. If it points
somewhere else, TD is loading another copy.

Check the workspace tool:

```sh
python -m td_tools.devtools --help
```

## After a TouchDesigner upgrade

- TD's Python path ([`app.pythonExecutable`](https://docs.derivative.ca/App_Class))
  can change. Read it again in the Textport.
- If TD's Python minor version changed (for example 3.11 to a newer one), the
  side environment must be rebuilt for the new version. Use tdPyEnvManager.
- Update the editor setup: run `python -m td_tools.devtools ... --python <new path>`
  again. See [VS-Code-Setup](VS-Code-Setup).
- Regenerate extension stubs (reinit the extension or call `UpdateStubs()`) if
  you also upgraded td-tools.

## What td-tools never installs

td-tools code never calls `pip`, `uv`, or tdPyEnvManager, never downloads
typings, and never changes global settings. Installing packages is always your
step, done with TD's environment manager or your own tools.
