# Another Dynamics — Pack Developers Documentation

This wiki documents **datapack APIs**, tags, config, and version gates for pack makers and integrators. It is **not** a player guide (see the CurseForge / Modrinth description for that).

Authors: [Unfamily](https://github.com/unfamily), Iskandert · [Another-Mod-Dev-Team](https://github.com/Another-Mod-Dev-Team) · Loader: **NeoForge only**.

## Notices

| Minecraft | Mod version | Notes |
|-----------|-------------|--------|
| **1.21.1** | **1.1.0.0.0** | Mekanism gas/heat and Pipez Retriever import work when those mods are present. Draconic Evolution OP Energy supported on energy ducts (auto-surge). |
| **26.1.2** | **1.0.0.0.0** | Mekanism gas/heat are **live** via the [Mekanism: Version Locked](https://www.curseforge.com/minecraft/mc-mods/mekanism-version-locked) fork (same `modId` and API packages as upstream 10.8.0); Pipez Retriever import stays soft-dep. |

- **1.20.1 and older** are not supported.
- Reload: vanilla `/reload` reloads `data/*/load/**/*.json` duct and module definitions.
- Typo aliases in JSON are accepted where noted (`disabled_feathures`, `connect_with_compatbile`, `declare_upgrade`, `special:upgrades` → `special:modules`).

## Load pipeline

| Pipeline | Scanned path | Purpose |
|----------|--------------|---------|
| **Load data** | `data/<namespace>/load/**/*.json` | `another_dynamics:declare_duct`, `another_dynamics:declare_module` |

Builtin examples:

- `data/another_dynamics/load/duct/*.json`
- `data/another_dynamics/load/module/increment_module_*.json`

Any namespace under `load/` is scanned; folder names are arbitrary (`duct` / `module` are conventions only).

## Table of Contents

1. [Declare Duct](Declare-Duct)
2. [Declare Module](Declare-Module)
3. [Tags and Compatibility](Tags-and-Compatibility)
4. [Configuration](Configuration)

## Index

| Page | `type` / topic | Typical location |
|------|----------------|------------------|
| [Declare Duct](Declare-Duct) | `another_dynamics:declare_duct` | `data/<ns>/load/**/*.json` |
| [Declare Module](Declare-Module) | `another_dynamics:declare_module` (legacy `declare_upgrade`) | `data/<ns>/load/**/*.json` |
| [Tags and Compatibility](Tags-and-Compatibility) | Item tags, wrench, facades, Mek/Pipez gates | `data/*/tags/…` + Java flags |
| [Configuration](Configuration) | Common config `dev` / `logistics` | `another_dynamics-common.toml` |

## Builtin transport kinds (`can_transport[].dec`)

| `dec` | Meaning |
|-------|---------|
| `item` | Items |
| `fluid` | Fluids (mB) |
| `forge_energy` | Forge Energy (FE) |
| `mek_gas` | Mekanism chemical (skipped if Mek chemical API unavailable / gated) |
| `mek_heat` | Mekanism heat (skipped if Mek heat API unavailable / gated) |
| `unknown_flux` | Unknown Flux via Iskandert's Library (skipped without `iska_lib`, or while the definition's `activation_code` is not activated) |

## Transport rays (energy / heat / Unknown Flux)

Energy, heat and Unknown Flux transfers render as **camera-facing translucent beam quads** along the
duct path instead of particle spam (big client FPS/TPS win). Config category `rays` →
`400_rayRenderStyle`:

| Value | Behavior |
|-------|----------|
| `beams` (default) | Client-side translucent beams, no particles |
| `particles` | Legacy per-segment particle spawns (laggy) |
| `off` | No visuals; the server also stops sending ray packets |

## Auto-surge (energy form conversions)

A `declare_duct` JSON may declare a top-level `"auto_surge"` array; the duct then converts energy
forms on its faces after the plain-FE pass:

| Form | Availability | Rate |
|------|--------------|------|
| `op_energy` | 1.21.1 only (Draconic Evolution) | 1:1 with FE (`IOPStorage` soft-probe, FE fallback) |
| `zaps` | Both versions (FTB Industrial Contraptions) | Reflection on `ZapFEConversion.rate()`, fallback `energy_conversion.500_zapsFeRateFallback` |

**Builtin duct JSONs do not declare `op_energy` / `zaps`** — they are reserved for third-party
datapacks. See [Declare Duct](Declare-Duct) for the JSON syntax.

## Activation codes (`activation_code`)

Optional top-level string on `declare_duct`. While the code is not activated, the definition's
`unknown_flux` transport kind is suppressed (placed ducts degrade with the existing fallback).
Activation sources:

1. **Java API** — any mod: `DuctActivationRegistry.requestActivation("code")` (case-insensitive).
2. **Datapack** — `data/<ns>/load/duct_activation/*.json`:
   `{ "code": "...", "mods": ["modid", ...], "mods_logic": "all" | "any" }`
   (the `mods` gate is re-evaluated on every `/reload`).

## Shipped balance (overview)

- Ducts: item, fluid, flux ("Redstone Flux Duct" since the rename), gas, heat, universal.
- Node modes include the hybrid **Retriever/Filter** (`mode:retriever_filter`): retrieving pull plus
  filter-gated passive insertion on the same face, with its own hybrid filter bank lists
  (`list:retriever_filter:<bank>:<suffix>`).
- Increment modules **I–V** (`inc_module_0` … `inc_module_4`), including heat `quantity` / rate modifiers on `heat_duct` (`module_slots: 1`). On 1.21.1, energy modules also accept `for: "op_energy.*"` modifiers (Draconic).
- Energy face buffers are **64-bit** on 1.21.1 (older saves migrate automatically; NBT keeps legacy
  integer keys as fallback).
- Feature restrictions are enforced end-to-end: locked filter lists / channel (greyed out in the GUI), first-usable routing defaults, replacement rejected with `another_dynamics.duct_replace.features_locked` when features would be locked, and shift-click falling back to normal placement (project-convert chain only during an active replace session). Optional `title` field overrides the node screen title (lang key or literal). See [Declare Duct](Declare-Duct).
