# Walkthrough: a CHOP-driven controller (`td-tools-nonode`)

Build a controller whose extension is called once per CHOP value change, including after a reinit.

- Skill: [`skills/td-tools-nonode/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-nonode/SKILL.md)
- Example build script: [`examples/build_0062_nonode_chop.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_nonode_chop.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Previous: [Skill-presets](Skill-presets) · Next: [Skill-sequence](Skill-sequence)

**About the prompt.** The prompt is a reproducible starting point, not a recorded session. Agent wording varies. The observable behavior under *Expected behavior* should not.

## Install and invoke

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-nonode .claude/skills/
```

Use `.agents/skills/` for Codex, Cursor and Gemini CLI. `-n` keeps existing files. Invoke with `/td-tools-nonode` (Claude Code) or "Use the td-tools-nonode skill". Required tool: a way to run Python in your open TouchDesigner. Versions: td-tools v0.8.1, Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. See [Installation](Installation).

## Copyable prompt

```text
/td-tools-nonode

In my open TouchDesigner project, build a wrapper Base COMP named
ChopNoNodeExample. Inside it put a Base COMP named controller with a td-tools
extension that uses BaseEXT and NoNodeMixin. The controller holds a Constant
CHOP named signal with one channel, level, and a Table DAT named state. Custom
page Controls: Float Threshold (0 to 1, default 0.5), pulse Reset, and
read-only Int Changes and Hits.

Each value change of the level channel must call the extension once. Changes
counts every change; Hits counts changes at or above Threshold. Show that this
still holds after I reinitialize the controller's extension.

Create everything in the network I am looking at. Do not overwrite anything.
Use relative references only. Do not install anything or save my project. Give
me Textport commands to verify and to clean up, including the helper COMP that
td-tools creates, and say which results you saw live and which you could not
check.
```

## Starting state

A project with td-tools importable, a network pane open on an empty network, no operator named `ChopNoNodeExample`.

## Build steps

1. `net = ui.panes.current.owner`
2. `wrapper = net.create(baseCOMP, 'ChopNoNodeExample')`, after checking the name is free.
3. `controller = wire_extension(wrapper, 'controller', 'ChopControllerExt', SOURCE)`. `SOURCE` is the extension from the skill.
4. Inside `controller`: a Constant CHOP `signal` with `name0 = 'level'` and `value0 = 0`, and a Table DAT `state`.
5. `controller.par.reinitextensions.pulse()`, then wait about six frames.

For the reference build: `exec(open('PATH/TO/examples/build_0062_nonode_chop.py').read())`, then `ref = Build(net, 'ChopNoNodeExampleRef')`.

## Expected behavior

- A `Controls` page on `controller` with `Threshold`, `Reset`, `Changes` and `Hits`, each with help text.
- `controller_tdtools_callbacks` sits next to `controller` inside the wrapper, holding `tdtools_NoNode` and an active `nonodeChopValueChangeExec`.
- After `Reset`: Changes 0, Hits 0.
- `signal` value 0.8: Changes 1, Hits 1, last 0.8.
- Value 0.2: Changes 2, Hits stays 1.
- Writing the same value again adds nothing.
- After a reinit of the extension, value 0.9 raises Changes by exactly 1 and Hits by 1. The old registration is gone; the new one is the only one.
- No script errors.

## Verify

```python
wrapper = net.op('ChopNoNodeExample')
c = wrapper.op('controller')
def show(): print(c.ext.ChopControllerExt.Snapshot())      # re-fetch: a reinit makes a new instance
print([d.name for d in wrapper.op('controller_tdtools_callbacks').children])   # includes tdtools_NoNode, nonodeChopValueChangeExec
c.par.Reset.pulse()                    # wait, then show()  -> changes 0, hits 0
c.op('signal').par.value0 = 0.8        # wait, then show()  -> changes 1, hits 1, last 0.8
c.op('signal').par.value0 = 0.2        # wait, then show()  -> changes 2, hits 1
c.par.reinitextensions.pulse()         # wait about twelve frames
c.op('signal').par.value0 = 0.9        # wait, then show()  -> changes 3, hits 2
print(repr(c.scriptErrors(recurse=True)))   # ''
```

Pulse `Reset` first so the counters start at zero. Compare increments, not absolute numbers, if you skip it.

## Cleanup

```python
net.op('ChopNoNodeExample').destroy()
```

The helper COMP lives inside the wrapper, so this removes it too. NoNodeMixin never deletes its helper on its own, which is why the wrapper matters. Delete any scratch Text DAT. Do not save unless you want to keep the result.

## Portable example

`examples/build_0062_nonode_chop.py` builds the corresponding example, and `ExportTox(wrapper, path)` saves it as `ChopNoNodeExample.tox` without overwriting an existing file. The helper is rebuilt by the extension's init, so a reloaded copy registers itself; if it does not, pulse Re-Init Extensions on `controller`.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write source and commands, label every TouchDesigner claim unchecked, ask you to paste the output. |
| `td_tools` not importable | Stop. Point to [Installation](Installation). Install nothing. |
| `signal` missing at init | Registration is skipped silently. Create it, then reinitialize or register again. |
