# Walkthrough: switch modes without losing state (`td-tools-config`)

Build a Base COMP that loads `config.yaml` for dev and release, and remembers one value per mode.

- Skill: [`skills/td-tools-config/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-config/SKILL.md)
- Example build script: [`examples/build_0062_environment_config.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_environment_config.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Previous: [Skill-sequence](Skill-sequence)

**About the prompt.** The prompt is a reproducible starting point, not a recorded session. Agent wording varies. The observable behavior under *Expected behavior* should not.

## Install and invoke

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-config .claude/skills/
```

Use `.agents/skills/` for Codex, Cursor and Gemini CLI. `-n` keeps existing files. Invoke with `/td-tools-config` (Claude Code) or "Use the td-tools-config skill". Required tool: a way to run Python in your open TouchDesigner. Versions: td-tools v0.8.1 with the `config` extra (PyYAML), Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. See [Installation](Installation).

The walkthrough uses project-level configuration in a fresh project. The ready-made builder isolates its sample files so you can try it in an existing project.

## Copyable prompt

```text
/td-tools-config

In my open, saved TouchDesigner project, set up environment configuration with
td-tools. Create a Base COMP named EnvironmentConfig with a ConfigLoaderEXT
subclass and a Table DAT named state inside it. If there is no config.yaml
beside my project, create one with default RESX 1280 and SHOWNAME Walkthrough,
dev RESX 1920, release RESX 3840, with the mode taken from the MODE environment
variable. If a config.yaml already exists, stop and ask me.

Show the loaded values for dev, then release, then dev again. Store
lastshow = "A" while in dev and show that it is not visible in release and is
back in dev. Leave the VS Code setup off. If you mention it, show only what
SetupVSCode(dry_run=True) reports and do not turn Vscodesetup on.

Create everything in the network I am looking at. Do not overwrite any file.
Use relative references only. Do not install anything or save my project. Give
me cleanup commands, and say which results you saw live and which you could not
check.
```

## Starting state

A saved project with td-tools and PyYAML importable, no `config.yaml` or `config.state.yaml` beside it (or note what exists), a network pane open on an empty network, no operator named `EnvironmentConfig`. Note the current value of `MODE` in TouchDesigner's environment so cleanup can restore it.

## Build steps

1. `net = ui.panes.current.owner`. Check `import yaml` and `project.folder`.
2. If `config.yaml` is absent in `project.folder`, write the YAML from the skill. If it exists, stop and ask.
3. `comp = wire_extension(net, 'EnvironmentConfig', 'EnvironmentConfigExt', SOURCE)`. `SOURCE` is the extension from the skill.
4. `comp.create(tableDAT, 'state')`, then `comp.par.reinitextensions.pulse()`. Wait about six frames.

For the reference build: `exec(open('PATH/TO/examples/build_0062_environment_config.py').read())`, then `ref = Build(net, 'EnvironmentConfigRef')`.

## Expected behavior

- `ext.Config` is non-empty, with `RESX` and `SHOWNAME` under `vars`.
- `MODE` unset: `ext.Mode` is `'${MODE}'`, `ext.CurrentMode()` is `'default'`, RESX 1280.
- `MODE=dev` then `Reload()`: mode `dev`, RESX 1920, also `root.fetch('RESX')`. `MODE=release`: RESX 3840.
- `SetProjectState('lastshow', 'A')` in dev: `GetProjectState('lastshow', 'none')` is `A` in dev, `none` in release, `A` again after returning to dev. `config.state.yaml` appears beside the project with a `dev:` section.
- The `state` table lists mode, raw mode, RESX, SHOWNAME and lastshow after each `RefreshStateTable()`.
- `config.yaml` is unchanged by td-tools.
- Editor setup is untouched: `Vscodesetup` is 0. `SetupVSCode(dry_run=True)` reports what it would do and writes no workspace file.

## Verify

`Reload()` is synchronous, so no frame delay is needed after it.

```python
import os
c = net.op('EnvironmentConfig')
def e(): return c.ext.EnvironmentConfigExt
old = os.environ.get('MODE')
print(bool(e().Config), e().Mode, e().CurrentMode())            # True ${MODE} default   (when MODE is unset)
os.environ['MODE'] = 'dev'; e().Reload()
print(e().Mode, e().CurrentMode(), e().Config['vars']['RESX'], root.fetch('RESX', None))   # dev dev 1920 1920
e().SetProjectState('lastshow', 'A')
os.environ['MODE'] = 'release'; e().Reload()
print(e().Mode, e().Config['vars']['RESX'], e().GetProjectState('lastshow', 'none'))        # release 3840 none
os.environ['MODE'] = 'dev'; e().Reload()
print(e().GetProjectState('lastshow', 'none'), e().StatePath())                             # A <project folder>/config.state.yaml
print(c.par.Vscodesetup.eval())                                  # 0
e().SetupVSCode(dry_run=True); print(c.par.Vscodestatus.eval())   # what it would do; nothing is written
```

Launching TouchDesigner with `MODE` already set is the normal use. Setting `os.environ` from the Textport, as above, switches modes without a restart.

## Cleanup

```python
if old is None:
    os.environ.pop('MODE', None)
else:
    os.environ['MODE'] = old
root.unstore('RESX', 'SHOWNAME')
net.op('EnvironmentConfig').destroy()
# Delete config.yaml and config.state.yaml from project.folder only if this walkthrough created them.
```

Delete any scratch Text DAT. Do not save unless you want to keep the result; saving would keep the stored root values.

## Portable example

`examples/build_0062_environment_config.py` builds the corresponding example, and `ExportTox(comp, path)` saves it as `EnvironmentConfigExample.tox` without overwriting an existing file. The example uses `environment-example.yaml`. See [Examples](Examples#environment-configuration) for the sample file controls.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write the YAML, source and commands, label every TouchDesigner claim unchecked, ask you to paste the output. |
| `td_tools` not importable | Stop. Point to [Installation](Installation). Install nothing. |
| PyYAML missing | `Config` stays empty. Tell the user to add the `config` extra; do not install it. |
| Project not saved | `project.folder` is not meaningful. Ask the user to save first. |
| `config.yaml` already exists | Do not overwrite. Show it and ask. |
