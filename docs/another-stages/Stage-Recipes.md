# Stage Recipes

| [KubeJS](#1-kubejs-preferred) | [JSON](#2-datapack-json) |
| --- | --- |

[← Home](Home) · [Overlapping restrictions](Overlapping-Restrictions) · [Full support ↓](#compatibility-list-full-support)

## What this system does

Another Stages can **lock recipes** so that:

1. **Craft / process does not succeed** while the rule applies (empty crafting result; furnace/campfire/crafter **never start** the cook; some machines are integrated directly through `RecipeBlockBridge` and refuse the recipe).
2. **JEI** can show a red wash + lock badge (`overlay`) or hide the recipe (`hide`).

Entry points for packdevs:

| Entry | Binding / type |
|-------|----------------|
| KubeJS (preferred) | `AnotherStagesEvents.restrictions(e => e.recipes.restrict()…)` in **`server_scripts`** |
| Datapack JSON | `"type": "another_stages:stage_recipe"` under any `data/<ns>/load/**/*.json` |

Library exposes `RecipeBlockBridge`; Another Stages registers as the provider when installed.

**Vanilla is fully supported** (see [Full support](#compatibility-list-full-support)). Mod coverage grows over time.

| Feature                                                   | Since                                   |
| --------------------------------------------------------- | --------------------------------------- |
| Library `RecipeBlockBridge` API                           | Library (some machines are integrated directly through it) |
| Datapack `another_stages:stage_recipe` + matchers         | Another Stages 1.0.0.0.0                   |
| KubeJS `AnotherStagesEvents.restrictions` → `e.recipes`   | Another Stages 1.0.0.0.0                   |
| `priority` / `.priority(n)` (overlap winner for JEI)      | Another Stages 1.0.0.0.0 (see [Overlapping-Restrictions](Overlapping-Restrictions)) |
| `recipe_viewer` / overlay corner / tooltips               | Another Stages 1.0.0.0.0                   |
| Optional action-bar (`feedback.recipe_blocked_actionbar`) | Another Stages 1.0.0.0.0                   |
| Integrated Dynamics machines + Integrated Crafting jobs | Another Stages 1.1.0.0.0 |
| Integrated Terminals crafting grid | Another Stages 1.1.0.0.0 |
| JEI recipe-id recovery for bare / wrapper viewer objects (26.1.2 synced `RecipeMap`; 1.21.1 Let's Do, delight addons, CBC block recipes, Flux dust dummy, AML skill JEI) | Another Stages 1.1.0.0.0 |
| Thaumaturge + Neo Vitae (26.1.2 and 1.21.1); Ars Nouveau + Astral Sorcery (1.21.1) | Another Stages 1.1.0.0.0 |
| Cooking for Blockheads + Ex Deorum + Industrial Foregoing (26.1.2 and 1.21.1); Immersive Engineering + Create: Central Kitchen (1.21.1) | Another Stages 1.1.0.0.0 |
| Occultism (26.1.2 and 1.21.1); Ars Magica: Legacy (26.1.2); Ars Elemental + Let's Do suite (1.21.1) | Another Stages 1.1.0.0.0 |
| Farmer's Delight stove family + MND Blazier + Expanded Delight Juicer + Brewin' And Chewin' Keg (1.21.1); catch-all addon fan types (Create: Garnished, Dreams n' Desires); Create: Diesel Generators; Ars Additions (1.21.1) | Another Stages 1.1.0.0.0 |
| Flux Networks (in-world dust bonk) + Create: Mechanical Extruder (1.21.1) | Another Stages 1.1.0.0.0 |
| Farmer's Delight **Stove** gate (26.1.2 — same `getCookingRecipe` wrap as 1.21.1; FD Neoforged) | Another Stages 1.1.0.0.0 |
| **TFMG Community Edition** (8 machine recipe types) + **Create Big Cannons** (3 block-recipe machines) (1.21.1) | Another Stages 1.1.0.0.0 |
| **Draconic Evolution** fusion crafting + **Ad Astra** machines + original **NauTec** (1.21.1); **NauTec 2**, **Stellaris**, **PneumaticCraft: Repressurized** (26.1.2 and 1.21.1) | Another Stages 1.1.0.0.0 |
| **Apotheosis** (+ Apothic Enchanting infusion), **Forbidden & Arcanus**, **Botania Revived** (26.1.2 and 1.21.1); **Actually Additions** (1.21.1) | Another Stages 1.1.0.0.0 |
| **Just Dire Things** + **Just Dyna Things** (26.1.2 and 1.21.1); **Mystical Agradditions** inheritance; **Ars Technica** Create-recipe glyphs (1.21.1) | Another Stages 1.1.0.0.0 |

---

## How a rule is evaluated (read this)

A rule fires only when **all** of the following hold:

1. **Matchers** — every **non-empty** matcher list on the rule must match (**AND**). Empty list = that matcher is ignored.
2. **Not excluded** — recipe id is not in `exclude_recipes`.
3. **Stages** — `stages` + `stages_logic` say the lock is active (`is: false` means “lock while the player/world/team does **not** have this stage”).

**Matchers (AND):**

| Matcher | Matches when… |
|---------|----------------|
| `recipes` | Recipe **registry id** is in the list (e.g. `minecraft:torch`), or `regex:<pattern>`, or `@modid` |
| `recipe_types` | Recipe’s **`RecipeType` registry id** is in the list (e.g. `minecraft:smelting`, `minecraft:crafting`) — **not** the serializer (`crafting_shaped` is wrong); also `regex:` / `@mod` |
| `outputs` | Recipe **result item** (from `Recipe.display()`) matches id / `#tag` / `@mod` / `regex:` |
| `inputs` | At least one placement ingredient item matches id / `#tag` / `@mod` / `regex:` |

**`regex:` entries:** prefix `regex:` then a Java regex. Matched with `Pattern.find()` on the **full id string** (e.g. `minecraft:glass`). Invalid pattern → that entry never hits (no crash). Example: `regex:minecraft:.*_ingot`. Same convention as `AnotherStages.playerHasStageMatching`.

**Wrong assumptions:**

- `outputs: ["minecraft:glass"]` alone → only recipes whose **result** is glass (e.g. sand→glass), **not** every furnace recipe.
- `recipe_types: ["minecraft:smelting"]` alone → **every** smelting recipe.
- `recipe_types` + `outputs` → smelting **and** that result (both required).

**Menus vs machines:**

| Context | Who is checked | Effect of a lock |
|---------|----------------|------------------|
| Crafting table / inventory craft / stonecutter / smithing / recipe book / Forestry Worktable / Thaumaturge Arcane Workbench / Ars Crafting Lectern / Cooking for Blockheads Cooking Table / Occultism Golden Bowl ritual start / Meadow Woodcutter / Farm & Charm Cutting Board / Bakery Blank Cake / Meadow Felting | **Player** opening the menu or interacting (`RecipeStageGate.isBlockedForPlayer`) | No result / cannot place recipe / process does not start |
| Furnace, smoker, blast furnace, campfire, crafter, most mod machines | **Machine process** (`isBlockedForMachine`; often **no owner**) | Recipe **must not start** (no cook progress) |
| Network autocraft (AE2 / RS / …) | **AE2:** grid owning player / action source. **RS:** requesting player UUID on interactive start; `placedByPlayerId` on Pattern Grid / Autocrafter / autonomous ensure; else `null` (world stages) | Encode refused + job/submit refused + stage toast / CraftError text (AE2); execute is a safety net |
| Integrated Dynamics Squeezer / Drying Basin / Mechanical variants | **Machine process** (`isBlockedForMachine`; often **no owner**). Manual Squeezer jump may have no owner | Recipe **must not start** (no squeeze / dry / progress). Insert stays allowed |
| Integrated Crafting jobs | Job **initiator UUID** when present; else `MachineOwners` on the crafting-interface cable; else `null` (world stages) | `insertCrafting` returns false: no override craft and no insert into the target machine. Job stays pending and retries after unlock |
| Integrated Terminals item crafting grid | **Player** using the terminal (`RecipeStageGate.isBlockedForPlayer`) | Result slot stays empty: preview, click, and shift-click cannot take the craft. Ingredients stay in the grid |
| Machines integrated via `RecipeBlockBridge` | Owner UUID when present; world stages without owner still apply | Machine refuses the recipe |

Anything that only crafts when a **player is interacting in a menu** (crafting table style) already uses the **player UUID** — no `MachineOwners` / owner attachment is required. Owner matters for **autonomous process** blocks (furnace-like), **network autocraft**, and bridge machines.

**No owner is normal** for many process machines. Missing owner does **not** skip stage locks there.

**Native owners (general rule):** if the mod already exposes a **UUID**, pass it to the bridge as-is (no conversion). Convert **only** when the format differs (e.g. AE2 ME player id → use `IGridNode.getOwningPlayerProfileId()` which is already UUID). Do not rewrite the mod’s stored data. Format adapters live in AS for now (`// TODO: move to Iskandert Library when Library is next updated`).

---

## 1. KubeJS (preferred)

Register **persistent** craft + JEI locks with **`AnotherStagesEvents.restrictions`** → `event.recipes.restrict()…` in **`server_scripts`**.

Do **not** use classic JS `if` / `for` / `while` to express recipe locks — that is the wrong tool for continuous gating. Runtime `if` + `AnotherStages.playerHasStage` / `addPlayerStage` is a **separate** special case (pack reactions / progression); see [Runtime stage API](#runtime-stage-api-special-case) and **[Kube-Stage-API](Kube-Stage-API)**.

```js
AnotherStagesEvents.restrictions(event => {
  event.recipes.restrict()
    .id('pack:bronze_smelting') // optional
    .logicAnd()
    .stages([
      { stage_type: 'player', stage: 'bronze_age', is: false },
    ])
    .recipes(['minecraft:iron_pickaxe'])
    .recipeTypes(['minecraft:smelting'])
    .outputs(['minecraft:iron_ingot'])
    .inputs(['#c:ores'])
    .excludeRecipes([])
    .viewerOverlay() // default; or .viewerHide()
    .overlayCorner('top_right')
    .tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
    .hideDefaultTooltips(false)
})
```

Calling `.restrict()` **enqueues** the builder; at end of script load (after the event posts) the rule is committed into the recipe gate (same pool as datapack rules).

If `.id(...)` is omitted → auto-id `another_stages:kjs/recipe/<fingerprint>` (collision → `_2`, `_3`, …).

### Restriction builder method reference

| Kube method | JSON field | Default | What it does |
|-------------|------------|---------|--------------|
| `.restrict()` | (starts a rule) | — | Creates one restriction builder and schedules commit on script flush. Without further matchers the rule matches nothing useful until you set stages + at least one matcher. |
| `.id('ns:path')` | (script rule key) | auto fingerprint id | Stable id for this script rule (reload/replace). Does **not** filter Minecraft recipes; only names the restriction. |
| `.priority(n)` | `priority` | `0` | When several stage-active rules match the same recipe, **higher wins** for exclusive JEI presentation (`recipe_viewer` / corner). Craft still blocks if **any** active rule matches. Tie → load order. Full flow → [Overlapping-Restrictions](Overlapping-Restrictions). |
| `.logicAnd()` | `stages_logic: "AND"` | AND if omitted | **All** stage conditions must match their `is` flag for the lock to apply. |
| `.logicOr()` | `stages_logic: "OR"` | — | **Any** one stage condition matching its `is` flag activates the lock. Recipe locks support **`AND` / `OR` only** — no `DEF_OR` / `DEF_AND` / `.when()` (those are [Stage-Items](Stage-Items#def_or-branches) only). |
| `.stages([...])` | `stages` | empty (= always apply if matchers hit) | List of `{ stage_type, stage, is }`. `stage_type`: `player` (default) \| `world` \| `team` (case-insensitive). **`is` default `false`** (lock while stage **missing**); `is: true` = lock while stage **present**. (Before AS/Library current: omitted `is` defaulted to `true` — footgun; now omitted = `false`.) |
| `.recipes([...])` | `recipes` / `recipe` | empty (ignored) | AND-filter: recipe registry ids that may be locked. Forms: exact id, `@mod`, `regex:pattern`. Example: `['minecraft:torch']`, `['regex:minecraft:.*_pickaxe']`. |
| `.recipeTypes([...])` | `recipe_types` / `recipe_type` | empty (ignored) | AND-filter: `RecipeType` ids (`minecraft:smelting`, `minecraft:crafting`, `minecraft:blasting`, …). Also `@mod` / `regex:`. Does **not** lock JEI category UIDs that are not recipe types. |
| `.outputs([...])` | `outputs` / `output` | empty (ignored) | AND-filter: result **item** id / `#tag` / `@mod` / `regex:`. Uses recipe display result, not “all recipes in a JEI tab”. |
| `.inputs([...])` | `inputs` / `input` | empty (ignored) | AND-filter: at least one ingredient item must match id / `#tag` / `@mod` / `regex:`. |
| `.excludeRecipes([...])` | `exclude_recipes` | empty | Recipe ids in this list are **never** locked by this rule (exact / `@mod` / `regex:`). |
| `.viewerOverlay()` | `recipe_viewer: "overlay"` | overlay | JEI: keep recipe visible; light red wash + corner lock badge. Does **not** by itself stop crafting (craft is always server-gated when the rule applies). |
| `.viewerHide()` | `recipe_viewer: "hide"` | — | JEI: hide the recipe from the lookup while the rule applies. Craft still blocked server-side. |
| `.overlayCorner('…')` | `overlay_corner` | `top_right` | Badge corner: `top_left` \| `top_right` \| `bottom_left` \| `bottom_right`. Only matters with overlay. |
| `.overlayTopLeft()` / `TopRight` / `BottomLeft` / `BottomRight` | same | — | Shortcuts for `.overlayCorner(...)`. |
| `.tooltip(Text…)` | (component tooltips) | none | Adds one Kube `Component` line on the JEI recipe / badge (in addition to string tooltips). Prefer `Text.translate` / `Text.of` for formatting. |
| `.tooltips([...])` | `tooltips` | empty | Replaces string tooltip list. Each string is a **lang key** (dotted, no spaces → translated) **or** a **literal** (not translated). Non-empty custom tips replace the default “Recipe locked until stage …” line. |
| `.hideDefaultTooltips(bool)` | `hide_default_tooltips` | `false` | `true` = clear JEI’s own recipe tooltips before AS tips are applied. |

[Full support ↓](#compatibility-list-full-support)

---

## 2. Datapack (JSON)

| Root | Value |
|------|--------|
| `type` | Must be `another_stages:stage_recipe` |
| Path | Any `data/<namespace>/load/**/*.json` (folder `another_stages_recipes/` is optional convention) |
| Shape | Prefer one file with many objects in `restrictions` |

```json
{
  "type": "another_stages:stage_recipe",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "recipes": ["minecraft:iron_pickaxe"],
      "recipe_types": ["minecraft:smelting"],
      "outputs": ["minecraft:iron_ingot"],
      "inputs": ["#c:ores"],
      "exclude_recipes": [],
      "recipe_viewer": "overlay",
      "overlay_corner": "top_right",
      "tooltips": ["Requires bronze age"],
      "hide_default_tooltips": false
    }
  ]
}
```

### JSON field reference

| JSON field | Aliases | Default | What it does |
|------------|---------|---------|--------------|
| `stages_logic` | — | `AND` | How `stages` combine: **`AND` or `OR` only** (Kube `.logicAnd()` / `.logicOr()`). No `DEF_*` on recipes — see [Stage-Items](Stage-Items#def_or-branches). |
| `priority` | — | `0` | Overlap winner for exclusive JEI fields; higher wins. See [Overlapping-Restrictions](Overlapping-Restrictions). |
| `stages` | — | empty | Stage conditions. Each entry: `stage_type` (`player`\|`world`\|`team`), `stage` (id string), `is` (boolean, **default `false`** = lock while missing). Empty stages ⇒ rule applies whenever matchers hit. |
| `recipes` | `recipe` | empty | See matcher table — registry recipe ids. |
| `recipe_types` | `recipe_type` | empty | See matcher table — `RecipeType` registry ids only. |
| `outputs` | `output` | empty | See matcher table — result item. |
| `inputs` | `input` | empty | See matcher table — ingredients. |
| `exclude_recipes` | — | empty | Ids skipped by this rule. |
| `recipe_viewer` | — | `overlay` | `overlay` = JEI wash+badge; `hide` = remove from JEI. |
| `overlay_corner` | — | `top_right` | Badge corner for overlay mode. |
| `tooltips` | — | empty | String tips: **lang key** (dotted, no spaces → translated) **or** **literal** (not translated). Kube `.tooltip(Text…)` preferred for formatting. |
| `hide_default_tooltips` | — | `false` | Clear vanilla/JEI tips before AS tips. |

Optional load gates from Library (`mod` / mod conditions on the restriction object) still apply at load time — if the mod is missing the restriction is skipped.

### Recipe viewer (JEI) detail

| `recipe_viewer` | What the player sees |
|-----------------|----------------------|
| `overlay` (default) | Recipe stays listed; red tint; lock badge in `overlay_corner`. Hover the badge for the lock tooltip. |
| `hide` | Recipe removed from JEI while the rule applies. |

After a stage is granted or removed, JEI refreshes on the **next client tick**. Crafting and processing locks are **always enforced server-side**, regardless of the viewer mode.

- Use `recipes` to lock specific recipe IDs and `recipe_types` to lock every recipe of a type. Each type is independent: for example, `minecraft:smelting` covers furnaces only; also add `minecraft:blasting` and `minecraft:smoking` to lock blast furnaces and smokers. If both matchers are set, a recipe must match both. See the [compatibility list](#compatibility-list-full-support) for mod-specific IDs and types.
- JEI displays recipe overlays and hides locked recipes. EMI and REI provide drag-and-drop integration with the Stage Generator.

### Machines / no owner

- **Accept / no-consume (contract):** when a process is stage-locked, machines still **accept** matching resources into slots/tanks; they **do not consume**, craft, or advance progress. Do not reject inserts solely because the stage is missing.
- **Selection UI stays visible:** if a machine has a picker (e.g. Factory colour/output select), locked options **remain listed**; the stage gate runs on process only (not by emptying the choice list).
- **Crafting-like menus:** gate uses the **player**.
- **Autocrafters that reuse vanilla crafting recipes** (Utils Improved Pattern Crafter, vanilla crafter, and other modded autocrafters that resolve the same `minecraft:…` crafting recipe ids via `RecipeBlockBridge` / craft gates): locking those **vanilla crafting** recipes is enough — they inherit the lock. You do **not** need a separate restriction that targets the machine’s own menu/mod id. The same rule applies to future autocrafter integrations that call the bridge with the vanilla recipe id.
- **Furnace / campfire / crafter / many mod machines:** gate must **stop the recipe from starting**. Config `mixins.furnace` / `mixins.fastfurnace` / `mixins.ironfurnaces` default **on** (if set `false`, the mixin class still loads but the gate no-ops). When FastFurnace is present, the vanilla furnace mixin is **skipped** and FastFurnace’s `getRecipe` wrap is used instead (26.x: `getRecipe(ServerLevel)`; 1.21.1: no-arg `getRecipe()`). Both paths re-evaluate after unlock without requiring the input stack to change. FastWorkbench clears the client result via FW `RecipePayload` when locked. AE2-family process BEs (Inscriber, ExtAE RecipeExecutor machines, Reaction Chamber) likewise re-scan after stage change without moving items.
- **Matter Foundry (Replication AE2 Bridge):** when inputs match a recipe that is only stage-blocked, the Foundry **keeps re-scanning** after unlock — you do **not** need to move items in/out of the slots for craft to resume. (Latching `recipeChecked` on stage-only misses was a Bridge bug; fixed in current Bridge jars.)
- **Farmer's Delight / Powah / Mystical Agriculture / Oritech / Slice & Dice:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Cutting Board and Enchanter are player GUIs (Cutting Board subject is the interacting player; Enchanter uses `MachineOwners` on the block, claimed on open via `getBlockPos`). Skillet insert stays allowed; cooking is skipped while the campfire recipe is locked.
- **Thaumaturge / Neo Vitae / Ars Nouveau / Astral Sorcery:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Player-interactive paths use the **interacting player**: Thaumaturge Arcane Workbench, Infusion Matrix start, Salis Mundus dust; Ars Apparatus, Scribes Table, Ritual Brazier start, Crafting Lectern. Crucible uses the throwing player when present. Astral Altar start passes the crafting player UUID when present. Sanguine Crafter prefers its native owner UUID. Crush and meteor lookup have no caster UUID.
- **Cooking for Blockheads / Ex Deorum / Industrial Foregoing / Immersive Engineering / Create: Central Kitchen:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Cooking Table uses the **interacting player**. Manual Ex Deorum hammer uses the breaking **player**. Mechanical sieve / hammer, barrel, crucible, IE multiblocks / cloche, IF machines, and CK saw / deployer use `MachineOwners` when present. Barrel hopper / capability insert and fluid fill bind the barrel even outside the ticker.
- **Occultism / Ars Magica: Legacy / Ars Elemental / Let's Do:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Player-interactive paths use the **interacting player**: Occultism ritual start; Ars Magica ritual perform and Drought caster; Elemental Head Cut caster; Cutting Board, Woodcutter, Felting, Blank Cake. Spirit jobs use the tamed owner UUID. Spirit Fire uses the item thrower when present. AML Crafting Altar, Occultism Miner, Let's Do machines, and Silo drying use `MachineOwners` / world stages. Silo lookup has **no** block entity (world stages; player-stage rules fail-closed).
- **Farmer's Delight addons / Brewin' And Chewin' / Create: Diesel Generators / Mechanical Extruder / TFMG / Create Big Cannons:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. MND Blazier, Expanded Delight Juicer, Brewin' Keg, CDG Distillation Tank / Bulk Fermenter / Spout Casting, Mechanical Extruder, all TFMG machines and CBC block-recipe machines use `MachineOwners` when present. CDG wire cutters / hammer and the Flux Networks dust bonk are **player-interactive in-world interactions**: the interacting player is the subject, no owner needed. CBC **cannon drill boring** resolves its recipe on the drill BE (owner / world stages apply). Create addon **fan processing** (Garnished dye blowing / freezing, Dreams n' Desires seething / sanding / dragon breathing) uses the ItemEntity **thrower** UUID, same as vanilla Create fans. TFMG **polarizer lightning** conversion and the **polarizer** itself have no per-player subject in the static lookup: world-stage rules apply, player-scoped conditions resolve as missing (fail-closed).
- **Draconic Evolution / Ad Astra / NauTec / Stellaris / PneumaticCraft:** process gates follow the same machine rule — insert stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Fusion core, Ad Astra machines, Nautec process blocks, Stellaris machines, PNC chamber / thermo / refinery / mixer / assembly use `MachineOwners` when present. Nautec **augmentation** and Stellaris **26 vaccine** are player-interactive (interacting player). Nautec **item etching** and **laser transformation** have no machine owner: thrower UUID when present, otherwise world stages. PNC **heat frame** uses the block entity under the frame when present. PNC **explosion crafting** has no machine owner (world stages; player-stage rules fail-closed).
- **Apotheosis / Forbidden & Arcanus / Botania Revived / Actually Additions:** player-interactive stations use the **interacting player**: Apotheosis Salvaging / Reforging / Gem Cutting, Apothic Enchanting infusion, Hephaestus ritual start. Process machines follow the same machine rule — insert / throw stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Clibano, Essence Cauldron (26), Botania process blocks, and Actually Additions machines (1.21.1) use `MachineOwners` when present. Petal Apothecary and Mana Pool use the item **thrower UUID** when the owner is a player. Crafty Crate last-recipe `byKey` is gated on the matched holder. Hephaestus ritual lock ids are **registry** ids, not datapack recipe paths.
- **Just Dire Things / Just Dyna Things / Mystical Agradditions / Ars Technica:** process gates follow the same machine rule — insert / throw stays allowed, the recipe must **not start**, and **no owner still applies** world-stage locks. Goo spread uses the goo `MachineOwners` claim when present. Fluid drop and 26 paradox infusion use the item thrower UUID when the owner is a player. Dyna mixer / reforger / anvils / 26 fluid mixer use `MachineOwners` when present. Agradditions altar recipes inherit Mystical Agriculture machine owners. Ars Technica glyphs use the **casting player** when the caster is a player; delayed spell entities reuse the UUID stored when the glyph spawned them. Paxel / ability smithing uses the interacting player.
- **Claimed furnace / machine (MachineOwners):** process gates pass the block entity so a placed/claimed owner UUID is used when present. Owner is claimed on **place**, on **first right-click**, and as a backup when a BE-backed menu **opens** (`claimIfAbsent` — never overwrites). Menu open resolves the BE from slot containers **and** reflective `getBlockEntity` / `getTileEntity` / `getMachine` (and common field names) so mod menus (EIO, Iron Furnaces, Create crafter, …) still claim. Player-stage rules stay fail-closed when **no owner** is stored — open or place the machine as the player so unlock restores craft after `/stage add`. JEI still uses the client player and can look unlocked before the machine has an owner. Applies to the whole **furnace family** (furnace / blast furnace / smoker and mod equivalents: FastFurnace, EP powered furnaces, FTBIC, Iron Furnaces, …). **Iron Furnaces:** process subject prefers native IF `owner` when set, else `MachineOwners.get(be)` so unlock works when IF never writes its own field. **Tester note:** ACM can gray/strikethrough mods without TOML config — do not confuse FastFurnace (gated) with “vanilla only” in that UI.
- **No owner:** still evaluate stage rules. Library `RecipeBlockBridge` with `ownerUuid == null` **delegates to providers** (AS decides). World stages unlock normally. Player-scoped **conditions** without an online owner resolve as “missing stage” (`has = false`) — with typical `is: false` that keeps the lock. Mixed AND rules (world + player) evaluate each condition; a satisfied world unlock can make the whole rule stop applying.
- **Player-scoped fail-close** applies to the player condition itself, not as a blanket “any rule that mentions player is always active” when other conditions would already fail the AND/OR.

### Inputs / outputs matchers (RecipeIoProbe)

`inputs` / `outputs` no longer rely only on vanilla `display()` / `placementInfo()`. AS probes the recipe object (display first, then ingredients/results — Kube-like) so custom types such as `rep_ae2_bridge:matter_foundry`, `iska_utils:factory`, and `iska_utils:ancient_tab` can match I/O even when `NOT_PLACEABLE`. Prefer exact `recipes: ["mod:path_N"]` or `recipe_types` when possible; child ids after Library bundle split use `_0`, `_1`, …

### Utils: AS `stage_recipe` vs JSON `stages`

| Path | Use |
|------|-----|
| **AS `stage_recipe`** via `RecipeBlockBridge` | Pattern Crafter (vanilla crafting ids), Factory craft tick, Ancient Table/Tablet craft, pack-wide lock |
| **Utils JSON `stages` / `stages_logic` / `mods`** (`SuspiciousDeliveryStageHost`) | Built-in per-entry gates on Factory source/select, Ancient Tab entries, Suspicious Delivery, Arcane Dictionary, Auto Shop — works **without** AS |

Shop / Suspicious Delivery / Arcane Dictionary use their own JSON stages. Vanilla Utils recipes under `data/**/recipe/**` use normal AS matchers.
### Offline owners

Player stages + owner offline → **blocked** (no online player → player condition `has = false`). World/team stages still resolve via Library SavedData.

### Team stages (Library, not FTB)

Team stage **data** is owned by IskaLib (`TeamStageData` / `iska_utils_team_stages`). FTB Teams only supplies membership + UUID team keys when sync is on. Prefer commands **`team_player`** (`/iska_lib_stage add team_player …`) for pack/quest use; `team <name>` resolves display name → internal key (UUID under FTB sync).

### Action-bar feedback (optional)

Default: **silent** (GUI / recipe viewer already show the lock).  
Config `feedback.recipe_blocked_actionbar` (`false` by default): if `true`, online owner gets an action-bar message when a gate fires **and** they have no container menu open (~3s cooldown). Skipped while a GUI is open.

[Full support ↓](#compatibility-list-full-support)

---

## 3. Runtime stage API (special case)

**Not** how you lock recipes. Use [section 1](#1-kubejs-preferred) (or datapack) for craft/JEI gates.

Classic JS `if` / `for` / `while` with `AnotherStages.playerHasStage` / `addPlayerStage` / … is for **runtime** pack logic only (quest unlocks, `stageChanged` reactions, commands). It does not replace `.restrict()`.

**`add*` / `has*` do not register Tab ids** — call `AnotherStages.registerStage` / `registerStages` (or datapack `iska_lib:known_stages`) separately when you want `/iska_lib_stage` autocomplete.

```js
AnotherStages.registerStage('player', 'bronze_age')

AnotherStagesEvents.stageChanged(event => {
  if (event.stageType !== 'player' || !event.added || event.stage !== 'bronze_age') return
  if (event.player == null) return
  if (!AnotherStages.playerHasStage(event.player, 'bronze_tools')) {
    AnotherStages.addPlayerStage(event.player, 'bronze_tools', true)
  }
})
```

Full method catalog: **[Kube-Stage-API](Kube-Stage-API)**.

---

## Reload — what each command does

| Command | What it reloads |
|---------|-----------------|
| `/iska_lib_dev reload` | Utils datapack content **and** AS stage JSON (items/recipes/blocks/guis/claims) + Kube soft-reload of `server_scripts` when the stage chain runs |
| `/iska_lib_dev reload stages` | Stage block only (Library stage actions + AS chain) |
| `/iska_lib_stage reload` / `/another_stages reload` | Same AS stage chain (JSON + Kube soft-reload) |
| `/reload` | Full Minecraft datapack reload; AS JSON listeners run with the new `ResourceManager` |
| `/kubejs reload server-scripts` | All KubeJS stage rules |
| Edit under `bootstrap.datapack_paths` (e.g. `kubejs/data`) | Picked up on AS `loadAll` via filesystem merge (quick reload / stage reload), not only after full `/reload` |

---

## Compatibility list (full support)

All craft/process machines of the mod are gated. **Since** = first Another Stages version. Vanilla+ mods (crafting table / furnace / stonecutter / smithing only) go here. Requests: [GitHub issues](https://github.com/Another-Mod-Dev-Team/Another-Stages/issues).

| Mod ID | Display name | How | Since |
|--------|--------------|-----|-------|
| `minecraft` | Minecraft (Vanilla) | Mixins | 1.0.0.0.0 |
| `iska_utils` | Iskandert's Utilities | `RecipeBlockBridge` | 1.0.0.0.0 |
| `colossal_reactors` | Colossal Reactors | `RecipeBlockBridge` | 1.0.0.0.0 |
| `rep_ae2_bridge` | Replication AE2 Bridge | `RecipeBlockBridge` | 1.0.0.0.0 |
| `fastbench` | FastWorkbench | Mixin | 1.0.0.0.0 |
| `fastfurnace` | FastFurnace | Mixin | 1.0.0.0.0 |
| `ironfurnaces` | Iron Furnaces | Mixin (native `owner` UUID, else `MachineOwners`; claim-on-open) | 1.0.0.0.0 |
| `polymorph_plus` | Polymorph+ | Mixin (`AbstractRecipeData`) | 1.0.0.0.0 |
| `polymorph` | Polymorph | Mixin (`AbstractRecipeData`) | 1.0.0.0.0 |
| `toms_storage` | Tom's Simple Storage | Mixin (Crafting Terminal) | 1.0.0.0.0 |
| `sophisticatedcore` | Sophisticated Core | Mixins (crafting upgrade hard-block on result/select/transfer; cooking/auto-cooking prefer wearing-player subject for unlock after stage grant, else storage/`MachineOwners`/`RsCraftSubjects`; block-converter strips locked recipes in **`filterAndSortRecipes`** and **`getRecipeList`**, plus `selectRecipe` fail-safe with filtered→real index map) | 1.0.0.0.0 |
| `ae2` | Applied Energistics 2 | Mixins | 1.0.0.0.0 |
| `extendedae` | ExtendedAE | Mixins | 1.0.0.0.0 |
| `advanced_ae` | AdvancedAE | Mixins | 1.0.0.0.0 |
| `refinedstorage` | Refined Storage 2 | Mixins (matrix/encode with `placedBy` + interacting player; `startTask`/`ensureTask` autocraft; Autocrafter `canStep`) | 1.0.0.0.0 |
| `craftingstation` | Crafting Station | Mixin (menu) | 1.0.0.0.0 |
| `energizedpower` | Energized Power | Mixins (`SimpleRecipe` / `SimpleRecipeFluid` / `SelectableRecipe` / `SelectableRecipeFluid` / powered furnaces / alloy / auto-crafter; `MachineOwners` / no-owner OK) | 1.0.0.0.0 |
| `enderio` | Ender IO | Mixins (Crafter; Alloy Smelter + remapped smelting dual-id; shared `CraftingMachineTaskHost` for Sag / Slicer / Painting / Soul Binder / Vat; `EioStageRearm` unlock; `MachineOwners` / no-owner OK). | 1.0.0.0.0 |
| `mekanism` | Mekanism | Mixins (Formulaic Assemblicator; electric Item→Item + smelting synthetic dual-id; QIO; Thermal Evaporation `evaporating/*` + `canHolder` AND; live-cache drop on re-lock). **Owner:** TE with Mek security → native `getOwnerUUID()` only; AS `MachineOwners` claim is **skipped** on those tiles (no duplicate attachment). Evaporation/`MultiblockData` (no `AttributeSecurity` → Mek owner null): Mek first, else AS `MachineOwners` fallback (claim place/open); scan structure locations; **never** `inventoryID`. **26.1.2:** currently targets Mekanism Modern (also tested previously with Mekanism Version Locked, where it worked). | 1.0.0.0.0 |
| `ftbic` | FTB Industrial Contraptions | Mixins (**26.1.2 only**; all machine recipes: powered furnaces, macerating, extruding, refining/centrifuging, …). On block: clears `cachedRecipe` / `runningRecipeId` / `recipeDirty` so unlock re-finds. JEI adapted cooking keeps **vanilla smelting ids/outputs** (`minecraft:glass` etc.) for RV locks. `MachineOwners` / no-owner OK | 1.0.0.0.0 |
| `create` | Create | Mixins (**1.21.1 NeoForge only**. Gated: Mechanical Crafter; fan **BLASTING / SMOKING / HAUNTING / SPLASHING**; **BasinOperating** (Mixer + Press-in-basin); Press belt/world **PRESSING**; Millstone; Saw (`getRecipes` filter + `applyRecipe`; belt cutting); Crushing Wheels (`applyRecipe` no-op while locked — must **not** clear inventory / destroy the stack; Create then ejects the **unchanged** input = pass-through, no jam; next insert after stage grant crushes; controller auto-placed → owner from ItemEntity thrower or nearest player); Deployer; **manual item application**; Spout **filling** (`whenItemHeld` / `onItemReceived`); Item Drain **emptying** (`continueProcessing`); sandpaper **hand** (`SandPaperItem.finishUsingItem`) + deployer sandpaper via Deployer gate. **JEI dual-id:** `…_using_deployer` ↔ base for item_application / sandpaper. **Shared ids:** e.g. `create:honey_bottle` is both filling and emptying — distinguish with `recipe_types: create:filling` / `create:emptying`. Fan thrower via `CreateFanSubject`. Claim owner (place/open) for player-stage unlocks. **Owner:** `MachineOwners` / player (manual / sandpaper) / thrower UUID / null OK) | 1.0.0.0.0 |
| `createaddition` | Create Crafts & Additions | Mixins (**1.21.1 only:** Rolling Mill (`find` rolling); Tesla Coil charging (`find`). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `create_enchantment_industry` | Create Enchantment Industry | Mixins (**1.21.1 NeoForge:** Printer (`PrintingRecipe` + `MachineOwners` via belt bind); Grindstone Drain (`GrindingRecipe` / disenchant fluid path). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `create_dragons_plus` | Create Dragons Plus | Mixins (**1.21.1 only:** fan **ending** / **freezing** datapack recipes (`EndingFanProcessingType` / `FreezingFanProcessingType`, same subject as Create fans). **Owner:** thrower UUID / null OK). Ending / freezing are also covered by the addon fan-type catch-all (`mixins.create_fan_types`); the dedicated mixins stay for the per-type ids. | 1.0.0.0.0 |
| `create_new_age` | Create New Age | Mixins (**1.21.1 only:** Energiser (`EnergisingRecipe` via `EnergiserBehaviour.getRecipe`). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `forestry` | Forestry CE | Mixins (**1.21.1 only**). **Worktable:** player-interactive crafter — gates `WorktableSlot` preview / pickup / take and `WorktableBlockEntity` result / craft start with the selected **vanilla crafting `RecipeHolder`** (`MemorizedRecipe.getSelectedRecipe()`). Matchers are the same as the crafting table: `recipes`, `recipe_types`, `outputs`, `inputs` (AND). An `outputs: ["minecraft:torch"]` rule locks torch crafts on the Worktable; you do **not** need a Worktable-specific recipe id. The Worktable is **not** a `CraftingMenu`. Client preview uses the selected holder plus client stages, so I/O matchers hide the result the same way the server refuses pickup. Worktable JEI already lists vanilla crafting holders. **Machines (process, recipe must not start):** Carpenter, Centrifuge (pending outputs already produced may still drain), Squeezer including container recipes, Still, Fermenter, Smelter, Thermionic Fabricator **craft** (e.g. `forestry:fabricator/solar_cell`), Moistener, Alveary Hygroregulator. Insert into slots/tanks stays allowed; locked machines do not consume, craft, or advance. After a stage grant they re-check on the next tick without moving items. Config `mixins.forestry` default **on** (mixin classes still load; gate no-ops if `false`). **Owner:** `MachineOwners` claim on place / right-click / menu open; **no owner still applies** world-stage locks. | 1.1.0.0.0 |
| `integrateddynamics` | Integrated Dynamics | Mixins (**26.1.2 and 1.21.1**). **Machines (process, recipe must not start):** manual **Squeezer**, **Drying Basin**, **Mechanical Squeezer**, **Mechanical Drying Basin** (including facade recipes). Gate wraps `getCurrentRecipe()` and returns empty while locked, so squeeze / dry / mechanical progress does **not** start. Insert into the slot or tank stays allowed; locked machines do not consume or craft. After a stage grant they re-find the recipe on the next tick without moving items. Worker helpers that ask `getCurrentRecipe` / `hasWork` see the same empty result. Config `mixins.integrateddynamics` default **on** (mixin classes still load; gate no-ops if `false`). **Owner:** `MachineOwners` claim on place / right-click / menu open (Mechanical machines have a menu; manual Squeezer jump often has **no owner**); **no owner still applies** world-stage locks. Player-stage rules stay fail-closed without an online owner. **Matchers:** datapack ids such as `integrateddynamics:squeezer/base/liquid_chorus`; types `integrateddynamics:squeezer`, `squeezer_facade`, `drying_basin`, `mechanical_squeezer`, `mechanical_squeezer_facade`, `mechanical_drying_basin`. Manual Squeezer type does **not** cover Mechanical Squeezer. The Integrated Terminals 3×3 grid is gated separately (`integratedterminals`). | 1.1.0.0.0 |
| `integratedcrafting` | Integrated Crafting | Mixins (**26.1.2 and 1.21.1**; requires Integrated Dynamics). Gate is `CraftingJobHandler.insertCrafting` (simulate and real insert). Locked jobs do **not** run Crafting Table / Stonecutter / Smithing Table process overrides and do **not** insert ingredients into the adjacent machine. Returning `false` leaves the job pending; the interface retries on later ticks, so unlock resumes without resubmitting. Status UI may show invalid inputs while the lock applies. **Subject:** crafting-job **initiator UUID**; else `MachineOwners` on the crafting-interface cable; else `null` (world stages still apply). Config `mixins.integrateddynamics` default **on** (shared toggle). **Vanilla crafting / stonecutter / smithing ids** used by IC overrides inherit those recipe locks — you do **not** need an Integrated Crafting-specific id. Player brewing in the stand menu is also not a datapack recipe. | 1.1.0.0.0 |
| `integratedterminals` | Integrated Terminals | Mixins (**26.1.2 and 1.21.1**; requires Integrated Dynamics). **Player-interactive crafting grid** in the storage terminal: wraps recipe lookup in `TerminalStorageTabIngredientComponentItemStackCraftingCommon.updateCraftingResult` and returns empty while the matched holder is locked for the **interacting player**. The terminal then writes an empty result, so **preview**, **normal click**, and **shift-click** (same result slot) cannot take the craft. Ingredients stay in the 3×3 grid; the craft does **not** consume them. This menu is **not** a `CraftingMenu`. Config `mixins.integrateddynamics` default **on** (shared toggle; mixin classes still load; gate no-ops if `false`). **Matchers:** vanilla crafting ids / type `minecraft:crafting` / `outputs` / `inputs` (AND), same as the crafting table. An `outputs: ["minecraft:torch"]` rule locks torch crafts on the terminal; you do **not** need a Terminals-specific recipe id. **JEI:** vanilla crafting listing (no Terminals wrapper). If the terminal stays open across a stage change, change a crafting slot or reopen so `updateCraftingResult` runs again. | 1.1.0.0.0 |
| `farmersdelight` | Farmer's Delight | Mixins (**26.1.2** unofficial Farmer's Delight Neoforged, same mod id `farmersdelight`; **1.21.1** official). **Cooking Pot (process):** wraps `getMatchingRecipe` and returns empty while locked, so cook progress does **not** start. Insert into the pot stays allowed. **Stove (process, 26.1.2 and 1.21.1):** wraps `AbstractStoveBlockEntity.getCookingRecipe` and returns empty while locked, so the stove does not cook or output; the item stays on the stove. On 1.21.1 the same wrap covers the **End's Delight** and **My Nether's Delight** stoves (they extend this class). **Skillet (process):** cooking uses vanilla **campfire** recipe ids. `addItemToCook` still matches so insert stays allowed; `cookingTick` is skipped while locked, so the stored item does not cook. **Cutting Board (player-interactive):** wraps `getMatchingRecipe`; subject is the **interacting player**. A locked cut does not process. Dispenser cuts pass a **null** player and use `MachineOwners` / world stages; **no owner still applies**. Config `mixins.farmersdelight` default **on**. **Matchers:** cooking ids `farmersdelight:cooking/…` type `farmersdelight:cooking`; cutting ids `farmersdelight:cutting/…` type `farmersdelight:cutting`; stove and skillet use `minecraft:campfire_cooking`. | 1.1.0.0.0 |
| `sliceanddice` | Create Slice & Dice | Mixins (**1.21.1 only**; Create-like Farmer's Delight addon). Slicer belt/world cutting wraps `recipeFor` and returns null while locked, so the cut does **not** start. Basin / Slicer `applyBasinRecipe` path is already gated by Create `BasinOperatingBlockEntityMixin` because the Slicer calls `super`. Insert / belt feed stays allowed. Config `mixins.sliceanddice` default **on**. Requires Create mixins for the basin path (`mixins.create`). **Owner:** `MachineOwners`; **no owner still applies**. | 1.1.0.0.0 |
| `powah` | Powah! Rearchitected | Mixins (**26.1.2 and 1.21.1**). **Energizing Orb (process):** after `checkRecipe`, a locked energizing recipe is cleared, `containRecipe` is set false, and the orb buffer is reset, so rods cannot charge a craft that must not start. Insert into the orb stays allowed. After unlock, the next slot/tick `checkRecipe` rematches without moving items. Config `mixins.powah` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** datapack ids such as `powah:energizing/niotic_crystal`, type `powah:energizing`. | 1.1.0.0.0 |
| `mysticalagriculture` | Mystical Agriculture | Mixins (**26.1.2 and 1.21.1**; Cucumber runtime). **Machines (process, recipe must not start):** Infusion Altar, Awakening Altar, Reprocessor, Soul Extractor, Soulium Spawner, Essence Furnace; **26.1.2 also Ore Infuser**. Gate wraps `getActiveRecipe()` and returns null while locked, so progress does **not** start. Insert stays allowed. Essence Furnace uses **vanilla smelting ids**. **Enchanter (player GUI):** `slotsChanged` clears a locked result so it cannot be taken. If the GUI stays open across a stage change, change a slot or reopen so the result is recomputed. Config `mixins.mysticalagriculture` default **on**. **Owner:** `MachineOwners` claim on place / right-click / menu open (`getBlockPos`); **no owner still applies** world-stage locks. **Matchers:** types `mysticalagriculture:infusion`, `awakening`, `enchanter`, `reprocessor`, `soul_extraction`, `soulium_spawner`; **26.1.2 also** `ore_infusion`. | 1.1.0.0.0 |
| `oritech` | Oritech | Mixins (**26.1.2 and 1.21.1**). **Process machines / generators:** 26 wraps `MachineBlockEntity.findActiveRecipe` and returns `OritechRecipe.EMPTY` while locked; 1.21.1 wraps `getRecipe()` on the parent and on overrides (Centrifuge, Cooler, Refinery, Tainted Refinery, Fluid Multiblock Generator). Locked recipes do **not** start; insert stays allowed. **Also gated:** Laser block break (`finishBlockBreaking`), 26 Bedrock Extractor / 1.21.1 Deep Drill `craftResult`, Powered Furnace (26 adapter via `findActiveRecipe`; 1.21.1 vanilla smelting lookup in `serverTick`), particle collision craft, reactor fuel port `tryConsumeFuel`. Config `mixins.oritech` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** datapack ids, not the fake type-id holder that 1.21.1 `getRecipe()` may rebuild. **Matchers:** types `oritech:pulverizer`, `fragment_forge`, `assembler`, `foundry`, `centrifuge`, `centrifuge_fluid`, `atomic_forge`, `refinery`, `industrial_chiller`, `bedrock_extractor`, `laser`, `particle_collision`, `fuel_generator`, `bio_generator`, `lava_generator`, `steam_engine`, `reactor`, `furnace_adapter`; **1.21.1 also** `grinder`, `cooler`, `deep_drill`. | 1.1.0.0.0 |
| `thaumaturge` | Thaumaturge | Mixins (**26.1.2 and 1.21.1**). **Player-interactive:** Arcane Workbench server match (`ArcaneCraftingTransactions.match`) returns research-locked so preview / craft fail without consuming ingredients; vanilla crafting on the same menu is also gated; Infusion Matrix start reuses `Match.locked()`; Salis Mundus dust lookup returns empty so Salis is **not** consumed. Subject is the interacting player. **Process (recipe must not start):** Crucible (`findMatchingCrucibleRecipe`; throwing player when present), Thaumatorium (26 `findRecipe` / 1.21.1 `recipe` returns null), Infernal Furnace (vanilla smelting ids), Pattern Crafter (vanilla crafting ids). Insert stays allowed. Config `mixins.thaumaturge` default **on**. **Owner:** player for workbench / infusion / dust / crucible thrower; `MachineOwners` on Thaumatorium / Infernal / Pattern Crafter; **no owner still applies**. **Matchers:** types `thaumaturge:arcane_workbench`, `crucible`, `infusion`, `infusion_enchantment`, `runic_augment`, `dust_trigger` — **not** serializer ids. | 1.1.0.0.0 |
| `neovitae` | Neo Vitae | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Ara Vitae (`getCurrentRecipe` → null), Vitae Link (`getRecipe` → null; same Ara Vitae ids), Tabula Vitae (`getRecipe` / `getFlaskRecipe` empty), Hellfire Forge (`findRecipe` empty), Athanor (`canCraft` / `canCraftFurnace` false; athanor type **or** vanilla cooking ids), Alchemy Array (`getRecipeFor` empty), Sanguine Crafter (crafting / packing / tabula / forge plans), meteor catalyst lookup (`MeteorRecipeHelper.findRecipe` → null). Insert stays allowed. Config `mixins.neovitae` default **on**. **Owner:** Sanguine native `getOwner()`; else `MachineOwners`; meteor lookup has **no owner** (world stages; player-stage rules fail-closed); **no owner still applies**. **Matchers:** types `neovitae:ara_vitae_recipe`, `alchemytable`, `flask`, `hellfire_forge`, `athanor`, `array`, `meteor`. Tabula Vitae uses `neovitae:alchemytable`. | 1.1.0.0.0 |
| `ars_nouveau` | Ars Nouveau | Mixins (**1.21.1 only**). **Player-interactive:** Enchanting Apparatus (`getRecipe` → null; interacting player), Scribes Table (`setRecipe` cancelled; tick aborted if a craft is already running), Ritual Brazier `startRitual` cancelled, Crafting Lectern (vanilla crafting ids; result stays empty and `craft` does not run). **Process:** Imbuement Chamber (`getRecipeNow` → null), Wixie Cauldron (locked vanilla crafting ids removed from the wrapper), Crush spell (`getAllRecipesFor` filtered). Pedestal / chamber insert stays allowed. Config `mixins.ars_nouveau` default **on**. **Owner:** player on Apparatus / Scribes / ritual start / Lectern; `MachineOwners` on Imbuement / Wixie; Crush has **no caster UUID** (world stages; player-stage rules fail-closed); **no owner still applies**. Ritual start uses `AbstractRitual.getRegistryName()` (`ars_nouveau:sunrise`, not the tablet id `ars_nouveau:ritual_sunrise`). **Matchers:** types `ars_nouveau:enchanting_apparatus`, `enchantment`, `armor_upgrade`, `spell_write`, `prestidigitation`, `imbuement`, `glyph`, `crush`. The Enchanting Apparatus uses the first five types; list each one to lock every Apparatus craft. | 1.1.0.0.0 |
| `astralsorcery` | Astral Sorcery | Mixins (**1.21.1 only**). **Process (recipe must not start):** Starlight Crafting Altar (`findMatchingRecipe` empty; crafter UUID when present), Starlight Infuser, Lightwell (`Data.findMatchingRecipe` in `doCraftingCycle`), Lumen Crystallizer (item and lumen overloads), Attunement Altar (`canStartCrafting` false when `getIdentifier()` is locked: `astralsorcery:player_attunement` / `astralsorcery:item_attunement`). Insert stays allowed. Config `mixins.astralsorcery` default **on**. **Owner:** Altar crafter UUID; else `MachineOwners`; **no owner still applies**. **Matchers:** types `astralsorcery:altar_crafting`, `infusion`, `lightwell`, `lumen_crystallization`. Attunement uses Java identifiers. | 1.1.0.0.0 |
| `cookingforblockheads` | Cooking for Blockheads | Mixins (**26.1.2 and 1.21.1**; Balm runtime). **Cooking Table (player-interactive):** wraps `KitchenMenu.craft` and returns without crafting when the recipe is locked for the **interacting player**. **Oven (process):** `getSmeltingResult` returns empty while the matched cooking recipe is locked, so cook progress does **not** start. Oven looks up vanilla **smelting** / **smoking**; **26.1.2 also** campfire cooking and `cookingforblockheads:oven`. **Toaster (process):** `toastItem` leaves the input unchanged while the `cookingforblockheads:toaster` recipe is locked. Insert stays allowed. Config `mixins.cookingforblockheads` default **on**. **Owner:** Cooking Table = player; Oven / Toaster = `MachineOwners`; **no owner still applies**. | 1.1.0.0.0 |
| `exdeorum` | Ex Deorum | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Sieve / Mechanical Sieve / Compressed Sieve (locked sieve recipes stripped from the drop list), Hammer / Compressed Hammer (locked hammer recipe does **not** replace drops), Mechanical Hammer (locked recipe refused), Lava / Water Crucible (locked melt hidden), Barrel compost / mixing / fluid mixing / fluid transformation (locked lookup returns empty). Hopper / capability {@code insertItem} and fluid fill bind the barrel the same way as the ticker, so a locked compost or mix does **not** start and does **not** consume the item even when the lookup runs outside the tick. Fluid fill itself stays allowed; a locked fluid mix or transformation does not start. Item insert stays allowed when the recipe is not a compost / mix start. Config `mixins.exdeorum` default **on**. **Owner:** manual sieve / hammer = interacting player when present; mechanical machines / barrel / crucible = `MachineOwners`; **no owner still applies**. **Matchers:** types `exdeorum:sieve`, `compressed_sieve`, `hammer`, `compressed_hammer`, `lava_crucible`, `water_crucible`, `barrel_compost`, `barrel_mixing`, `barrel_fluid_mixing`, `barrel_fluid_transformation`. | 1.1.0.0.0 |
| `immersiveengineering` | Immersive Engineering | Mixins (**1.21.1 only**). **Process (recipe must not start):** Crusher, Arc Furnace, Metal Press, Squeezer, Fermenter, Refinery, Mixer, Sawmill, Bottling Machine, Coke Oven, Blast Furnace, Advanced Blast Furnace, Alloy Smelter (`findRecipe` returns null while locked), Garden Cloche (tick skipped while the cached recipe is locked), Auto Workbench (locked blueprint holders stripped), Assembler (locked vanilla crafting recipe cleared). Insert stays allowed. Config `mixins.immersiveengineering` default **on**. **Owner:** multiblock master / cloche `MachineOwners`; **no owner still applies**. **Matchers:** types `immersiveengineering:crusher`, `arc_furnace`, `metal_press`, `squeezer`, `fermenter`, `refinery`, `mixer`, `sawmill`, `bottling_machine`, `coke_oven`, `blast_furnace`, `alloy`, `cloche`, `blueprint`. Engineer's Workbench and hammer crushing inherit the vanilla crafting lock. | 1.1.0.0.0 |
| `industrialforegoing` | Industrial Foregoing | Mixins (**26.1.2 and 1.21.1**; Titanium runtime). **Process (recipe must not start):** Dissolution Chamber (`currentRecipe` cleared while locked), Fluid Extractor (`findRecipe` → null), Ore / Fluid Laser Base (locked drill recipe skipped), Material StoneWork Factory (locked generate recipe empty; crusher / smelt / craft / saw lookups filtered while the factory processes), Resourceful Furnace (locked vanilla smelting slot cleared). Insert stays allowed. Config `mixins.industrialforegoing` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** types `industrialforegoing:dissolution_chamber`, `fluid_extractor`, `laser_drill_ore`, `laser_drill_fluid`, `crusher`, `stonework_generate`. Resourceful Furnace and StoneWork smelt use vanilla smelting ids; StoneWork craft / saw use vanilla crafting ids. | 1.1.0.0.0 |
| `create_central_kitchen` | Create: Central Kitchen | Mixins (**1.21.1 only**; requires Create + Farmer's Delight). **Deployer:** after CK adds a converted cutting-board recipe (`…_using_deployer`), a locked converted **or** parent cutting id cancels that search result so the deploy does **not** start. **Saw:** converted `…_using_saw` holders are stripped from `getRecipes` while locked. Dual-id matching applies both ways. Cooking Pot automation reuses Farmer's Delight cooking ids. Config `mixins.create_central_kitchen` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. | 1.1.0.0.0 |
| `occultism` | Occultism | Mixins (**26.1.2 and 1.21.1**). **Player-interactive:** Golden Sacrificial Bowl `startRitual` returns false when the ritual recipe is locked for the casting player. **Process (recipe must not start):** Spirit Fire conversion is cancelled while the `occultism:spirit_fire` recipe is locked (item thrower UUID when present); Crusher / Crystallizer spirits clear a locked `currentRecipe` and reset the timer (pickup stays allowed); Smelter spirit uses vanilla cooking ids; Dimensional Mineshaft `mine` is cancelled while the miner recipe is locked. Insert / pickup stays allowed. Config `mixins.occultism` default **on**. **Owner:** ritual = player; spirits = tamed owner UUID; Miner = `MachineOwners`; **no owner still applies**. **Matchers:** types `occultism:ritual`, `miner`, `crushing`, `crystallize`, `spirit_fire`. | 1.1.0.0.0 |
| `arsmagicalegacy` | Ars Magica: Legacy | Mixins (**26.1.2 only**). **Crafting Altar (process):** after `checkRecipe`, a locked spell-part id clears the active craft so ingredients are **not** consumed. Lock ids are spell-part registry ids (`arsmagicalegacy:drought`), not datapack recipe holders. **Rituals:** `Ritual.perform` is cancelled when the ritual registry id is locked for the casting player (`arsmagicalegacy:corruption`). **Spell transformation:** Drought `getRecipeFor` returns empty while the `arsmagicalegacy:spell_transformation` holder is locked, so the block is not replaced; waterlogging still runs. Config `mixins.arsmagicalegacy` default **on**. **Owner:** Altar = `MachineOwners`; ritual / Drought = caster when the caster is a player; **no owner still applies**. | 1.1.0.0.0 |
| `ars_elemental` | Ars Elemental | Mixins (**1.21.1 only**; requires Ars Nouveau 5.14+). Apparatus / Imbuement / Glyph / Crush / Ritual Brazier inherit Ars Nouveau mixins, including `ars_elemental:netherite_upgrade` and Sauce armor / charm recipes. **Head Cut:** `DamageEvents.vorpalCut` is cancelled when the matching `ars_elemental:head_cut` recipe is locked, so the head does **not** drop. Config `mixins.ars_elemental` default **on**. **Owner:** caster player when present; otherwise world stages. `set_horn` is shapeless crafting. | 1.1.0.0.0 |
| `vinery` | Let's Do: Vinery | Mixins (**1.21.1 only**; Farm & Charm + Foundation runtime). **Fermentation Barrel (process):** `findRecipe` returns null while locked, so fermentation does **not** start. **Apple Press (process):** `canProcessMashing` / `canProcessFermenting` return false while locked. Insert stays allowed. Config `mixins.letsdo` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. Types `vinery:wine_fermentation`, `vinery:apple_mashing`, `vinery:apple_fermenting`. Current Vinery uses Apple Press + Fermentation Barrel. | 1.1.0.0.0 |
| `bakery` | Let's Do: Bakery | Mixins (**1.21.1 only**). **Jam pot (process):** `stepCooking` is cancelled while `recipeId` is locked; `addIngredient` stays allowed. **Blank Cake (player-interactive):** `useItemOn` fails when the matching `bakery:blank_cake_interaction` recipe is locked for the interacting player. Farm & Charm pot / stove / cutting assembly inherit `farm_and_charm` mixins. Config `mixins.letsdo`. **Owner:** jam pot `MachineOwners`; Blank Cake = player. Baker Station is tool storage; `bakery:baking_station` JSON is vanilla crafting of the station. **Matchers:** types `bakery:jam_cooking`, `bakery:blank_cake_interaction`. Bakery campfire recipes use vanilla campfire IDs. | 1.1.0.0.0 |
| `brewery` | Let's Do: Brewery | Mixins (**1.21.1 only**). **Brewstation (process):** `findActiveRecipe` returns null while locked, so brewing does **not** start. Insert stays allowed. Farm & Charm machines used by Brewery inherit those mixins. Config `mixins.letsdo`. **Owner:** `MachineOwners`; **no owner still applies**. Type `brewery:brewing`. | 1.1.0.0.0 |
| `candlelight` | Let's Do: Candlelight | Mixins (**1.21.1 only**). Cooking Pan / Large Cooking Pot / Candlelight Stove extend Farm & Charm Roaster / Cooking Pot / Stove, so the parent mixins gate them. Config `mixins.letsdo`. **Owner:** `MachineOwners`; **no owner still applies**. Candlelight machines use the corresponding `farm_and_charm` recipe types. | 1.1.0.0.0 |
| `meadow` | Let's Do: Meadow | Mixins (**1.21.1 only**). **Process:** Cooking Cauldron `findRecipe` → null; Cheese Form `turn` cancelled while the cheese recipe is locked (milk / rennet insert stays allowed). **Player-interactive:** Felting Needle `getFeltingResult` empty while locked; Woodcutter `populateResult` clears a locked result. Meadow stove extends vanilla smoker (vanilla smoking gate). Config `mixins.letsdo`. **Owner:** cauldron / cheese = `MachineOwners`; felting / woodcutter = player; **no owner still applies**. Types `meadow:cooking`, `meadow:cheese`, `meadow:felting`, `meadow:woodcutting`. | 1.1.0.0.0 |
| `farm_and_charm` | Let's Do: Farm & Charm | Mixins (**1.21.1 only**; required kitchen layer for Bakery / Brewery / Candlelight). **Process (recipe must not start):** Cooking Pot / Stove / Roaster `getRecipe` → null; Mincer `findRecipe` → null; Crafting Bowl `findRecipe` empty; Stove grill lookup in `tickGrill` empty while the vanilla campfire recipe is locked (placing the item stays allowed); Silo `getDryItemRecipe` empty. **Cutting Board (player-interactive):** `chop` fails when the cut / assembly recipe is locked for the interacting player. Insert stays allowed. Config `mixins.letsdo`. **Owner:** machines = `MachineOwners`; Cutting Board = player; Silo lookup has **no** BE (world stages; player-stage rules fail-closed); **no owner still applies**. **Matchers:** types `farm_and_charm:pot_cooking`, `stove`, `roaster`, `mincer`, `crafting_bowl`, `cutting_board`, `cutting_board_assembly`, `drying` (Silo); stove grills use `minecraft:campfire_cooking`. | 1.1.0.0.0 |
| `irons_spellbooks` | Iron's Spells 'n Spellbooks | Mixins (**1.21.1 only**). **Player-interactive (block_encoding):** Alchemist Cauldron `handleUse` fails when the previewed recipe output is a locked spell container; Arcane Anvil `onTake` refuses picking up an upgraded item when either input carries a locked spell; Scroll Forge never materializes a locked spell's scroll (result stays empty) and refuses shift-clicking a locked result out. Insert stays allowed. Config `mixins.irons_spellbooks` default **on**. **Subject:** the interacting player (no `MachineOwners`). **Matchers:** whole-spell registry ids such as `irons_spellbooks:fireball` (the id stored on the spell container item). **Cast-side locks** (casting / inscribing these spells) are **[Stage-Spells](Stage-Spells)**, not recipes. | 1.1.0.0.0 |
| `mynethersdelight` | My Nether's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). **Nether Stove / Cooking Pot / Cutting Board** extend FD classes and inherit the FD gates (`mixins.farmersdelight`) with no addon mixin. **Blazier (process):** `getRecipeFor` → empty while the vanilla cooking recipe is locked, so the cook does not start; insert stays allowed. Config `mixins.delight_addons` default **on** (Blazier only). **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** Blazier = vanilla smelting / blasting / smoking / campfire ids; FD cooking / cutting ids for the inherited machines. | 1.1.0.0.0 |
| `ends_delight` | End's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). End Stove extends FD `AbstractStoveBlockEntity` — the FD stove gate covers it; Cooking Pot / Cutting Board inherit the FD mixins. No dedicated addon mixin. **Matchers:** vanilla campfire ids (stove), `farmersdelight:cooking` / `farmersdelight:cutting` for pot / board. | 1.1.0.0.0 |
| `oceansdelight` | Ocean's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). No custom machines: Cooking Pot / Cutting Board / fork uses inherit the FD gates. | 1.1.0.0.0 |
| `expandeddelight` | Expanded Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). **Juicer (process):** `getMatchingRecipe` → empty while the juicing holder is locked, so the juice does not start; insert stays allowed. Cooking Pot / stove inherit the FD gates. Config `mixins.delight_addons` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** `expandeddelight:juicing/…` ids for the Juicer. | 1.1.0.0.0 |
| `brewinandchewin` | Brewin' And Chewin' | Mixins (**1.21.1 only**). **Keg (process):** `getMatchingRecipe` → empty while the `brewinandchewin:fermenting` holder is locked, so fermentation does not start; item / fluid insert stays allowed; the Keg re-scans after unlock without moving items. Config `mixins.brewin_and_chewin` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** type `brewinandchewin:fermenting`. | 1.1.0.0.0 |
| `garnished` | Create: Garnished | Mixins (**1.21.1 only**; Create runtime). Fan processing types (`garnished:freezing` + 16 `garnished:*_dye_blowing` recipe types) are gated by the **addon fan-type catch-all** (`mixins.create_fan_types`); all other machines (mixing, crushing, milling, …) run Create's own types and inherit `mixins.create`. **Owner:** thrower UUID / null OK (fan). | 1.1.0.0.0 |
| `dndesires` | Create: Dreams n' Desires | Mixins (**1.21.1 only**; Create runtime). Fan processing types (`dndesires:sanding`, `seething`, `freezing`, `dragon_breathing`) are gated by the **addon fan-type catch-all** (`mixins.create_fan_types`); Gold Mixer / other basin machines run Create's own types and inherit `mixins.create` (BasinOperating). **Owner:** thrower UUID / null OK (fan). | 1.1.0.0.0 |
| `create_diesel_generators` | Create: Diesel Generators | Mixins (**1.21.1 only**; Create runtime). **Process (recipe must not start):** Distillation Tank (`createdieselgenerators:distillation`; `getMatchingRecipes` strips locked holders), Bulk Fermenter (`bulk_fermenting`, same), Basin Spout Casting (`casting`; spout `fillBlock` cancelled for the spout owner). **Player-interactive:** Wire Cutters / Hammer right-click **use** cancelled while the `wire_cutting` / `hammering` single-item recipe is locked for the using player (held stack = input). Basin fermenting runs through the Create basin mixins. Insert stays allowed everywhere. Config `mixins.create_diesel_generators` default **on**. **Owner:** machines = `MachineOwners`; tools = player; **no owner still applies**. Additional types: `createdieselgenerators:basin_fermenting`, `wire_cutting`, `hammering`. | 1.1.0.0.0 |
| `ars_additions` | Ars Additions | Mixins (**1.21.1 only**; requires Ars Nouveau). Apparatus / Enchantment / Glyph / Crush recipes ship on the standard Ars Nouveau types and inherit `mixins.ars_nouveau`. **Enchanting Wixie Cauldron:** dedicated mixin strips locked vanilla crafting ids from its `getRecipesForStack` override (the base Wixie mixin does not see the override). Config `mixins.ars_additions` default **on** (needs `mixins.ars_nouveau`). **Owner:** same as Ars Nouveau paths. | 1.1.0.0.0 |
| `fluxnetworks` | Flux Networks | Mixins (**1.21.1 only**). **In-world flux dust recipe:** the obsidian-bonk conversion (redstone ItemEntity below obsidian, bedrock / flux block two below) is cancelled when the synthetic id is locked for the clicking player with `recipes: ["fluxnetworks:flux_dust"]` — the setup stays in place and unlock needs no re-build. **Crafting recipes** (flux dust -> blocks, storage upgrade, config wipe) are vanilla shaped / shapeless crafts and inherit the vanilla crafting lock. Config `mixins.flux_networks` default **on**. **Subject:** clicking player. | 1.1.0.0.0 |
| `create_mechanical_extruder` | Create: Mechanical Extruder | Mixins (**1.21.1 only**; Create + Mechanicals Lib runtime). **Extruder (process):** `getRecipe` returns empty while the `create_mechanical_extruder:extruding` holder is locked, so the cycle never actuates — side blocks are not consumed, no output is rolled; re-scans after unlock without moving blocks. Covers andesite + brass machines (single abstract BE). Config `mixins.mechanical_extruder` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. Use `recipe_types: ["create_mechanical_extruder:extruding"]` or recipe IDs such as `create_mechanical_extruder:extruding/obsidian`; the same lock covers both Andesite and Brass extruders. | 1.1.0.0.0 |
| `tfmg` | Create: The Factory Must Grow (community edition) | Mixins (**1.21.1 only**; Create runtime). **Process (recipe must not start):** Coke Oven (`tfmg:coking`), Blast Stove (`tfmg:hot_blast`), Casting Basin (`tfmg:casting`), Distillation Tower (`tfmg:distillation`), Blast Furnace (`tfmg:industrial_blasting`), Winding Machine (`tfmg:winding`), Vat (`tfmg:vat`), Polarizer (`tfmg:polarizing`, static lookup + lightning conversion) — `findRecipe` / `getMatchingRecipe` / static lookup return nothing while locked, mid-cycle wraps clear a recipe that got locked after acquisition, so no output is ever rolled. Insert stays allowed. Config `mixins.tfmg` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. | 1.1.0.0.0 |
| `createbigcannons` | Create Big Cannons | Mixins (**1.21.1 only**; Create runtime). **Block-recipe machines (recipe must not start):** cannon drill boring (`createbigcannons:drill_boring` — locked recipe resolves as unmatched, drill stalls), built-up heating (`built_up_heating` — wand / heating never assembles the barrel), cannon casting (`cannon_casting` — cast reports invalid casting, never assembles). Lock block recipes with `recipes`, using the file IDs under `data/<namespace>/createbigcannons/block_recipes/` (e.g. `createbigcannons:built_up_steel_cannon_barrel`). **Inherited gates:** melting = Create base basin gate; munition assembly = vanilla crafting / deployer. Config `mixins.create_big_cannons` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. Melting type: `createbigcannons:melting`. | 1.1.0.0.0 |
| `draconicevolution` | Draconic Evolution | Mixins (**1.21.1 only**; Brandon's Core runtime). **Fusion Crafting (process):** after `startCraft` commits the holder, a locked `draconicevolution:fusion_crafting` recipe is cleared and the start is cancelled — the core never reaches START. Injectors / pedestal insert stays allowed. Config `mixins.draconic_evolution` default **on**. **Owner:** `MachineOwners` on the core; **no owner still applies**. | 1.1.0.0.0 |
| `ad_astra` | Ad Astra | Mixins (**1.21.1 only**; Resourceful Lib / Common Storage Lib runtime). **Process (recipe must not start):** Compressor, Oxygen Loader, Fuel Refinery, Cryo Freezer (`canCraft` false while locked), NASA Workbench (`canCraft` false for the whole 14-slot craft), Etrionic Blast Furnace (`canCraft` vanilla blasting + `canCraftAlloying`). A locked lookup clears the stored recipe. Insert stays allowed. Config `mixins.ad_astra` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** types `ad_astra:compressing`, `oxygen_loading`, `refining`, `cryo_freezing`, `nasa_workbench`, `alloying`. Etrionic Blast Furnace blasting uses vanilla `minecraft:blasting`. | 1.1.0.0.0 |
| `nautec` | NauTec / Nautec 2 | Mixins (**Nautec 2: 26.1.2 and 1.21.1**; **original NauTec: 1.21.1 only**). Same mod id `nautec`; the two jars cannot load together. **Nautec 2 process (recipe must not start):** Mixer, Pressure Forge, Incubator, Mutator, Laser Crafting Matrix, Resonance Chamber, Aquatic Catalyst, Abyssal Enchanter, Laser Purification (vanilla smelting ids), Combustion Dynamo additive, BioReactor colony feeding. **In-world:** item etching and laser item transformation. **Player-interactive:** Augmentation Station start. **Original NauTec:** Mixer, Incubator, Mutator, Aquatic Catalyst, laser transformation, item etching, Augmentation Station. Insert stays allowed. Config `mixins.nautec` default **on**. **Owner:** machines = `MachineOwners`; augmentation = player; etching / laser transform = thrower when present; **no owner still applies**. **Matchers:** types **Nautec 2:** `nautec:mixing`, `pressure_forging`, `bacteria_incubation`, `bacteria_mutation`, `laser_crafting`, `resonance_crafting`, `aquatic_catalyst_channeling`, `laser_enchanting`, `augmentation`, `item_transformation`, `item_etching`, `colony_feeding`, `combustion_additive`. **Original NauTec:** `nautec:mixing`, `bacteria_incubation`, `bacteria_mutation`, `aquatic_catalyst_channeling`, `augmentation`, `item_transformation`, `item_etching`. | 1.1.0.0.0 |
| `stellaris` | Stellaris | Mixins (**26.1.2 and 1.21.1**; Potentials runtime). **1.21.1 process:** Fuel Refinery, Water Separator, Rocket Station (`CachedCheck.getRecipeFor` empty while locked). **26.1.2 process:** Fuel Refinery, Electrolyzer, Blender (incl. vanilla crafting fallback), Engineering Station. **26 vaccine (player-interactive):** result stays empty for the interacting player. Insert stays allowed. Config `mixins.stellaris` default **on**. **Owner:** machines = `MachineOwners`; vaccine = player; **no owner still applies**. **Matchers:** types **1.21.1:** `stellaris:fuel_refinery`, `stellaris:water_seperator`, `stellaris:rocket_station`. **26.1.2:** `stellaris:blending`, `electrolyze`, `fuel_refinery`, `rocket_station`, `vaccine`. | 1.1.0.0.0 |
| `pneumaticcraft` | PneumaticCraft: Repressurized | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Pressure Chamber (locked recipes never enter the applicable list, including disenchant / enchant variants), Thermopneumatic Processing Plant, Refinery, Fluid Mixer (cached holder empty; mid-cycle lock clears the active recipe), Assembly drill / laser / drill+laser (locked recipes stripped from the program list and IO pickup). **Heat Frame:** locked cooling recipes and vanilla smelting ids resolve as unmatched. **Explosion crafting:** locked `explosion_crafting` holder yields no conversion. Insert stays allowed. Config `mixins.pneumaticcraft` default **on**. **Owner:** machines = `MachineOwners`; heat frame = BE under the frame when present; explosion = world stages; **no owner still applies**. **Matchers:** types `pneumaticcraft:pressure_chamber`, `thermo_plant`, `refinery`, `fluid_mixer`, `assembly_drill`, `assembly_laser`, `assembly_drill_laser`, `heat_frame_cooling`, `explosion_crafting`. | 1.1.0.0.0 |
| `apotheosis` | Apotheosis | Mixins (**26.1.2 and 1.21.1**; Placebo + Apothic Attributes runtime). **Player-interactive:** Salvaging Table (locked matches stripped from `findMatch`), Reforging Table (`getRecipeFor` null; result cannot be taken), Gem Cutting Table (`clickMenuButton` cancelled). Smithing-table recipes (`socketing`, `add_sockets`, `withdrawal`, `malice`, `supremacy`, `unnaming`, charm infusion) inherit the vanilla **smithing** gate. Insert stays allowed. Config `mixins.apotheosis` default **on**. **Subject:** interacting player. **Matchers:** types `apotheosis:salvaging`, `reforging`, `purity_upgrade`. | 1.1.0.0.0 |
| `apothic_enchanting` | Apothic Enchanting | Mixins (**26.1.2 and 1.21.1**; optional Apotheosis module). **Player-interactive:** enchanting-table infusion. A locked infusion click is cancelled **before** XP / lapis are spent; `InfusionRecipe.findMatch` returns null while locked. Types `apothic_enchanting:infusion`, `keep_nbt_infusion`. Config `mixins.apotheosis` default **on**. **Subject:** interacting player. | 1.1.0.0.0 |
| `forbidden_arcanus` | Forbidden & Arcanus | Mixins (**26.1.2 and 1.21.1**; Valhelsia Core runtime). **Process (recipe must not start):** **1.21.1** Clibano combustion (`canSmelt` false while locked). **26.1.2** Clibano melting / alloying and Essence Cauldron `essence_transform` (locked lookup empty). **Player-interactive:** Hephaestus ritual start returns false when the ritual **registry** id is locked (`forbidden_arcanus:draco_arcanus_boots`). Insert stays allowed. Config `mixins.forbidden_arcanus` default **on**. **Owner:** Clibano / cauldron = `MachineOwners`; ritual = player; **no owner still applies**. **Matchers:** types **1.21.1:** `forbidden_arcanus:clibano_combustion`. **26.1.2:** `forbidden_arcanus:clibano_melting`, `clibano_alloying`, `essence_transform`. Lock Hephaestus rituals with `recipes`. | 1.1.0.0.0 |
| `botania` | Botania Revived | Mixins (**26.1.2 and 1.21.1**; Patchouli runtime). **Process (recipe must not start):** Petal Apothecary, Runic Altar, Botanical Brewery, Mana Pool, Terra Plate, Pure Daisy, Orechid / Ignem / Marimorphosis, Alfheim elven trade, Dendric Suffuser, Crafty Crate (vanilla crafting ids, including last-recipe `byKey`). Locked lookups resolve as unmatched. Insert / throw stays allowed. Config `mixins.botania` default **on**. **Owner:** petal / mana pool = thrower UUID when present; else `MachineOwners`; **no owner still applies**. **Matchers:** types `botania:petal_apothecary`, `runic_altar`, `brew`, `mana_infusion`, `terra_plate`, `pure_daisy`, `state_copying_pure_daisy`, `orechid`, `orechid_ignem`, `marimorphosis`, `elven_trade`, `tree_suffusion`. | 1.1.0.0.0 |
| `actuallyadditions` | Actually Additions | Mixins (**1.21.1 only**). **Process (recipe must not start):** Crusher, Empowerer, Fermenting Barrel, Canola Press, Coffee Machine (`coffee_ingredient` effects), Atomic Reconstructor conversion / color lenses (tick **and** redstone `activateOnPulse`). Locked lookups resolve as unmatched while the machine runs. Insert stays allowed. Coffee bean storage is tag-based and stays allowed. Config `mixins.actuallyadditions` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** types `actuallyadditions:crushing`, `empowering`, `fermenting`, `pressing`, `laser`, `coffee_ingredient`, `color_change`. | 1.1.0.0.0 |
| `mysticalagradditions` | Mystical Agradditions | Inheritance (**26.1.2 and 1.21.1**). No addon machine. Infusion / awakening / reprocessor recipes run on Mystical Agriculture machines and inherit `mixins.mysticalagriculture`. Crafting-table recipes inherit the vanilla crafting lock. **Matchers:** types Mystical Agriculture types, e.g. `mysticalagriculture:infusion`, `awakening`, `reprocessor`. | 1.1.0.0.0 |
| `justdirethings` | Just Dire Things | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** goo spread (`goospread`, plus 1.21.1 `goospread_tag`) and in-world fluid drop (`fluiddrop`). Locked matches do not convert. Paxel / ability recipes inherit the vanilla **smithing** lock. Config `mixins.justdirethings` default **on**. **Owner:** goo = `MachineOwners` when claimed; fluid drop = thrower UUID when present; **no owner still applies**. | 1.1.0.0.0 |
| `justdynathings` | Just Dyna Things | Mixins (**26.1.2 and 1.21.1**; requires Just Dire Things; 26 also CakeStickLib). **1.21.1 process:** Paradox Mixer (`paradox_mixer`), Reforger (`reforger`). **26.1.2 process:** fluid mixer (JDT `fluiddrop` ids), Ferricore / Blaze Gold / Eclipse Alloy anvil fuel recipes, Paradox infusion (`paradox_infusion`). Locked lookups resolve as unmatched. Insert stays allowed. Config `mixins.justdynathings` default **on**. **Owner:** machines = `MachineOwners`; paradox infusion = thrower when present; **no owner still applies**. | 1.1.0.0.0 |
| `ars_technica` | Ars Technica | Mixins (**1.21.1 only**; Ars Nouveau + Create runtime). Apparatus recipes inherit Ars Nouveau. Glyphs Press / Pack / Carve / Polish / Whirl / Apply / Obliterate / Fuse / Telefeast execute Create **or** vanilla holder ids (pressing, compacting, crafting pack, stonecutting, cutting, sandpaper, crushing, splashing, haunting, item application, mixing, filling); a locked holder does not convert. Config `mixins.ars_technica` default **on**. **Subject:** casting player when present; spell entities reuse the UUID stored at spawn. | 1.1.0.0.0 |

Install **either** `polymorph` **or** `polymorph_plus`, never both. AE2 Transform supports only `world` stages ([details](#limited-stage-type-paths)). Processing patterns have no recipe id: gate the external machine instead.

**AE2 / RS stage feedback:**
- **AE2 submit (Craft Confirm → error dialog):** still returns `INCOMPLETE_PLAN` for AE2 control flow. AS sends **S2C only** (no action-bar under the GUI). Client applies `another_stages.ae2.craft_blocked` / `_recipe` onto `CraftErrorScreen` when the pending flag is set (`setTextContent` late-apply so S2C can arrive after `<init>`). AE2’s global incomplete-plan lang is unchanged for non-stage failures.
- **AE2 encode:** still uses action-bar + the same S2C flag for consistency.
- **RS autocraft / craft-grid:** RS `MessagePacket` toast only (`another_stages.rs.craft_blocked` / `_recipe`) — **no** action-bar.
- **RS encode:** action-bar + RS toast (`another_stages.rs.encode_blocked` / `_recipe`).

Machines re-check locks on the next tick after a stage change (no need to reinsert items).

---

### Limited stage-type paths

| Path | Only compatible | What is gated |
|------|-----------------|---------------|
| AE2 in-world **Transform** (`TransformLogic`) | `world` | Transform must not start / consume |

Machines without an owner still apply stage locks (insert OK / no work / no consume).
