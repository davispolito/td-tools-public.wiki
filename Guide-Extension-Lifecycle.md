# Guide: Extension Lifecycle

This guide explains when [BaseEXT](API-BaseEXT) does its work. It also covers
how to time parameter and sequence changes safely in TouchDesigner.

Read [API-BaseEXT](API-BaseEXT) for exact signatures. This page describes
order and rules. Source: [`src/td_tools/base.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/base.py).

## Contents

- [Terms](#terms)
- [What happens during `BaseEXT.__init__`](#what-happens-during-baseext__init__)
- [Create parameters before `BaseEXT.__init__`](#create-parameters-before-baseext__init__)
- [OnExtensionsReady](#onextensionsready)
- [TouchDesigner hooks: onInitTD and onDestroyTD](#touchdesigner-hooks-oninittd-and-ondestroytd)
- [The deferred postInit pattern](#the-deferred-postinit-pattern)
- [Reinitialization](#reinitialization)
- [Storage and project save](#storage-and-project-save)
- [Structural changes](#structural-changes)
- [TDN and TOX externalization](#tdn-and-tox-externalization)
- [Clones](#clones)
- [Teardown](#teardown)
- [Checklist](#checklist)

## Terms

- **Owner COMP**: the [COMP](https://docs.derivative.ca/COMP_Class) that holds
  the extension. TD passes it to your class as `ownerComp`.
- **Extension DAT**: the [Text DAT](https://docs.derivative.ca/Text_DAT) that
  holds the extension class. See [Extensions](https://docs.derivative.ca/Extensions)
  for how to attach one.
- **Promoted**: TD exposes the extension's capitalized members on the owner
  COMP, so `ownerComp.MyMethod()` works. See
  [Promoting Extensions](https://docs.derivative.ca/Extensions#Promoting_Extensions).
- **Structural change**: creating, removing or renaming
  [custom parameters](https://docs.derivative.ca/Custom_Parameters), changing
  parameter metadata, or adding, removing or moving
  [sequence](https://docs.derivative.ca/Sequence_Class) blocks.

## What happens during `BaseEXT.__init__`

`BaseEXT.__init__` runs synchronously, in this order:

1. Warns if the owner is an armed clone.
2. Checks `callback_dat_mode`. Raises `ValueError` if it is invalid.
3. Reads decorator declarations and sets instance aliases.
4. Removes legacy package observer DATs.
5. Stores the instance in owner storage under `td_tools_base_ext`.
6. Installs `eval`/`par` properties for the custom parameters that exist **now**.
7. Creates or reuses the generated callback DATs, or turns them off.
8. Keeps them off if a `SuspendCallbacks()` block is open.
9. Writes a typing stub if `enable_stubs=True`.
10. Schedules `OnExtensionsReady` for the next frame if `defer_ready=True`.
11. Warns if armed clones reference the owner.

Details: [API-BaseEXT › Constructor](API-BaseEXT#constructor).

## Create parameters before `BaseEXT.__init__`

Properties and decorator aliases are built from the parameters that exist at
step 3 and step 6. A parameter created later has no `eval`/`par` property until
you call [`HandleCustomParsChanged()`](API-BaseEXT#handlecustomparschanged) or
reinitialize.

```python
# TD, extension
from td_tools import BaseEXT, ParTemplate


class DemoExt(BaseEXT):
    def __init__(self, ownerComp):
        page = next((p for p in ownerComp.customPages if p.name == 'Settings'), None) \
            or ownerComp.appendCustomPage('Settings')
        ParTemplate('Speed', default=1.0, help='Playback speed multiplier.').createPar(page)
        super().__init__(ownerComp, par_callback_on=True)

    def onParSpeed(self, val):
        debug('Speed', val)
```

`GetPage()` needs `self.Me`, which `BaseEXT.__init__` sets. Before
`super().__init__()`, find or create the page directly, as above.

Do not create **sequences** in `__init__` for extensions that generate networks.
See [Structural changes](#structural-changes).

## OnExtensionsReady

If your class defines `OnExtensionsReady()` and `defer_ready=True` (the
default), BaseEXT runs `me.OnExtensionsReady()` one frame later, with `me` set
to the owner COMP. The extension must be promoted for this lookup to work.

- It is scheduled on **every** `BaseEXT.__init__` call, including reinit.
- With `defer_ready=False` it is never called.
- Make it idempotent.

## TouchDesigner hooks: onInitTD and onDestroyTD

`BaseEXT` does not define `onInitTD` or `onDestroyTD`. You can define them in
your subclass. TouchDesigner calls them as follows (see
[Extensions](https://docs.derivative.ca/Extensions)):

- TD reinitializes an extension when its source changes.
- `onInitTD(self)` is for setup after initialization.
- `onDestroyTD(self)` is for cleanup.
- Inside a COMP that [Embody](https://github.com/dylanroscover/Embody) rebuilds
  from a TDN file, `onInitTD` can run before the rebuild finishes, and can run
  more than once. Defer work, make it idempotent, and null-check child
  operators.

## The deferred postInit pattern

`ConfigLoaderEXT` uses this pattern. `postInit` is a naming convention. It is
not a TouchDesigner hook and not a BaseEXT method. The example schedules it with
[`run()`](https://docs.derivative.ca/Td_Module).

```python
# TD, extension
from td import run  # type: ignore
from td_tools import BaseEXT, ParTemplate, SeqTemplate


class ItemsExt(BaseEXT):
    network_generating = True

    def __init__(self, ownerComp):
        self.ownerComp = ownerComp
        # No structural work here.

    def onInitTD(self):
        run('args[0].postInit()', self, delayFrames=5)

    def postInit(self):
        page = next((p for p in self.ownerComp.customPages if p.name == 'Items'), None) \
            or self.ownerComp.appendCustomPage('Items')
        SeqTemplate('Item', help='One block per item.', blocks=[
            ParTemplate('Name', par_type='Str', default='', readOnly=True,
                        help='Stable item key.'),
        ]).createPar(page)
        BaseEXT.__init__(self, self.ownerComp, par_callback_on=True,
                         callback_dat_mode='package', defer_ready=False)
```

Until `postInit` runs, this instance has not run `BaseEXT.__init__`. Methods
such as `SuspendCallbacks()` and `HandleCustomParsChanged()` fail in that window
because their state does not exist yet. The generated DATs look the instance up
in storage and do nothing when storage holds `None`.

For the config loader's own version of this pattern, see [API-Config](API-Config).

## Reinitialization

Calling `BaseEXT.__init__` again on the same instance is supported. The
postInit pattern relies on it.

On reinit BaseEXT:

- Reuses existing generated DATs and writes their code and settings again.
- Removes decorator aliases whose target is gone and sets current ones.
- Clears the callback signature cache.
- Keeps an open `SuspendCallbacks()` block, and keeps the DATs off.
- Stores the instance again.
- Schedules `OnExtensionsReady` again when `defer_ready=True`.

It does **not** remove properties from the class. Values you stored on `self`
stay unless your code resets them.

## Storage and project save

BaseEXT calls:

```python
ownerComp.store('td_tools_base_ext', self)
ownerComp.storeStartupValue('td_tools_base_ext', None)
```

TD saves COMP [storage](https://docs.derivative.ca/OP_Class) (`store`, `fetch`
and `storeStartupValue`) with the project. It cannot restore an extension
instance, because the class lives in a DAT module. When one value cannot be
restored, TD drops every storage key that has no startup value. The `None`
startup value avoids that.
After a project loads, the key holds `None` until the extension initializes.

If your project code stores an extension instance, pair it with
`storeStartupValue(key, None)` too.

Read the instance with `fetch(key, None, search=False)`. Without
`search=False`, `fetch` also searches parent COMPs.

```python
# TD, script (Text DAT next to the owner COMP named demo)
ext = op('demo').fetch('td_tools_base_ext', None, search=False)
debug(ext)
```

## Structural changes

For a generator, set the class attribute `network_generating = True` and
assign `self.ownerComp` first. The [sequence guard](API-Sequences#guarding-sequence-changes-during-initialization)
raises `SequenceInitError` if the marked extension attempts structural work
through the sequence helpers during construction.

1. **Suspend callbacks.** Wrap structural changes in
   `with self.SuspendCallbacks():`. The outer exit refreshes properties and
   selectors. See [SuspendCallbacks](API-BaseEXT#suspendcallbacks).
2. **Not inside a parameter callback.** Do not change sequence structure from
   inside a parameter callback. Defer to a later frame with
   `run(..., delayFrames=1)`.
3. **Remove binds first.** Remove external binds and references to blocks that
   will be destroyed or reindexed. `SyncSequenceFromNames(pre_destroy=...)` runs
   just before each removal.
4. **Check clones.** Call [`clone_guard_reason()`](API-Clone-Guards#clone_guard_reason)
   before structural work that has no built-in guard.
5. **Not in `__init__` for generators.** An extension that generates networks
   must not create or sync its controller sequence in `__init__`. Defer it to
   `postInit`.
6. **Keep live steps separate.** Do not initialize, change sequence structure,
   inspect recursively and save in one burst.
7. **No `destroyCustomPars()` for setup.** Do not use it as an initialization or
   migration strategy.

```python
# TD, extension
from td_tools import SyncSequenceFromNames

def ApplyNames(self, names):
    with self.SuspendCallbacks():
        report = SyncSequenceFromNames(
            self.ownerComp.seq.Item, names,
            pre_destroy=lambda block, key: debug('removing', key),
        )
    debug(report)
```

## TDN and TOX externalization

- **Generated DATs.** BaseEXT tags generated COMPs `tdxn_exclude` and generated
  script DATs `tdxn_exclude:dat_content`. [Embody](https://github.com/dylanroscover/Embody)
  does not save their script text. After Embody rebuilds an owner from a `.tdxn`
  file, reinitialize the extension so BaseEXT writes the code again.
- **Exclusion depends on depth.** A whole-COMP exclusion only removes direct
  children of the export root. A deeper excluded COMP keeps its shell, with a
  warning.
- **Use TOX for generator controllers.** Do not TDN-externalize a controller
  whose extension creates or syncs its own sequence to drive generated networks.
  Use TOX. Rebuilding such a controller from TDN can corrupt its sequence
  blocks and crash TouchDesigner.
- **Start extensions on load.** Persisted controller COMPs that hold extensions
  should set `initextonstart=True` (the *Init Extensions On Start* option on the
  [Base COMP](https://docs.derivative.ca/Base_COMP) Extensions page). Check that
  startup is clean before calling extension methods.
- **Keep lasting state outside the rebuild.** A TDN rebuild deletes and recreates
  the COMP's children. Keep state in the COMP's own storage or in an ancestor.

## Clones

`BaseEXT.__init__` never refuses to run because of clones. It warns when the
owner is an armed [clone](https://docs.derivative.ca/Clone) or has armed clones,
then initializes normally. Each
clone gets its own instance in its own storage, so callbacks stay separate.
Structural changes on a master still reach its armed clones in the same frame.
See [API-Clone-Guards](API-Clone-Guards).

## Teardown

BaseEXT has no teardown method.

- Generated DATs stay after the extension is removed or reinitialized.
- `par_callback_on=False` on reinit turns the DATs off. It does not delete them.
- The sibling helper `<owner>_tdtools_callbacks` lives in the owner's parent
  network. Delete it yourself if you no longer want it. Check that it is gone
  after you delete the owner.
- Properties stay on the class until Python reloads the module.

If you need cleanup, add `onDestroyTD` to your subclass.

## Checklist

- [ ] Parameters exist before `BaseEXT.__init__`, or you call `HandleCustomParsChanged()` after.
- [ ] Every custom parameter has `help=` and `default=`.
- [ ] `OnExtensionsReady` and `postInit` are idempotent.
- [ ] Structural changes run inside `SuspendCallbacks()`, outside parameter callbacks.
- [ ] Sequence sync runs with `clone_guard=True` unless you checked clones another way.
- [ ] Generator controllers use TOX and defer sequence setup.
- [ ] Any extension instance you store has a `None` startup value.
