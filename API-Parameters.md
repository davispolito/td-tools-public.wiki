# API: Parameters

`ParTemplate` and `SeqTemplate` describe
[custom parameters](https://docs.derivative.ca/Custom_Parameters) as data and
create them on a custom page.

```python
from td_tools import ParTemplate, SeqTemplate
```

Source: [`src/td_tools/parhelper.py`](https://github.com/davispolito/td-tools-public/blob/v0.8.1/src/td_tools/parhelper.py)

Runtime labels (**Offline**, **TD, extension**) mean the same as on
[API-BaseEXT](API-BaseEXT#how-to-read-the-examples). Offline examples use
`td_tools.td_mock`.

## Contents

- [ParTemplate](#partemplate)
  - [Supported par_type values](#supported-par_type-values)
  - [createPar](#createpar)
  - [createPars](#createpars)
  - [ensurePar](#ensurepar)
  - [ensurePars](#ensurepars)
- [SeqTemplate](#seqtemplate)
  - [SeqTemplate.createPar](#seqtemplatecreatepar)
- [Good practice](#good-practice)
- [Internal helpers](#internal-helpers)

## ParTemplate

```python
ParTemplate(
    name,
    par_type="Float",
    label=None,
    default=None,
    min=None,
    max=None,
    normMin=None,
    normMax=None,
    clampMin=<omitted>,
    clampMax=<omitted>,
    menuNames=<omitted>,
    menuLabels=<omitted>,
    size=1,
    help=None,
    readOnly=None,
)
```

A dataclass. Fields can be passed by position or keyword.

| Field | Default | Meaning |
|---|---|---|
| `name` | required | Parameter name. TD requires an uppercase first letter, then lowercase letters and digits. |
| `par_type` | `"Float"` | Type name, case-insensitive. See [Supported par_type values](#supported-par_type-values). |
| `label` | `None` | Label in the parameter dialog. |
| `default` | `None` | A scalar applies to every member. A tuple or list must have one value per member. |
| `min`, `max` | `None` | Range limits. |
| `normMin`, `normMax` | `None` | Slider range. On creation they default to `min` and `max` when those are set. |
| `clampMin`, `clampMax` | omitted → `False` | Hard limits. ParTemplate remembers whether you passed them. |
| `menuNames`, `menuLabels` | omitted → `[]` | Menu items. Labels default to names. |
| `size` | `1` | Member count for `Float` and `Int`. See below. |
| `help` | `None` | Tooltip text. |
| `readOnly` | `None` | `True` or `False` sets the flag. `None` leaves it alone. |

There is no `startSection` field. Set `par.startSection = True` on the created parameter.

**Size rules.** `size` must be a positive `int`. `XY`, `UV` (2), `XYZ`, `UVW`,
`RGB` (3), and `XYZW`, `RGBA` (4) accept `size` 1 or their fixed size and always
create that many members. Types other than `Float` and `Int` accept only `size=1`.
A bad size raises `ValueError` from the create and ensure methods, before any write.

**Construction** does no TD work and does not raise. Runtime: Offline and TD.

### Supported par_type values

| `par_type` | Page method called |
|---|---|
| `Float`, `Int` | `appendFloat`, `appendInt` (with `size`) |
| `Str` or `String` | `appendStr` |
| `Menu`, `StrMenu` | `appendMenu`, `appendStrMenu` |
| `Toggle`, `Pulse`, `Momentary` | `appendToggle`, `appendPulse`, `appendMomentary` |
| `XY`, `XYZ`, `XYZW`, `UV`, `UVW`, `RGB`, `RGBA` | `appendXY` … `appendRGBA` |
| `File`, `Folder` | `appendFile`, `appendFolder` |
| `OP`, `COMP`, `CHOP`, `TOP`, `SOP`, `DAT`, `MAT` | `appendOP` … `appendMAT` |
| `Sequence` | `appendSequence`. Use [SeqTemplate](#seqtemplate) instead. |

If the page lacks the method, ParTemplate calls
`page.appendPar(name, label=..., par_type=..., size=...)` when the page has
one. The offline mock page has it. Otherwise it raises
`ValueError("Unsupported TouchDesigner parameter type: ...")`. `Sequence`
without `appendSequence` raises
`ValueError("Sequence parameters require page.appendSequence()")`.

### createPar

```python
createPar(page) -> Par | ParGroup | None
```

Creates the parameter if it does not exist. **Create-only.**

- **Returns:** whatever the native append method returns. In TouchDesigner the
  append methods return a [`ParGroup`](https://docs.derivative.ca/ParGroup_Class). The offline mock returns a [`Par`](https://docs.derivative.ca/Par_Class) for
  one-member types. Returns `None` when a custom parameter or group named `name`
  already exists on the page's owner. The existing parameter is not changed.
  This check needs `page.owner`; without it, the append method decides.
- **Raises:** `ValueError` for bad size, default count or type.
- **Side effects per new member:** sets menu names and labels first (TD drops a
  `.val` that is not in the menu), then `.val` and `.default`, `min`, `max`,
  `normMin`, `normMax`, `clampMin`, `clampMax`, `help` (only if not empty) and
  `readOnly` (only if not `None`).
- **Runtime:** Offline and TD.

**Example (Offline):**

```python
from td_tools import ParTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Settings')
speed = ParTemplate('Speed', par_type='Float', label='Speed', default=1.0,
                    min=0.0, max=10.0, clampMin=True,
                    help='Playback speed multiplier. 1.0 is normal speed.').createPar(page)
print(speed.eval(), speed.min, speed.normMax, speed.clampMin, speed.clampMax)
print(ParTemplate('Speed', default=2.0, help='Speed.').createPar(page))
mode = ParTemplate('Mode', par_type='Menu', menuNames=['off', 'on'],
                   menuLabels=['Off', 'On'], default='on',
                   help='Output mode. Off mutes the output.').createPar(page)
print(mode.eval(), mode.menuLabels)
```

Expected output:

```text
1.0 0.0 10.0 True False
None
on ['Off', 'On']
```

```python
# TD, extension
page = self.GetPage('Settings')
pars = ParTemplate('Speed', default=1.0, help='Playback speed multiplier.').createPars(page)
if pars:
    pars[0].startSection = True
```

### createPars

```python
createPars(page) -> list[Par]
```

Same as `createPar`, but returns the individual `Par` members. Returns `[]`
when the parameter already exists. Same errors and side effects.

```python
# Offline, continuing the example above
group = ParTemplate('Offset', par_type='Float', size=2, default=0.0,
                    help='Offset in X and Y.').createPars(page)
print([p.name for p in group])
print(ParTemplate('Offset', size=2, help='Offset.').createPars(page))
# ['Offsetx', 'Offsety']
# []
```

The member names come from the mock. TD chooses the real suffixes.

### ensurePar

```python
ensurePar(page) -> Par | ParGroup
```

Creates the parameter, or refreshes its declared metadata if it exists. Calls
`ensurePars(page)`. Returns the single `Par`, or the `ParGroup` when there is
more than one member. Same errors as `ensurePars`.

### ensurePars

```python
ensurePars(page) -> list[Par]
```

Creates the parameter when missing. When it exists, it refreshes metadata and
returns the live members.

**Finding the parameter.** It looks for custom parameters whose tuplet name
equals `name`, on **any** page of the owner. The `page` argument is used only
for creation.

**What a refresh writes.** Only fields you declared:

- `label`, `help`, `min`, `max`, `normMin`, `normMax`, `readOnly` when not `None`.
  An empty `help=""` is written.
- `clampMin`, `clampMax` only when you passed them.
- `default` when not `None`. This sets `.default` only, never `.val`.
- Menu names and labels when you passed them. Passing names without labels
  sets labels to the names.

It **never** writes the value, mode, expression, bind, export, page or order.
It writes a field only if the value differs. It turns clamps off before other
writes and turns them on last.

**Raises, before any write:**

| Error | When |
|---|---|
| `TypeError('ensurePars requires a parameter page with an owner')` | `page` has no `owner`. |
| `ValueError('Parameter name collision: ...')` | No tuplet has the name, but a single member does (for example `Posx`). |
| `ValueError('Parameter group size mismatch ...')` | Member count differs. |
| `ValueError('Parameter style mismatch ...')` | The style is not compatible. `RGB` accepts RGB or RGBA, `XY` accepts XY or XYZW, `XYZ` accepts XYZ or XYZW, `UV` accepts UV or UVW, `String` accepts Str. |
| `ValueError('Menu label count mismatch ...')` | Name and label lists differ in length. |
| `ValueError('Menu metadata would change selected item ...')` | For `Menu`: new names drop the current item or change its index. |
| `ValueError('Invalid menu default ...')` | For `Menu`: the default is not a valid name or index. |
| `ValueError('Metadata would clamp live value ...')` | An active clamp would cut the current value. |
| `ValueError('Invalid range ...')` | `min` is greater than `max`. |
| `ValueError('Default member count ...')` | A tuple or list default has the wrong length. |

**Callbacks.** Metadata writes can trigger TD callbacks. Wrap calls in
[`SuspendCallbacks()`](API-BaseEXT#suspendcallbacks) when that matters.
Runtime: Offline and TD.

**Example (Offline):**

```python
from td_tools import ParTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Settings')
ParTemplate('Speed', default=1.0, help='Speed.').createPar(page)
speed = ParTemplate('Speed', label='Rate', max=20.0,
                    help='Rate multiplier.').ensurePar(page)
print(speed.label, speed.max, speed.eval())
for bad in (ParTemplate('Speed', par_type='Int', help='x'),
            ParTemplate('Speed', max=0.5, clampMax=True, help='x')):
    try:
        bad.ensurePar(page)
    except ValueError as exc:
        print(exc)
```

Expected output:

```text
Rate 20.0 1.0
Parameter style mismatch for Speed: declared Int, found Float; refusing replacement
Metadata would clamp live value for Speed
```

## SeqTemplate

```python
SeqTemplate(name, blocks, label=None, help=None, numBlocks=1)
```

A dataclass that describes a native TouchDesigner parameter
[sequence](https://docs.derivative.ca/Sequence_Class).

| Field | Meaning |
|---|---|
| `name` | Sequence name, for example `Item`. |
| `blocks` | List of `ParTemplate`, one per member of a block. |
| `label`, `help` | Applied to the sequence header parameter. |
| `numBlocks` | Block count on creation. Must be at least 1. |

Construction does no TD work. Runtime: Offline and TD.

### SeqTemplate.createPar

```python
createPar(page) -> Par | ParGroup | None
```

**When the sequence does not exist** (`owner.seq.<name>` is missing):

1. Creates the header with `ParTemplate(name, par_type="Sequence", label=label, help=help)`.
2. Calls `createPars(page)` for each block template.
3. Sets `sequence.blockSize = len(blocks)` and `sequence.numBlocks = numBlocks`.
4. Returns the header from step 1.

**When it exists:** compares member names. Both sides are lower-cased and the
sequence-name prefix is removed. If they match, returns `None` and changes
nothing, including `numBlocks`. If not, raises `ValueError`.

**Raises:**

- `ValueError("Sequence numBlocks must be at least 1")`.
- `ValueError("Sequence '<name>' schema mismatch: expected [...], found [...]")`.
- `ValueError("Sequence parameters require page.appendSequence()")` when the
  page has no `appendSequence`.
- `RuntimeError("Sequence member '<name>' was not created")` when a member name
  already exists on the owner.

**Side effects:** creates parameters and changes sequence structure. It has no
clone guard. See [API-Clone-Guards](API-Clone-Guards) and
[Guide-Extension-Lifecycle](Guide-Extension-Lifecycle#structural-changes) before
calling it on a live COMP.

**Example (Offline):**

```python
from td_tools import ParTemplate, SeqTemplate
from td_tools.td_mock import COMP

owner = COMP('demo')
page = owner.appendCustomPage('Items')
template = SeqTemplate('Item', label='Items', help='One block per item.', blocks=[
    ParTemplate('Name', par_type='Str', default='', readOnly=True, help='Stable item key.'),
    ParTemplate('Gain', default=1.0, help='Item gain.'),
])
header = template.createPar(page)
seq = owner.seq.Item
print(header.name, seq.numBlocks, seq.blockSize, [p.name for p in owner.customPars])
print(template.createPar(page))
try:
    SeqTemplate('Item', help='Items.', blocks=[
        ParTemplate('Name', par_type='Str', help='Item key.')]).createPar(page)
except ValueError as exc:
    print(exc)
```

Expected output:

```text
Item 1 2 ['Item', 'Item0name', 'Item0gain']
None
Sequence 'Item' schema mismatch: expected ['name'], found ['name', 'gain']
```

The block parameter names come from the mock.

## Good practice

Give every parameter help text and a default, and set a section break
(`startSection`) on the first parameter of each group. ParTemplate does not
enforce this. Pass `help=` and `default=` yourself, and set `startSection` on
the result.

## Internal helpers

| Name | Why it is internal |
|---|---|
| `_Omitted`, `_OMITTED` | Sentinel that records which clamp and menu fields you passed. |
| `ParTemplate._create`, `_append`, `_apply_common`, `_member_defaults`, `_size_for_type`, `_as_par_list` | Steps of creation. |
| `ParTemplate._declared` | Set of the clamp and menu fields you passed. |
| `SeqTemplate._validate_schema`, `_normalize_suffix`, `_schema_suffixes` | Schema comparison. |
