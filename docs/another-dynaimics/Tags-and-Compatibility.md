# Tags and Compatibility

## Item tags

### `#another_dynamics:increment_modules`

Members: `inc_module_0` … `inc_module_4`. Used for mutual exclusion in `incompatible_with` and creative/tooling groupings.

Path: `data/another_dynamics/tags/item/increment_modules.json`

### Wrench tags (common)

Any item in these tags can disconnect/reconnect duct arms like the Bulky Wrench:

- `#c:wrench`
- `#c:tools/wrench`
- `#c:wrenches`
- `#c:tools/wrenches`

## Cable Facades

Compatibility with Cable Facades covers: you can hide ducts behind facades from that mod. When you convert Project Duct into a real duct, the facade cover is kept and is not dropped as an item.

## Mekanism

| Feature | 1.21.1 | 26.1.2 |
|---------|--------|--------|
| Gas ducts / `mek_gas` | Live when Mek loaded | **Live** via the [Mekanism: Version Locked](https://www.curseforge.com/minecraft/mc-mods/mekanism-version-locked) fork (`modId="mekanism"`, API packages `mekanism.api.chemical.*` identical to upstream) |
| Heat ducts / `mek_heat` | Live when Mek loaded | **Live** via the same fork (`mekanism.api.heat.IHeatHandler` exposed through `Capabilities.HEAT`; AD adapts both the upstream `handleHeat(double)` and the 26.x `handleHeat(double, TransactionContext)` shapes) |

The fork keeps upstream mod id and API packages, so the soft-reflection gates resolve unchanged and
no `mods.toml` / package changes are needed. On 26.x the fork exposes `ChemicalStack` with
`amount()` (not `getAmount()`) and a `(Holder, int)` constructor — AD's compat handles both naming
schemes, so pack-facing behavior (tags, `ChemId` NBT) is identical across versions.

Builtin gas/heat `declare_duct` JSON still carries `neoforge:conditions` → `mod_loaded` `mekanism`. If Mek is missing, `mek_gas` / `mek_heat` `can_transport` rows are skipped with a warning.

## Iskandert's Library (`iska_lib`)

| Feature | 1.21.1 | 26.1.2 |
|---------|--------|--------|
| Unknown Flux duct transport (`dec: unknown_flux`) | Soft dep: skipped without `iska_lib` | Same |

Optional local JAR for compile/runtime dev; `neoforge.mods.toml` lists `iska_lib` as optional but requires **version 1.15.0.0.0 or newer** (`versionRange="[1.15.0.0.0,)"`) — older library builds refuse to load alongside AD. Transport rays are now **client translucent beams** by default (config `rays.400_rayRenderStyle`: `beams` / `particles` / `off`); the legacy `iska_lib:unknown_flux_hit` particle is only spawned when the style is `particles`. Ray tint default `#384994` (old tint `#2b576c`). No builtin AD duct JSON ships this lane in 1.3.0.1.0.

Radioactive chemical routing is controlled per duct entry via `move_radioactive`.

## Draconic Evolution / OP Energy (1.21.1)

| Feature | Behavior |
|---------|----------|
| OP storage soft integration | Probes `com.brandon3055.brandonscore.capability.CapabilityOP.BLOCK` (`IOPStorage`) reflectively; falls back to plain FE. 1:1 OP↔FE rate through the duct face buffers. |
| Module family | Modules with `for: "op_energy.*"` modify OP rate/quantity/speed like the FE family. |
| Buffers | Energy face buffers are 64-bit; old saves load via legacy NBT keys (`EnergyInBuf` / `EnergyBuf`) without loss. |
| Activation | Only on ducts declaring `"auto_surge": ["op_energy"]` (builtin JSONs do not declare it). Inert on 26.1.2 (no Draconic build). |

## FTB Industrial Contraptions (Zaps)

| Feature | Behavior |
|---------|----------|
| Zaps↔FE conversion | Rate resolved by reflection from `ZapFEConversion.rate()` when FTB IC is loaded; otherwise the AD config fallback `energy_conversion.500_zapsFeRateFallback` (default 4 FE per Zap). Only runs on ducts declaring `"auto_surge": ["zaps"]`. |

## Pipez

| Feature | 1.21.1 | 26.1.2 |
|---------|--------|--------|
| Whole-pipe → Settings Copier import | Soft dep | Soft dep |
| Pipez upgrade filter import | Soft dep | Soft dep |
| Pipez Retriever face mapping | When Retriever mod present | **`RETRIEVER_SUPPORT_ENABLED = false`** in `PipezPipeSettingsImport` |

Import is **one-way** (Pipez → Settings Copier). The mod never writes Pipez NBT from AD.

## Other soft deps

| Mod | Role |
|-----|------|
| **iska_lib** | Unknown Flux logistics + ray visuals (optional) |
| **Mekanism: Version Locked** (26.1.2) | Fork keeping upstream `modId`/API so gas+heat ducts run on 26.x (optional) |
| **Draconic Evolution + Brandon's Core** (1.21.1) | OP Energy soft integration via auto-surge (optional) |
| **FTB Industrial Contraptions** | Zaps conversion rate via auto-surge (optional) |
| **JEI** | Ghost ingredients into filter UI |
| **FTB Ultimine** | Mass-break only: same logical duct type on the same connected network (Project Duct: same scaffold network). Does **not** mass-place. |

## Hard dependencies

None beyond **NeoForge**.
