# Another Stages

> **Under construction** — packdev docs are incomplete and may change.  
> **Version:** `1.1.0.0.0` — NeoForge / Minecraft **26.1.2** and **1.21.1**.

Stage gating for pack developers (items, blocks, recipes, GUIs, dimensions, and more).

**Requires:** [Iskandert's Library](https://www.curseforge.com/minecraft/mc-mods/iskanderts-library) **1.16.0.0.0+** + Another Config Manager.

> **Stage system:** stages themselves live in **Iskandert's Library**, which stores the stage data (player / team / world) and provides the base commands (`/iska_lib_stage`). Another Stages builds on that base and adds the gating (items, recipes, blocks, GUIs) and packdev APIs. Library works on its own without Another Stages, and its stages are also used by features of other mods.

## Heritage

Stage gating did **not** start here, but before Another Stages it covered only **stage items** and **stage actions**, as **JSON only** (no KubeJS, no recipe / block / GUI locks):

1. **Iskandert's Utilities** — original JSON datapack types `iska_utils:stage_item` and `iska_utils:stage_actions`. Historical pages: [Stage-Items](#/iskandert-utilities/Stage-Items) (and other `Stage-*` on the [Utils wiki](#/iskandert-utilities/Home)).
2. **Iskandert's Library** — shared stage registry / CRUD (`/iska_lib_stage`), free `load/` paths + `iska_lib:` type aliases (**Library `1.12.0.0.0+`**).
3. **Another Stages** — takes over item gating when installed (Library skips its item handler to avoid double-filter) and adds new gating for recipes, blocks and GUIs, plus KubeJS APIs. Pre-AS JSON `type` values still work under any `data/<ns>/load/**`.

> **Backward compatibility is JSON only.** Old `iska_utils:` / `iska_lib:` JSON files keep working, but there was never a KubeJS API for stages in Utilities or Library: KubeJS stage scripts (managers, recipe / block / GUI locks) require **Another Stages**.

Stage **CRUD** (add/remove/list/…) stays on Library. **JSON stage actions** are documented here: [Stage-Actions](Stage-Actions). This mod adds gating + packdev APIs (Kube managers, JEI, …).

Kube **runtime** (`stageChanged`, mutators, `registerStage`, `call_action` **JSON ONLY**): **[Stage-Runtime](Stage-Runtime)**.  
Kube **method catalog** (`AnotherStages.playerHasStage` / `addPlayerStage` / … + classic JS `if`/`for`/`while`): **[Kube-Stage-API](Kube-Stage-API)**.

## Packdev docs

Prefer **KubeJS** `AnotherStagesEvents.restrictions(e => { e.items… / e.recipes… / e.blocks… / e.guis… / e.claims… / e.dimensions… })` in `server_scripts`. Legacy top-level `AnotherStages.items` / `.recipes` / `.blocks` / `.guis` / `.claims` / `.dimensions` still work. Datapack JSON remains fully supported. Stage **queries + mutators** (`AnotherStages.playerHasStage` / `addPlayerStage` / …) and `registerStage` — see the centralized **[Kube-Stage-API](Kube-Stage-API)** (classic JS control flow) and [Stage-Runtime](Stage-Runtime). React to stage add/remove with `AnotherStagesEvents.stageChanged` ([Stage-Runtime](Stage-Runtime)). Restriction fluent `.logic*` / `.when` remain valid on Stage-Items and siblings.

**Datapack tip:** any folder under `data/<ns>/load/` is fine if `"type"` matches; recommended subfolders are conventions only. Bundle many rules in one JSON (`restrictions` array). Library `bootstrap.datapack_paths` (KubeJS / Open Loader / Global Packs / zips) are scanned at bootstrap.

- [Kube Stage API](Kube-Stage-API) — centralized `AnotherStages.*` methods; usable in any server script; `if`/`for`/`while` examples per method and per event
- [Stage Runtime](Stage-Runtime) — `stageChanged`, mutators, `registerStage`, `call_action` **JSON ONLY**
- [Stage Actions](Stage-Actions) — JSON actions run on stage add/remove (`iska_utils:stage_actions`)
- [Stage Items](Stage-Items) — managers → datapack → queries (migrated from Utils / Library)
- [Stage Curios](Stage-Curios) — Stage Bundle + curio stage runtime (requires Curios)
- [Stage Recipes](Stage-Recipes) — [full support](Stage-Recipes#compatibility-list-full-support)
- [Stage Blocks](Stage-Blocks)
- [Stage Guis](Stage-Guis) — menu open / force-close / slots
- [Stage Claims](Stage-Claims) — stage lock inside Library admin claims
- [Stage Dimensions](Stage-Dimensions) — Since **1.1.0.0.0**; portal cancel, eject, optional `fallback`, Kube stay-timer / visit examples
- [Stage Spells](Stage-Spells) — Since **1.1.0.0.0**; cast / inscribe / learn locks for Iron's Spells (1.21.1), Ars Nouveau (1.21.1), Ars Magica: Legacy (26.1.2); `block_cast` / `strip_cast`, `block_encoding`, `e.spells` Kube
- [Overlapping restrictions](Overlapping-Restrictions) — when several rules match the same target: resolution flow + `.priority`
- [Stage Generator](Stage-Generator) — in-game Menu (`/another_stages edit`) → fixed JSON/Kube files (+ known stages catalog)

| Version | Support Status |
|--------|---------------|
| 26.1.2 | Supported |
| 1.21.1 | Supported |
| 1.20.1 | Not Supported |
| Older Versions | Not Supported |

**26.1.2 vs 1.21.1:** same packdev JSON/Kube surface on both lines. Internals differ where Neo 21.1 / recipe APIs differ (e.g. result lookup via `HolderLookup.Provider`).

### Feature matrix (mod `1.1.0.0.0` on 26.1.2 and 1.21.1)

| Area | Notes |
|------|--------|
| Items | Migrated Utils→Library→AS; managers + JSON; AS adds `recipe_viewer`, `hide_item_name` / `hidden_item_name`, `cases`/`other_case` (+ `inventory`, `case_armor`, `case_curio`), `can_pickup`, `bundle_pickup` |
| Curios | Stage Bundle (`another_stages:stage_bundle`, any Curios slot, no GUI, unbounded, right-click release, releasable overlay in inventory GUI only, creative tab + always visible in JEI) + curio stage runtime on **any** item id. 26.1.2 and 1.21.1. See [Stage-Curios](Stage-Curios). |
| Recipes | New in AS (Library bridge API); managers + JSON matchers; JEI hide/overlay. Forestry CE Worktable + machines: **1.21.1 only**. Integrated Dynamics machines + Integrated Crafting: Since **1.1.0.0.0** on 26.1.2 and 1.21.1. Thaumaturge + Neo Vitae: **26.1.2 and 1.21.1**. Ars Nouveau + Astral Sorcery: **1.21.1 only**. Cooking for Blockheads + Ex Deorum: **26.1.2 and 1.21.1**. Immersive Engineering + Industrial Foregoing + Create: Central Kitchen: **1.21.1 only**. Occultism: **26.1.2 and 1.21.1**. Ars Magica: Legacy: **26.1.2 only**. Ars Elemental + Let's Do (Vinery / Bakery / Brewery / Candlelight / Meadow / Farm & Charm): **1.21.1 only**. Draconic Evolution fusion + Ad Astra + original NauTec: **1.21.1 only**. Nautec 2 + Stellaris + PneumaticCraft: Repressurized: **26.1.2 and 1.21.1**. Apotheosis + Forbidden & Arcanus + Botania Revived: **26.1.2 and 1.21.1**. Actually Additions: **1.21.1 only**. Just Dire Things + Just Dyna Things: **26.1.2 and 1.21.1**. Mystical Agradditions inherits Mystical Agriculture machines. Ars Technica Create-recipe glyphs: **1.21.1 only** ([full support](Stage-Recipes#compatibility-list-full-support)) |
| Blocks | New in AS; managers + JSON; `mimic` + `camouflage`; Jade; `stop_tick` (dangerous opt-in) |
| Guis | New in AS; managers + JSON; close on open; slot gates |
| Claims | Stage lock on Library admin claim ids; JSON `stage_claim` + Kube `event.claims`; command bind `/iska_lib_claim rule` and `/another_stages claim rule` |
| Dimensions | Since **1.1.0.0.0**. Stage lock on dimension ids; portal cancel, 5–30s origin return, optional `fallback` dim, overworld last resort; JSON `stage_dimension` + Kube `event.dimensions`; `AnotherStages.returnFromDimension` for stay timer / max visits (Kube examples on `dimensionEntered`) |
| Spells | Since **1.1.0.0.0**. Stage lock on spells / spell parts; JSON `stage_spell` + Kube `event.spells`; `block_cast` (whole cast cancel) vs `strip_cast` (locked parts removed, AN only), `block_encoding` (inscribe / learn / machine ops). Iron's Spells 'n Spellbooks (cast + Inscription Table + Alchemist Cauldron + Arcane Anvil + Scroll Forge) and Ars Nouveau (parts + Scribes Table): **1.21.1 only**. Ars Magica: Legacy (parts, strip degrades to block): **26.1.2 only**. See [Stage-Spells](Stage-Spells). |
| Overlapping rules | Shared `priority` / `.priority(n)` — [Overlapping-Restrictions](Overlapping-Restrictions) |
| Stage Generator | `/another_stages edit` (+ Library `edit` if AS); Menu+ghost+tables; fixed-path JSON/Kube save; known-stages catalog |
| Jade | Optional; stage_block mimic/unknown + stage_item rename/hardcore |
| Hardcore item | `another_stages:stage_locked_hardcore` always hidden from JEI/EMI/REI |
| Kube binding | `AnotherStages` only — full method list [Kube-Stage-API](Kube-Stage-API) |
| Stage Runtime | `stageChanged`, mutators, `registerStage(type,id)`, `call_action` **JSON ONLY** — [Stage-Runtime](Stage-Runtime) |

## Contributing

Pull requests that integrate **additional mods** into recipe/process path coverage are **greatly appreciated**. Merged work will be **credited** to the contributor. Issue requests still help prioritize what lands next; PRs that ship a working gate (and docs on [Stage-Recipes](Stage-Recipes) when relevant) are especially welcome.

## Commands

Stage CRUD stays in Library: `/iska_lib_stage …`  
Another Stages mirror: `/another_stages …` (same CRUD via redirect)  
Manual stage actions (**JSON ONLY**): `/iska_lib_stage call_action …` and `/another_stages call_action …` — see [Stage-Runtime](Stage-Runtime)  
Stage Generator GUI: `/another_stages edit` (and `/iska_lib_stage edit` when AS is installed) — see [Stage Generator](Stage-Generator)  
World areas / maps / chunkload / explosion flags: Library `/iska_lib_claim` and mirror `/another_stages claim` — see [Claims](#/iskandert-utilities/Claims)  
Stage lock on those claims: [Stage-Claims](Stage-Claims)
