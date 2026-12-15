# Walkthrough: items that generate operators (`td-tools-sequence`)

Build a COMP whose `Item` sequence and generated Constant TOPs follow a list of names.

- Skill: [`skills/td-tools-sequence/SKILL.md`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/skills/td-tools-sequence/SKILL.md)
- Example build script: [`examples/build_0062_dynamic_generator.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/examples/build_0062_dynamic_generator.py) (public repository [`davispolito/td-tools-public`](https://github.com/davispolito/td-tools-public), tag `v0.8.1`)
- Previous: [Skill-nonode](Skill-nonode) · Next: [Skill-config](Skill-config)

**About the prompt.** The prompt is a reproducible starting point, not a recorded session. Agent wording varies. The observable behavior under *Expected behavior* should not.

## Install and invoke

```sh
git clone --depth 1 --branch v0.8.1 https://github.com/davispolito/td-tools-public.git
mkdir -p .claude/skills
cp -Rn td-tools-public/skills/td-tools-sequence .claude/skills/
```

Use `.agents/skills/` for Codex, Cursor and Gemini CLI. `-n` keeps existing files. Invoke with `/td-tools-sequence` (Claude Code) or "Use the td-tools-sequence skill". Required tool: a way to run Python in your open TouchDesigner. Versions: td-tools v0.8.1, Python 3.11 or newer, TouchDesigner 2025.33550 on macOS. See [Installation](Installation).

The prompt below is a variation. The ready-made builder uses a names table, a Sync pulse and Constant CHOPs. This walkthrough uses a string, an Apply pulse and Constant TOPs.

## Copyable prompt

```text
/td-tools-sequence

In my open TouchDesigner project, build a Base COMP named DynamicGenerator with
a td-tools extension declared network_generating=True. Custom page Items: Str
Names (default kick,snare,hat), pulse Apply, and an Item parameter sequence
whose blocks hold a read-only Str Name and a Float Gain (0 to 1, default 1).
Inside the COMP a child Base COMP named generated holds one Constant TOP per
item, named item_<name>, with its gray level equal to Gain. Apply must make the
sequence and the generated TOPs match Names.

Follow the safe pattern: no sequence work during init, setup deferred to
postInit, every edit deferred a frame and wrapped so callbacks are suspended.
Do not save, close or restart my project. Create everything in the network I am
looking at. Do not overwrite anything. Use relative references only. Do not
install anything. Give me Textport commands to verify and to clean up, and say
which results you saw live and which you could not check.
```

## Starting state

A project with td-tools importable, a network pane open on an empty network, no operator named `DynamicGenerator`.

## Build steps

1. `net = ui.panes.current.owner`
2. `comp = wire_extension(net, 'DynamicGenerator', 'DynamicGeneratorExt', SOURCE)`. `SOURCE` is the extension from the skill.
3. `comp.create(baseCOMP, 'generated')`, then `comp.par.reinitextensions.pulse()`.
4. Wait about ten frames.

For the reference build: `exec(open('PATH/TO/examples/build_0062_dynamic_generator.py').read())`, then `ref = Build(net, 'DynamicGeneratorRef')`.

## Expected behavior

- Right after the extension starts and before `postInit`, there is no `Item` sequence. After `postInit`, the `Items` page has `Names`, `Apply` and the sequence, and a `tdtools_callbacks` COMP sits inside the COMP.
- A frame after `postInit`, three blocks with `Name` kick, snare, hat, and `generated` holds `item_kick`, `item_snare`, `item_hat`, each 1.0 gray.
- Setting the hat block's `Gain` to 0.25 turns `item_hat` 0.25 gray.
- `Names` set to `hat,kick,tom` and `Apply` pulsed: blocks hat, kick, tom. `item_snare` is gone, `item_tom` exists, and hat keeps its 0.25 gain across the move. `LastReport` lists the additions, removals and moves.
- No script errors or warnings.

## Verify

```python
g = net.op('DynamicGenerator')
def show(): print(g.ext.DynamicGeneratorExt.Snapshot())
show()                                  # wait about ten frames after reinit
# {'items': ['kick', 'snare', 'hat'], 'gains': [1.0, 1.0, 1.0], 'generated': ['item_hat', 'item_kick', 'item_snare']}
g.seq.Item[2].par.Gain = 0.25           # wait a few frames, then show() -> gains [1.0, 1.0, 0.25]
g.par.Names = 'hat,kick,tom'
g.par.Apply.pulse()                     # wait a few frames, then show()
# items ['hat', 'kick', 'tom'], gains [0.25, 1.0, 1.0], generated ['item_hat', 'item_kick', 'item_tom']
print(g.ext.DynamicGeneratorExt.LastReport)
print(repr(g.errors(recurse=True)), repr(g.scriptErrors(recurse=True)))    # '' ''
```

Do not run these lines as one burst. Change, wait, read, then change again.

## Persistence (do it yourself, not the agent)

Saving the component as a `.tox` and reopening it in a fresh project, then checking that blocks and generated operators return, is a separate case. Run one persistence case per clean TouchDesigner restart. Keep generator controllers in `.tox` with `initextonstart` on. Do not TDN-externalize this COMP.

## Cleanup

```python
net.op('DynamicGenerator').destroy()
```

Package mode keeps the callback operators inside the COMP, so nothing else remains. Delete any scratch Text DAT. Do not save unless you want to keep the result.

## Portable example

`examples/build_0062_dynamic_generator.py` builds the corresponding example, and `ExportTox(comp, path)` saves it as `DynamicGenerator.tox` without overwriting an existing file. Load it only as a `.tox`; it relies on `initextonstart` to start.

## If a tool is missing

| Missing | What the agent should do |
|---|---|
| No way to run Python in TouchDesigner | Write source and commands, label every TouchDesigner claim unchecked, ask you to paste the output. |
| `td_tools` not importable | Stop. Point to [Installation](Installation). Install nothing. |
| `CloneGuardError` | The COMP is, or has, an armed clone. Do not pass `clone_guard=False`; ask you. |
| `TypeError` on `network_generating` | The installed td-tools predates the keyword. Stop and report the version; do not remove the safe pattern. |
