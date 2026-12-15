# td-tools

Python helpers for TouchDesigner extension development. Start with installation,
then build a small extension and add the modules you need.

## Start here

1. [Install td-tools](Installation).
2. [Set up VS Code completion](VS-Code-Setup).
3. [Write an extension with BaseEXT](API-BaseEXT).
4. [Run the examples](Examples).

This wiki documents td-tools v0.8.1.

## API reference

- [BaseEXT](API-BaseEXT): properties, callbacks, generated DATs, and controls.
- [Callback declarations](API-Callbacks): named handlers and decorators.
- [Parameter templates](API-Parameters): create or refresh parameter schemas.
- [Sequences](API-Sequences): observe and synchronize keyed blocks.
- [Clone guards](API-Clone-Guards): inspect clone relationships before mutation.
- [Config loading](API-Config) and [config state](API-Config-State).
- [PresetMixin](API-PresetMixin), [PresetLibrary](API-PresetLibrary), and
  [adapters and transactions](API-Preset-Adapters).
- [NoNodeMixin](API-NoNodeMixin): route CHOP, DAT, parameter, and keyboard events.
- [Parameter repair](API-Parameter-Repair): inspect and clear broken references.
- [Call tracing](API-Call-Tracing): diagnose supported public calls.
- [Typing stubs](API-Typing-Stubs) and [workspace setup](API-Devtools).
- [Offline mock](API-Offline-Mock): test Python logic without TD.
- [API coverage inventory](API-Coverage): all documented public symbols.

## Build with an agent

Choose a walkthrough for a copyable prompt, the corresponding skill and the expected result.

- [Parameter controller](Skill-parameters)
- [Callback counter](Skill-callbacks)
- [Visual presets](Skill-presets)
- [CHOP events](Skill-nonode)
- [Sequence generator](Skill-sequence)
- [Environment configuration](Skill-config)

## Guides

- [Extension lifecycle](Guide-Extension-Lifecycle).
- [Examples](Examples).
- [Attribution](Attribution).

Source and tests: [td-tools repository](https://github.com/davispolito/td-tools-public).
