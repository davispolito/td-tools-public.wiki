# Examples

Run the Python examples in a temporary folder or use the builders to create components in TouchDesigner.

## Offline: nine small examples

From the repository checkout:

```sh
PYTHONDONTWRITEBYTECODE=1 python3 examples/offline.py
```

The script uses `td_tools.td_mock` explicitly and refuses to run as a live TD
script. Install the config extra in a separate test environment for the YAML
case. Without PyYAML, that case is reported as skipped.

It covers config/state, parameter creation versus refresh, BaseEXT dispatch,
sequence monitoring/synchronization and clone refusal, presets/adapters,
parameter repair, stub/workspace generation, and tracing. Every example states
its expected result and asserts it.

## Portable TouchDesigner examples

Build in a disposable project with Embody available. Remove Embody from a separate delivery copy after building. Reopen the copy and check each component before sharing it. The exported components need td-tools but do not require Embody.

Each example is one Base COMP that a builder script creates in the network you
are viewing. The COMP stores its own extension text in a Text DAT, so it uses
no external DAT file and no tool other than `td_tools`. Install `td_tools` in
the project's Python environment first (see [Installation](Installation)).

| Example | What you see | Builder |
|---|---|---|
| [Parameter controller](#parameter-controller) | Adjust a control and observe the corresponding output change. | `examples/build_0062_parameter_controller.py` |
| [Callback counter](#callback-counter) | A pulse increments once and a color change updates the display. | `examples/build_0062_counter_color.py` |
| [Dynamic sequence generator](#dynamic-sequence-generator) | A deferred sequence edit updates the generated operators safely. | `examples/build_0062_dynamic_generator.py` |
| [Visual presets](#visual-presets) | Save two looks and recall each with its original controls. | `examples/build_0062_visual_presets.py` |
| [CHOP-driven NoNodeMixin controller](#chop-driven-nonodemixin-controller) | A CHOP change reaches the intended owner once, including after reinit. | `examples/build_0062_nonode_chop.py` |
| [Environment configuration](#environment-configuration) | Switch modes and exercise opt-in editor setup without losing settings. | `examples/build_0062_environment_config.py` |

Each builder is a single file whose only import is `td_tools`, which the stored
extension imports.

### Build one

In TouchDesigner, open the Textport and run, with the builder's full path:

```python
exec(open('PATH/TO/examples/build_0062_parameter_controller.py').read())
comp = Build(ui.panes.current.owner)      # builds in the network you are viewing
```

`Build()` creates the COMP, starts its extension and returns it. It never
saves your project, never replaces an existing operator of the same name (it
raises instead) and writes no file. The extension creates its parameters in a
deferred `postInit`, a few frames after it starts, so give the COMP a moment
before you look for them. `Init Extensions on Start` is on.

Every COMP holds a `README` Text DAT with the same steps as below. If the
extension did not start, pulse **Re-Init Extensions** on the COMP's Extensions
page. An `ImportError` for `td_tools` in the Textport means the package is not
in the project environment.

### Parameter controller

**Outcome:** Adjust a control and observe the corresponding output change.

- Dependencies: `td_tools` (`BaseEXT`, `ParTemplate`).
- Start: Gain 1, Offset 0, Invert off. `Level` reads 0.5.
- Rule: `level = Gain * 0.5 + Offset`, negated when Invert is on. The result is
  the read-only `Level` parameter and the `level` channel of the `output` CHOP.
- Try it: set Gain to 2 (Level 1.0). Set Offset to 0.25 (Level 1.25). Turn
  Invert on (Level -1.25).
- Reset: pulse **Reset**. Gain 1, Offset 0, Invert off, Level 0.5.
- Cleanup: delete the COMP. It creates nothing outside itself.

### Callback counter

**Outcome:** A pulse increments once and a color change updates the display.

- Dependencies: `td_tools` (`BaseEXT`, `ParTemplate`).
- Start: Count 0, Step 1, Enabled on, Tint (0.2, 0.5, 0.9).
- Try it: pulse **Increment** (Count 1). Set Step to 5 and pulse again (Count 6).
  Turn Enabled off and pulse: Count stays 6. Change Tint: the `swatch` TOP and
  the `state` table follow.
- Display: the `swatch` Constant TOP shows Tint. The `state` Table DAT lists the
  last event, Enabled, Step, Count and Tint.
- Reset: pulse **Reset**. Count 0; Step and Tint keep their values.
- Cleanup: delete the COMP. It creates nothing outside itself.

### Dynamic sequence generator

**Outcome:** A deferred sequence edit updates the generated operators safely.

- Dependencies: `td_tools` (`BaseEXT`, `ParTemplate`, `SeqTemplate`,
  `SyncSequenceFromNames`).
- Layout: a headerless Table DAT `names`, a parameter sequence `Item` (one block
  per name, with `Name` and `Gain`) and a child COMP `generated` that holds one
  Constant CHOP per name, named `item_<name>`.
- Start: names `alpha`, `beta`, `gamma`. Three blocks with Gain 1, and three
  CHOPs in a row.
- Why it is deferred: the extension creates parameters, sequence blocks and
  operators, so it never does that while it is constructed or inside a
  callback. `__init__` only stores the owner. `postInit` runs a few frames after
  the extension starts. **Sync** schedules the sequence update one frame later
  with the generated callbacks paused, and the operators are created one frame
  after that.
- Try it: set Gain of the `beta` block to 2.5 (the `item_beta` value follows).
  Edit `names` to `gamma`, `beta`, `delta` and pulse **Sync**: blocks and CHOPs
  become `gamma`, `beta`, `delta` in that order, `item_alpha` is gone and `beta`
  keeps Gain 2.5. Add a name with a space and a repeated name: both are skipped
  and `Status` lists them. An empty table keeps one blank block and no CHOP.
- Reset: pulse **Reset**. The table returns to `alpha`, `beta`, `gamma` and every
  Gain to 1.
- Cleanup: delete the COMP. Everything it generates is inside it.

### Visual presets

**Outcome:** Save two looks and recall each with its original controls.

- Dependencies: `td_tools` (`BaseEXT`, `PresetMixin`, `ParTemplate`). PyYAML is
  optional (`td-tools[config]`). Without it the current preset is kept in the
  COMP's storage.
- Start: Tint (0.9, 0.4, 0.1), Brightness 1, Opacity 1. No presets saved.
- Try it: on the Presets page type `Warm` in `Presetname` and pulse **Save As**.
  On the Look page set Tint to blue and Brightness to 0.5, name it `Cool` and
  save. Pick `Warm` in `Preset` and pulse **Recall**: Tint, Brightness and the
  `swatch` TOP return. Do the same for `Cool`.
- Files: PresetMixin creates the folder `presets/visual-looks` next to the
  project file when the COMP starts. Each Save As adds one JSON file there. With
  PyYAML, `config.state.yaml` next to `config.yaml` remembers the current
  preset. Presets live in those files, not in the COMP.
- Reset: recall `Warm`, or set the three controls to their defaults.
- Cleanup: delete the COMP and the folder `presets/visual-looks`. Optionally
  remove the COMP's entry from `config.state.yaml`.

### CHOP-driven NoNodeMixin controller

**Outcome:** A CHOP change reaches the intended owner once, including after reinit.

- Dependencies: `td_tools` (`BaseEXT`, `NoNodeMixin`, `ParTemplate`).
- Layout: a wrapper COMP `ChopNoNodeExample` holds one `controller` COMP. The
  controller owns the extension, a Constant CHOP `signal` (channel `level`) and
  a `state` table. NoNodeMixin builds its Execute DAT helper in the controller's
  parent, so the helper sits inside the wrapper and is deleted with it.
- Start: signal 0, Threshold 0.5, Changes 0, Hits 0.
- Try it: on the `signal` CHOP set Value 0 to 0.8. Changes and Hits read 1. Set
  it to 0.2: Changes 2, Hits 1. Pulse **Re-Init Extensions** on the controller,
  wait a moment, set Value 0 to 0.9: Changes grows by exactly 1.
- Reset: pulse **Reset** on the controller.
- Cleanup: delete the wrapper COMP.

### Environment configuration

**Outcome:** Switch modes and exercise opt-in editor setup without losing settings.

- Dependencies: `td_tools` (`BaseEXT`, `ConfigLoaderEXT`, `ParTemplate`) in a
  release that includes the `ConfigLoaderEXT` VS Code controls
  (`Vscodesetup`, `Vscoderefresh`, `Vscodestatus`, `SetupVSCode`). PyYAML
  (`td-tools[config]`) reads the file.
- Layout: a wrapper COMP `EnvironmentConfigExample` holds one `controller` COMP
  with the extension and a `settings` table. The wrapper is the scope of the
  editor setup, so it covers this example only.
- Start: no sample file, **VS Code Setup** off, Note `keep me`. Active Mode
  `default`, Label empty, Level 0.
- Your files stay untouched unless you ask. The example reads only its own
  sample file (`environment-example.yaml` next to the project file, or the path
  in **Sample File**), never your `config.yaml`. The sample file does not exist
  until you pulse **Write Sample**, and that never overwrites a file. The
  sample has only an `example` section; if you add `vars`, `td` or `ops`
  sections, **Reload Config** applies them to the project, as
  `ConfigLoaderEXT` does for `config.yaml`.
- Try it: pulse **Write Sample**. The file loads: Active Mode `default`, Label
  `Default environment`, Level 0.25. Type something into Note. Set `MODE=dev`
  before TouchDesigner starts (or run `import os; os.environ['MODE'] = 'dev'`
  in the Textport) and pulse **Reload Config**: `dev`, `Dev environment`, 0.75,
  with Note unchanged. **Re-Init Extensions** keeps Note too.
- Editor setup: **VS Code Setup** is off and nothing is written. Pulse
  **Preview VS Code Setup** to run `SetupVSCode(dry_run=True)`: `Vscodestatus`
  starts with `Preview` and no file is written. Turn **VS Code Setup** on only
  when you want the `.code-workspace` file, `typings/` and extension stubs for
  this example. Turning it off stops refreshing and leaves the files.
- Reset: remove `MODE`, pulse **Reload Config**, set Note back to `keep me`.
- Cleanup: delete the wrapper COMP and `environment-example.yaml` if you wrote
  it. Files the editor setup wrote stay until you delete them.
