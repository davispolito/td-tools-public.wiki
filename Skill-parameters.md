# Walkthrough: parameter controller (`td-tools-parameters`)

Build a Base COMP whose custom parameters change an output channel.

- Skill: [`skills/td-tools-parameters/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-parameters/SKILL.md)
- Example build script: [`examples/build_0062_parameter_controller.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_parameter_controller.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Next: [Skill-callbacks](Skill-callbacks)

**About the prompt.** The prompt below is a reproducible starting point, not a recorded session. Agent wording and exact commands vary. The observable behavior under *Expected behavior* should not.

## Install and invoke

Copy the skill folder into your project. Claude Code reads `.claude/skills/`. Codex, Cursor and Gemini CLI read `.agents/skills/`.

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-parameters .claude/skills/
```

`-n` keeps any file that already exists, so compare before replacing an older copy. The agent finds the skill from its `description`. Invoke it explicitly with `/td-tools-parameters` (Claude Code) or by writing "Use the td-tools-parameters skill".

**Required tools:** a way to run Python in your open TouchDesigner (an MCP or similar control tool, or you pasting into the Textport). **Versions:** td-tools v0.8.1, Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. See [Installation](Installation).

## Copyable prompt

```text
/td-tools-parameters

In my open TouchDesigner project, build a Base COMP named ParameterController
with a td-tools BaseEXT extension. Custom page Controller: Float Gain (0 to 2,
default 1), Float Offset (-1 to 1, default 0), Toggle Invert, pulse Reset, and a
read-only Float Level. A Constant CHOP named output inside the COMP has one
channel, level. Level = Gain * 0.5 + Offset, negated when Invert is on, and the
same value goes to the level channel.

Create everything in the network I am looking at. Do not overwrite anything.
Use relative operator references only. Do not install anything, and do not save
my project. Then give me the Textport commands to verify and to clean up, and
tell me which results you saw live and which you could not check.
```

## Starting state

A TouchDesigner project with td-tools importable and a network pane open on an empty or near-empty network. No operator named `ParameterController` there.

## Build steps

The agent does these. You can too.

1. `net = ui.panes.current.owner`
2. Paste `wire_extension` and the `ParameterControllerExt` source from the skill, then run the two snippets in its *Workflow* section.
3. Wait about six frames.

To get the reference build instead, run the example script: `exec(open('PATH/TO/examples/build_0062_parameter_controller.py').read())` then `ref = Build(net, 'ParameterControllerRef')`.

## Expected behavior

- `ParameterController` has a `Controller` page with `Gain`, `Offset`, `Invert`, `Reset` and a read-only `Level`, each with help text, and a `tdtools_callbacks` COMP inside it.
- At the start `Level` is 0.5 and the `level` channel is 0.5.
- Gain 2: Level 1.0. Offset 0.25: Level 1.25. Invert on: Level -1.25.
- Pulse `Reset`: Gain 1, Offset 0, Invert off, Level 0.5.
- No script errors on the COMP.

## Verify

```python
c = net.op('ParameterController')
def show(): print(c.ext.ParameterControllerExt.Snapshot(), c.op('output').par.value0.eval())
show()                  # {'gain': 1.0, 'offset': 0.0, 'invert': 0, 'level': 0.5} 0.5
c.par.Gain = 2          # wait a few frames, then
show()                  # level 1.0
c.par.Offset = 0.25     # wait, then show()  -> level 1.25
c.par.Invert = 1        # wait, then show()  -> level -1.25
c.par.Reset.pulse()     # wait, then show()  -> level 0.5
print(repr(c.scriptErrors(recurse=True)))   # ''
```

Wait a few frames between a change and `show()`: callbacks arrive on the next frame.

## Cleanup

```python
net.op('ParameterController').destroy()
```

Package mode keeps the callback operators inside the COMP, so nothing else remains. Delete any scratch Text DAT you pasted the helper into. Do not save the project unless you want to keep the result.

## Portable example

`examples/build_0062_parameter_controller.py` builds the corresponding example. `ExportTox(comp, path)` saves it as `ParameterController.tox` at the path you give and refuses to overwrite an existing file. Use the example when you want a known-good copy to compare with what an agent built.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write the extension source and the commands, label every TouchDesigner claim as unchecked, and ask you to paste the output. |
| `td_tools` not importable | Stop. Quote the [Installation](Installation) page. Install nothing. |
| A parameter name differs on your build | Read the names from the live operator, use them, and report the difference. |
