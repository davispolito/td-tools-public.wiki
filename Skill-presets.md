# Walkthrough: two saved looks (`td-tools-presets`)

Build a Base COMP, save two looks, and recall each with its original controls.

- Skill: [`skills/td-tools-presets/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-presets/SKILL.md)
- Example build script: [`examples/build_0062_visual_presets.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_visual_presets.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Previous: [Skill-callbacks](Skill-callbacks) · Next: [Skill-nonode](Skill-nonode)

**About the prompt.** The prompt is a reproducible starting point, not a recorded session. Agent wording varies. The observable behavior under *Expected behavior* should not.

## Install and invoke

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-presets .claude/skills/
```

Use `.agents/skills/` for Codex, Cursor and Gemini CLI. `-n` keeps existing files. Invoke with `/td-tools-presets` (Claude Code) or "Use the td-tools-presets skill". Required tool: a way to run Python in your open TouchDesigner. Versions: td-tools v0.8.1, Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. PyYAML (`td-tools[config]`) is optional. See [Installation](Installation).

## Copyable prompt

```text
/td-tools-presets

In my open TouchDesigner project, build a Base COMP named VisualPresets with a
td-tools extension that uses PresetMixin (kind "look", library folder
presets/visual-looks next to my project). Custom page Look: RGB Tint (default
0.9, 0.4, 0.1), Float Brightness (0 to 1, default 1) and Float Opacity (0 to 1,
default 1). A Constant TOP named swatch inside the COMP shows Tint times
Brightness, with Opacity as its alpha.

Save two looks as presets: Warm (the defaults) and Cool (Tint 0.1, 0.4, 0.9 and
Brightness 0.5). Change the controls, recall each preset, and show that the
controls and the swatch return to the saved values.

Create everything in the network I am looking at. Do not overwrite anything,
including existing preset files. Use relative references only. Do not install
anything or save my project. Tell me which files were written, give me cleanup
commands, and say which results you saw live and which you could not check.
```

## Starting state

A project with td-tools importable (the `config` extra recommended), a network pane open on an empty network, no operator named `VisualPresets`. Note whether `presets/visual-looks` or `config.state.yaml` already exists beside the project. Cleanup removes only what this walkthrough created.

## Build steps

1. `net = ui.panes.current.owner`
2. `comp = wire_extension(net, 'VisualPresets', 'VisualPresetsExt', SOURCE)`. `SOURCE` is the extension from the skill.
3. `comp.create(constantTOP, 'swatch')`, then `comp.par.reinitextensions.pulse()`. Wait about six frames.
4. Save the looks:

```python
c = net.op('VisualPresets')
def e(): return c.ext.VisualPresetsExt
print(e().SavePresetAs('Warm'))
c.par.Tintr, c.par.Tintg, c.par.Tintb = 0.1, 0.4, 0.9
c.par.Brightness = 0.5      # wait a few frames
print(e().SavePresetAs('Cool'))
```

For the reference build: `exec(open('PATH/TO/examples/build_0062_visual_presets.py').read())`, then `ref = Build(net, 'VisualPresetsRef')`.

## Expected behavior

- A `Look` page and a `Presets` page, every parameter with help text.
- Start: Tint (0.9, 0.4, 0.1), Brightness 1, Opacity 1. No presets saved. The folder `presets/visual-looks` exists after the COMP starts.
- Each `SavePresetAs` returns a result with `'success': True`. The `Preset` menu lists `Cool` and `Warm`, and the folder holds one JSON file per preset.
- After you change the controls, `Presetcurrent` ends with `*`.
- Recall Warm: Tint (0.9, 0.4, 0.1), Brightness 1, and the swatch shows 0.9, 0.4, 0.1. `Presetstatus` ends at `Matches saved preset`. A recall can report `pending` first and settle a few frames later.
- Recall Cool: Tint (0.1, 0.4, 0.9), Brightness 0.5, swatch 0.05, 0.2, 0.45.
- No script errors.

## Verify

```python
c.par.Tintr, c.par.Tintg, c.par.Tintb = 0.3, 0.3, 0.3
c.par.Brightness = 0.2                       # wait, then:
print(c.par.Presetcurrent.eval(), c.par.Presetmodified.eval())      # Cool* 1
print(e().RecallPreset('Warm'))              # wait about five frames, then:
print(c.par.Presetstatus.eval(), e().Snapshot(), c.op('swatch').par.colorr.eval())
# Matches saved preset {'tint': [0.9, 0.4, 0.1], 'brightness': 1.0, 'opacity': 1.0} 0.9
print(e().RecallPreset('Cool'))              # wait, then print the same line -> tint 0.1, 0.4, 0.9, brightness 0.5
print(repr(c.scriptErrors(recurse=True)))    # ''
```

The `Presetrecall` button does the same as `RecallPreset`: pick the name in `Preset`, then pulse it.

## Cleanup

```python
import os
folder = os.path.join(project.folder, 'presets', 'visual-looks')
print(sorted(os.listdir(folder)))            # review first
net.op('VisualPresets').destroy()
```

If the folder did not exist before the walkthrough, remove the preset files you listed and then the empty folder with `os.remove` and `os.rmdir`. If it did, leave the files you did not create. If `config.state.yaml` did not exist before, you may delete it; otherwise leave it, since other components can keep identities there. Delete any scratch Text DAT. Do not save unless you want to keep the result.

## Portable example

`examples/build_0062_visual_presets.py` builds the corresponding example, and `ExportTox(comp, path)` saves it as `VisualPresets.tox` without overwriting an existing file. Presets are files outside the `.tox`: they stay in `presets/visual-looks` next to the project that saved them.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write source and commands, label every TouchDesigner claim unchecked, ask you to paste the output. |
| `td_tools` not importable | Stop. Point to [Installation](Installation). Install nothing. |
| PyYAML missing | Presets still save and recall. `Presetstatus` mentions identity kept in owner storage. Tell the user about the `config` extra; do not install it. |
| `TypeError` at init | The class order is wrong. It must be `(PresetMixin, BaseEXT)`. |
