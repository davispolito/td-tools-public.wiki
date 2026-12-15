# Walkthrough: counter and color callbacks (`td-tools-callbacks`)

Build a Base COMP where a pulse counts once and a color change updates a display.

- Skill: [`skills/td-tools-callbacks/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-callbacks/SKILL.md)
- Example build script: [`examples/build_0062_counter_color.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_counter_color.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Previous: [Skill-parameters](Skill-parameters) · Next: [Skill-presets](Skill-presets)

**About the prompt.** The prompt is a reproducible starting point, not a recorded session. Agent wording varies. The observable behavior under *Expected behavior* should not.

## Install and invoke

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-callbacks .claude/skills/
```

Use `.agents/skills/` for Codex, Cursor and Gemini CLI. `-n` keeps existing files. The agent finds the skill from its `description`; invoke it with `/td-tools-callbacks` (Claude Code) or "Use the td-tools-callbacks skill". Required tool: a way to run Python in your open TouchDesigner. Versions: td-tools v0.8.1, Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. See [Installation](Installation).

## Copyable prompt

```text
/td-tools-callbacks

In my open TouchDesigner project, build a Base COMP named CallbackCounter with a
td-tools BaseEXT extension. Custom page Counter: Toggle Enabled (default on),
Int Step (1 to 25, default 1), pulses Increment and Reset, RGB Tint (default
0.2, 0.5, 0.9) and a read-only Int Count (0 to 999). Inside the COMP put a
Constant TOP named swatch and a Table DAT named state.

Increment adds Step to Count exactly once per pulse, but only while Enabled is
on. Reset sets Count to 0. Changing Tint updates swatch and the state table.

Create everything in the network I am looking at. Do not overwrite anything.
Use relative references only. Do not install anything or save my project. Give
me Textport commands to verify and to clean up, and say which results you saw
live and which you could not check.
```

## Starting state

A project with td-tools importable, a network pane open on an empty network, no operator named `CallbackCounter`.

## Build steps

1. `net = ui.panes.current.owner`
2. Wire the extension with `wire_extension(net, 'CallbackCounter', 'CallbackCounterExt', SOURCE)`. `SOURCE` is the extension from the skill.
3. Create `swatch` (Constant TOP) and `state` (Table DAT) inside it, then `comp.par.reinitextensions.pulse()`.
4. Wait about six frames.

For the reference build: `exec(open('PATH/TO/examples/build_0062_counter_color.py').read())`, then `ref = Build(net, 'CallbackCounterRef')`.

## Expected behavior

- A `Counter` page with `Enabled`, `Step`, `Increment`, `Reset`, `Tint` and a read-only `Count`, each with help text, and a `tdtools_callbacks` COMP inside the COMP.
- Start: Count 0, Step 1, Enabled on, Tint (0.2, 0.5, 0.9), swatch the same color.
- Pulse Increment once: Count 1, one increment call.
- Step 5, pulse Increment: Count 6.
- Enabled off, pulse Increment: Count stays 6. The state table event reads `increment_ignored_disabled`.
- Change Tint: swatch shows the new color, the state table follows, and the tint call count rises by one.
- Pulse Reset: Count 0. Tint and Step keep their values.
- No script errors or warnings.

## Verify

```python
c = net.op('CallbackCounter')
def show(): print(c.ext.CallbackCounterExt.Snapshot()); print(c.op('state').text)
c.par.Increment.pulse()      # wait a few frames, then show()  -> count 1, increment_calls 1
c.par.Step = 5               # wait
c.par.Increment.pulse()      # wait, then show()  -> count 6, increment_calls 2
c.par.Enabled = 0            # wait
c.par.Increment.pulse()      # wait, then show()  -> count 6, increment_calls 3, event increment_ignored_disabled
c.par.Tintr = 0.9            # wait, then show()  -> tint_calls 1, swatch red 0.9
print(c.op('swatch').par.colorr.eval(), repr(c.scriptErrors(recurse=True)))   # 0.9 ''
c.par.Reset.pulse()          # wait, then show()  -> count 0
```

Do each step on its own line and wait: the pulse reads `Step` and `Enabled` when it is delivered, one frame after the change.

## Cleanup

```python
net.op('CallbackCounter').destroy()
```

The callback operators are inside the COMP, so nothing else remains. Delete any scratch Text DAT. Do not save unless you want to keep the result.

## Portable example

`examples/build_0062_counter_color.py` builds the corresponding example, and `ExportTox(comp, path)` saves it as `CallbackCounter.tox` without overwriting an existing file.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write source and commands, label every TouchDesigner claim unchecked, ask you to paste the output. |
| `td_tools` not importable | Stop. Point to [Installation](Installation). Install nothing. |
| A callback seems not to fire | Check `par_callback_on=True`, that `tdtools_callbacks` exists inside the COMP, that a frame has passed, and `scriptErrors()` for a declaration warning. |
