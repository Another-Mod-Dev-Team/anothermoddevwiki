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
| Farmer's Delight stove family + MND Blazier + Expanded Delight Juicer + Brewin' And Chewin' Keg (1.21.1); catch-all addon fan types (Create: Garnished, Dreams n' Desires); Create: Diesel Generators; Ars Additions (1.21.1) | Another Stages 1.2.0.0.0 |
| Flux Networks (in-world dust bonk) + Create: Mechanical Extruder (1.21.1) | Another Stages 1.2.0.0.0 |
| Farmer's Delight **Stove** gate (26.1.2 — same `getCookingRecipe` wrap as 1.21.1; FD Neoforged) | Another Stages 1.2.0.0.0 |
| **TFMG Community Edition** (8 machine recipe types) + **Create Big Cannons** (3 block-recipe machines) (1.21.1) | Another Stages 1.2.0.0.0 |
| **Draconic Evolution** fusion crafting + **Ad Astra** machines + original **NauTec** (1.21.1); **NauTec 2**, **Stellaris**, **PneumaticCraft: Repressurized** (26.1.2 and 1.21.1) | Another Stages 1.2.0.0.0 |
| **Apotheosis** (+ Apothic Enchanting infusion), **Forbidden & Arcanus**, **Botania Revived** (26.1.2 and 1.21.1); **Actually Additions** (1.21.1) | Another Stages 1.2.0.0.0 |
| **Just Dire Things** + **Just Dyna Things** (26.1.2 and 1.21.1); **Mystical Agradditions** inheritance; **Ars Technica** Create-recipe glyphs (1.21.1) | Another Stages 1.2.0.0.0 |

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
| `overlay` (default) | Recipe stays listed; red tint; lock badge (`textures/stage_locking/recipe_locked.png`, 16×16) in `overlay_corner`. Hover badge for lock tip. |
| `hide` | Recipe removed from JEI while the rule applies. |

After a stage grant or loss, JEI hide/unhide runs on the **next client tick**. The final hidden set is the same as before; a 20-tick poll remains as a fallback if a tick is missed. Heavy hide scans may finish across several ticks, then apply that same set.

Craft/process enforcement is **always server-side** when the rule applies. REI/EMI are not wired yet.

**Recipe viewer (JEI / EMI / REI):** listing only `minecraft:smelting` does not lock blasting/smoking — add those types too if needed. Prefer `recipes: ["mod:exact_id"]` for mod viewer wrappers that do not expose a clean `RecipeHolder`. AS ships plugins for JEI, EMI, and REI; on **26.1.2** EMI has no official build yet (unofficial jars may exist and are untested) — treat EMI coverage as best-effort until an official port.

**26.1.2 client recipe holders:** vanilla clients no longer keep a full `RecipeManager`. Another Stages requests every registered `RecipeType` on datapack sync and caches NeoForge `RecipesReceivedEvent` `RecipeMap`. Overlay / hide recover datapack ids from that map by holder identity, then `equals`, then `byKey` when the id is already known. Dedicated-server clients use the same synced map. Singleplayer still falls back to the integrated server. Side effect: join / reload sends recipe holders to the client (larger sync than a stock 26 client). This recovery is client JEI only; craft / process gates stay server-side.

**Utils JEI wrappers (Ancient Tablet / Factory):** JEI shows custom records (`AncientTabletJeiRecipe` / `FactoryJeiRecipe`), not always a live `RecipeHolder`. AS resolves the holder from the **client** `RecipeManager` (synced on dedicated servers and singleplayer) when the recipe id is known, then falls back to the integrated server RecipeManager in SP/dev, and otherwise probes wrapper `inputs()` / `outputs()` plus a soft type map (`iska_utils:ancient_tab` / `iska_utils:factory`). So `recipe_types`, `outputs`, and `inputs` work in JEI for those categories — not only exact `recipes: []`. Pattern Crafter already uses vanilla `RecipeHolder` crafting ids.

**Forestry CE machine recipes in JEI (1.21.1 only):** Forestry CE `3.0.0-alpha10` registers **bare** `IForestryRecipe` values in JEI (carpenter, centrifuge, squeezer, still, fermenter, smelter, thermionic fabricator craft, moistener). `RecipeUtils.getRecipes` unwraps each `RecipeHolder` to the recipe value. Those objects are **not** `RecipeHolder`, Forestry categories do **not** implement `getRegistryName`, and alpha10 recipes have **no** `id` field / `getId()`. AS recovers the datapack `RecipeHolder` from the client / synced / integrated-server `RecipeManager` by identity, then `equals` (current machine recipes are records), scanning carpenter / centrifuge / squeezer / squeezer container / still / fermenter / smelter / fabricator / moistener / hygroregulator. The lock id is `RecipeHolder.id()` (datapack path, e.g. `forestry:carpenter/ash_brick`). Overlay/hide and `recipe_types` / `outputs` / `inputs` then match the same way as holder-based JEI recipes. If the holder is still missing, the bare `IForestryRecipe` still supplies `getType()` and recipe I/O so those matchers can lock JEI. Machine process gating uses the same holder lookup.

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Forestry machine categories | Runtime effect: wash+badge or hide on the Forestry JEI layout when a matching stage rule is active. Does **not** change machine process gating (that already recovers the same holder id). |
| Id source | `RecipeHolder.id()` after recovering the holder from the bare JEI recipe. Datapack path, e.g. `forestry:carpenter/ash_brick`, `forestry:centrifuge/…`. Alpha10 JSON files do **not** contain an `"id"` field; the id is the datapack resource path. | Matcher `recipes` uses that registry id (exact / `@mod` / `regex:`). If recovery fails, `recipes` cannot match this JEI entry. |
| Holder recovery | Scan client `RecipeManager`, connection synced manager, and SP integrated server. Match `holder.value() == jeiRecipe`, then `holder.value().equals(jeiRecipe)`, on carpenter / centrifuge / squeezer / squeezer container / still / fermenter / smelter / fabricator / moistener / hygroregulator. Prefer `recipe.getType()` first, then the full type list. | Needed so `recipes`, `recipe_types` (e.g. `forestry:centrifuge`, `forestry:carpenter`), `outputs`, and `inputs` can match through the holder. Matchers still **AND**: empty list ignored; `recipes` + `recipe_types` both required when both are set. Exact `recipes: ["forestry:…"]` only works after the holder (and therefore the id) is recovered. If no holder is recovered, AS still reads type and I/O from the bare `IForestryRecipe` JEI object. |
| Side effects | Client JEI only | Overlay/hide uses the **client player** stages (same as other JEI recipe locks). Dedicated-server client still recovers holders from the synced client RecipeManager. Machine lock is server-side and independent of JEI. |
| Worktable JEI | Vanilla crafting `RecipeHolder` ids | Unchanged. The Worktable craft gate uses the same selected vanilla holder, so `recipes`, `recipe_types`, `outputs`, and `inputs` all lock Worktable crafts — `outputs: ["minecraft:torch"]` is enough; an exact recipe id is not required. |
| Config | `mixins.forestry` default **on** | Machine mixins no-op when `false`. JEI id restore still scans holders whenever Forestry recipes appear in JEI. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide (hardcore item hide only). JEI categories **without** a datapack recipe id are not locked this way: bee/tree mutations, products, rainmaker fuels, charcoal pile. Hygroregulator / squeezer container ids are restored **if** a viewer ever exposes those `IForestryRecipe` values; Forestry’s factory JEI plugin does not list them as separate categories today. Thermionic Fabricator smelting recipes (e.g. melting glass, sand, or wax into liquid glass) cannot be locked. No Forestry CE build on 26.1.2. |
| Fabricator smelting | — | Thermionic Fabricator smelting recipes (melting glass, sand, wax, etc. into molten fluids such as `forestry:liquid_glass`) **cannot be locked**. Only Thermionic Fabricator **craft** recipes (e.g. `forestry:fabricator/solar_cell`) can be stage-gated. |

**Integrated Dynamics machine recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object (26.1.2) | `RecipeHolder` for Squeezer, Drying Basin, Mechanical Squeezer, Mechanical Drying Basin | Overlay/hide uses `RecipeHolder.id()` like vanilla JEI categories. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). |
| JEI recipe object (1.21.1) | `SqueezerRecipeJEI` / `DryingBasinRecipeJEI` / `MechanicalSqueezerRecipeJEI` / `MechanicalDryingBasinRecipeJEI` wrappers (not a `RecipeHolder`). Default `getRegistryName` returns null for these wrappers. | AS recovers the datapack `RecipeHolder` from the client / synced / SP `RecipeManager` by recipe identity then `equals`. Lock id is `RecipeHolder.id()` (datapack path, e.g. `integrateddynamics:squeezer/base/liquid_chorus`). |
| Recipe type ids | `integrateddynamics:squeezer`, `squeezer_facade`, `drying_basin`, `mechanical_squeezer`, `mechanical_squeezer_facade`, `mechanical_drying_basin` | `recipe_types` matches these **RecipeType** registry ids, **not** JEI category UIDs and **not** the serializer. `recipe_types: ["integrateddynamics:squeezer"]` locks every manual Squeezer recipe; it does **not** lock Mechanical Squeezer unless you also list `integrateddynamics:mechanical_squeezer`. |
| Recipe ids | Datapack path, e.g. `integrateddynamics:squeezer/base/liquid_chorus`, `integrateddynamics:drying_basin/base/crystalized_chorus_block` | Matcher `recipes` uses that registry id (exact / `@mod` / `regex:`). |
| Facade recipes | Types `integrateddynamics:squeezer_facade` and `integrateddynamics:mechanical_squeezer_facade`; ids e.g. `integrateddynamics:squeezer/convenience/squeezer_facade` | Same machine gates as other Squeezer recipes. |
| Side effects | Client JEI only for overlay/hide | JEI uses the **client player** stages. Machine / IC lock is server-side. |
| Config | `mixins.integrateddynamics` default **on** | Machine and IC mixins no-op when `false`. 1.21.1 JEI id restore still scans wrappers whenever they appear in JEI. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide (hardcore item hide only). JEI coverage needs the JEI plugin bundled with Integrated Dynamics. |

**Farmer's Delight / Slice & Dice recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for Cooking Pot (`farmersdelight:cooking`) and Cutting Board (`farmersdelight:cutting`) on **26.1.2 and 1.21.1** | Overlay/hide uses `RecipeHolder.id()`. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). |
| Stove | Uses vanilla **campfire cooking** holders (`minecraft:campfire_cooking`) | The FD **Stove** (and the End's Delight / My Nether's Delight stoves, which extend it) cooks with campfire recipe ids. Lock the campfire recipe id / type; the stove stops cooking while locked. A stove-only id does **not** exist. The same campfire lock also gates vanilla Campfire when `mixins.campfire` is on. |
| Blazier (My Nether's Delight) | The Blazier cooks **vanilla cooking recipes** (smelting / blasting / smoking / campfire ids) plus the MND `minecraft:smoking`-style data. | Lock the vanilla cooking id / type. A locked Blazier recipe does **not** start; insert stays allowed. The Blazier does **not** cook `farmersdelight:cooking` ids (those are the Cooking Pot, which inherits the FD gate). |
| Juicer (Expanded Delight) | Type ids under `expandeddelight:…` (juicing recipes) | `recipe_types` / `recipes` match the juicing holders; a locked juice does **not** start. |
| Slice & Dice (1.21.1) | Create-like cutting processing recipes from the Slicer (`sliceanddice`) | Basin path uses Create basin mixins. Belt/world path uses `SlicerBlockEntityMixin`. Documented on the `sliceanddice` full-support row. |
| Config | `mixins.farmersdelight` default **on**; `mixins.delight_addons` default **on** (Blazier / Juicer); `mixins.sliceanddice` default **on** (1.21.1) | Mixins no-op when `false`. Stove gate is part of `mixins.farmersdelight` (`AbstractStoveBlockEntity`); addon-specific machines use `mixins.delight_addons`. |
| Does **not** | — | Decomposition JEI dummy has no datapack craft id. FD **crafting-table** recipes (`farmersdelight:dough`, food serving, …) are already gated by the vanilla crafting lock. FD **vanilla smelting/smoking/campfire** recipes inherit those vanilla process locks. |

**Farmer's Delight addons (End's / Ocean's / My Nether's / Expanded Delight):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Coverage | End Stove (End's Delight), Nether Stove (My Nether's Delight) extend FD `AbstractStoveBlockEntity` — the FD stove gate covers them with **no addon mixin**. Ocean's Delight adds no custom machines. | Cooking Pot / Cutting Board menus inherit the FD mixins too. |
| Stove recipe ids | Vanilla **campfire cooking** ids, as the FD stove | Same lock as the FD stove. |
| Blazier | `mynethersdelight` Blazier cooks vanilla cooking ids | Dedicated mixin gated by `mixins.delight_addons`. |
| Juicer | `expandeddelight` Juicer juicing ids | Dedicated mixin gated by `mixins.delight_addons`. |
| Juicer JEI | Bare `JuicerRecipe` values (`holder.value()`); category has no `getRegistryName` | AS recovers the datapack holder from the client / synced / SP `RecipeManager`. Overlay / hide uses `RecipeHolder.id()`. Matchers apply (AND) after recovery. |
| Cheese fermenting JEI | `CheeseFermentingDummy` display record | **No** datapack recipe id — overlay / hide cannot lock this dummy. |
| MND Forgetting JEI | `ForgotingDummy` display record | **No** datapack recipe id — overlay / hide cannot lock this dummy. Blazier cooking still uses vanilla cooking holders. |
| Config | `mixins.delight_addons` default **on** | Only the Blazier / Juicer mixins; stove inheritance is part of `mixins.farmersdelight`. JEI id recovery still runs when those recipes appear. |

**Brewin' And Chewin' Keg:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Keg category lists `KegFermentingPouringRecipe` wrappers, **not** `RecipeHolder`. The wrapper stores the fermenting datapack id on `getId()` (e.g. `brewinandchewin:fermenting/beer_from_water`). | Overlay / hide uses that fermenting id. AS then recovers the fermenting `RecipeHolder` by that id so `recipe_types` (`brewinandchewin:fermenting`), `outputs`, and `inputs` apply (AND). Default `recipe_viewer` is overlay. Pouring (`keg_pouring`) is a separate non-craft interaction. Cheese aging JEI (`CheeseAgingRecipe`) is a display conversion with **no** datapack id. |
| Process | `getMatchingRecipe(KegRecipeWrapper)` → empty while locked | Fermentation does **not** start; inserting items into the Keg stays allowed; the Keg re-scans after a stage grant without moving items. |
| Keg pouring | The pour-a-drink interaction (`keg_pouring` ids) is **not** a craft | Serving a drink from the Keg is not gated here; only fermentation is stage-locked. |
| Config | `mixins.brewin_and_chewin` default **on** | Mixin no-ops when `false`. |

**Ars Additions (1.21.1):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Inherited recipes | Apparatus (`ars_nouveau:enchanting_apparatus`, `ars_nouveau:enchantment`), Glyph, Crush, and other Ars types | Ars Additions ships its recipes on the standard Ars Nouveau types, so the Ars Nouveau mixins gate them with no extra work. |
| Enchanting Wixie Cauldron | The Ars Additions cauldron **overrides** `getRecipesForStack`, so the base Wixie mixin does not see it | Dedicated mixin strips locked vanilla crafting ids from its wrapper, gated by `mixins.ars_additions` (requires `mixins.ars_nouveau`). |
| Ars-only types | `ars_additions:locate_structure`, `ars_additions:charm_charging`, `bulk_scribing`, `imbue_scroll`, `source_spawner` | These run through Ars Additions own machines/items; stage rules match them with `recipe_types` / `recipes` only where a datapack holder is resolved by the base Ars mixins. |
| Config | `mixins.ars_additions` default **on** | Wixie mixin no-ops when `false`. |

**Create addon fan processing (catch-all; Garnished, Dreams n' Desires, Create Dragons Plus, …):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Mechanism | Wrap the `FanProcessingType.canProcess` / `process` call sites inside `FanProcessing` (ItemEntity and belt) | Every registered addon fan type is checked by **registry id** — no per-type mixin and no interface `@WrapMethod`. The four vanilla Create types (`create:blasting`, `create:smoking`, `create:haunting`, `create:splashing`) keep their dedicated mixins and are skipped by the catch-all to avoid double gating. |
| Recipe type resolution | The addon registers the fan type and the recipe type under the **same id** (e.g. `garnished:freezing`, `garnished:red_dye_blowing`, `dndesires:sanding`, `dndesires:seething`, `dndesires:dragon_breathing`) | The gate looks the `RecipeType` up by that id and stage-gates the matching single-item recipe. A fan type without a matching `RecipeType` is not gated (nothing to lock). |
| Subject | The ItemEntity **thrower** UUID (same as vanilla Create fans, via `CreateFanSubject`); `null` = world stages | Player-stage rules stay fail-closed without a thrower. |
| Config | `mixins.create_fan_types` default **on** | Catch-all no-ops when `false`; per-type vanilla fan mixins stay on `mixins.create`. |

**Create: Diesel Generators:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Distillation Tank | Type `createdieselgenerators:distillation` (e.g. `createdieselgenerators:distillation/crude_oil`) | `getMatchingRecipes` strips locked holders, so the tower never starts the craft. Fluid insert stays allowed; the tower re-scans after unlock. |
| Bulk Fermenter | Type `createdieselgenerators:bulk_fermenting` (e.g. `…/magma_cream`, `…/lava`) | Same gate; the fermenter never starts a locked craft. |
| Basin fermenting | Type `createdieselgenerators:basin_fermenting` | Runs through the Create **Basin** mixins already (`mixins.create`). |
| Basin Spout Casting | Type `createdieselgenerators:casting` (e.g. `createdieselgenerators:casting/chocolate_bar`) | The spout's `fillBlock` is cancelled while the casting holder is locked for the **spout owner** (`MachineOwners`; no owner still applies). |
| Wire cutters / Hammer (in-world tools) | Types `createdieselgenerators:wire_cutting`, `createdieselgenerators:hammering` | Right-click **use** with the tool is cancelled when the matching single-item recipe is locked for the **using player**. The held stack is the recipe input. |
| JEI recipe object | `RecipeHolder` for all CDG types | Overlay/hide uses `RecipeHolder.id()`; matchers apply (AND). Distillation / bulk fermenting recipes are bare `Recipe` values inside the BEs, but JEI and the datapack both use the holder id. |
| Config | `mixins.create_diesel_generators` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Compression molding / oil pumps are Create-process or non-craft paths; wire-cutting / hammering **compat** recipes for other mods inherit that mod's lock when processed by that mod's machine. |

**Flux Networks:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Flux dust in-world recipe | Synthetic id `fluxnetworks:flux_dust` — there is **no** datapack recipe for the dust | When Flux `enableFluxRecipe` is on, left-clicking an **obsidian** block with a redstone ItemEntity below it and **bedrock** (or flux block) two below converts the redstone into flux dust. A `stage_recipe` rule with `recipes: ["fluxnetworks:flux_dust"]` cancels the conversion for the clicking player; obsidian / redstone / base block stay in place, so granting the stage unlocks the very next left click with no re-setup. |
| Flux dust JEI | Dummy `CreatingFluxRecipe` record (base / crusher / input / output), **not** a `RecipeHolder` | Overlay / hide maps that dummy to `fluxnetworks:flux_dust`. Use `recipes: ["fluxnetworks:flux_dust"]`. `recipe_types` does **not** match a `RecipeType` (there is none). `outputs` / `inputs` do **not** read the dummy (`output()` / `input()`, not a datapack holder). Default `recipe_viewer` is overlay. Client JEI only; the bonk gate stays on the clicking player. |
| Crafting recipes | Vanilla `crafting_shaped` / `crafting_shapeless` ids (e.g. `fluxnetworks:flux_controller`, `fluxnetworks:basic_flux_storage`) | Normal vanilla crafting lock — no Flux-specific rule needed. |
| Storage upgrade / config wipe | Custom serializers `fluxnetworks:flux_storage_recipe` / `fluxnetworks:config_wipe_recipe`, but they extend vanilla shaped / shapeless and run through the crafting table | Same vanilla crafting lock; use the recipe **ids** from `data/fluxnetworks/recipe/` (e.g. `fluxnetworks:gargantuan_flux_storage`, `fluxnetworks:wipe_flux_plug`). |
| Subject | The clicking player (LeftClickBlock) | Player-stage rules evaluate the interacting player; no `MachineOwners`. |
| Config | `mixins.flux_networks` default **on** | Dust-bonk mixin no-ops when `false`. Crafting is vanilla either way. |
| Does **not** | — | Flux network configuration / controller GUIs are not crafts. With Flux `enableFluxRecipe` off the dust has no recipe at all (creative / other mods only). |

**Create: Mechanical Extruder:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder<ExtrudingRecipe>` for type `create_mechanical_extruder:extruding` (ids e.g. `create_mechanical_extruder:extruding/obsidian`, `…/cobblestone`) | Overlay/hide uses `RecipeHolder.id()`. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). `inputs` matches recipe **items**, but extruding is mostly **block**-ingredient based — prefer `recipes` / `outputs`. |
| Process | `getRecipe` returns empty while locked | The CycleBehavior never actuates: the two side blocks (e.g. water + lava) are **not consumed** and no output is rolled. The machine re-scans after a stage grant without moving the blocks. |
| Andesite vs brass | `create_mechanical_extruder:extruding` recipes with `isAdvanced` need the brass machine | The same lock covers both machines (single abstract BE mixin); recipes whose requirement the machine cannot fulfill are already skipped by the mod itself. |
| Config | `mixins.mechanical_extruder` default **on** | Mixin no-ops when `false`. |
| Does **not** | — | The extruder crafting-table recipes (the machine blocks) inherit the vanilla crafting lock. Bonks requirement counts player hits but is part of the same recipe lock, not a separate gate. |

**TFMG (The Factory Must Grow, community edition):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Coke Oven | Type `tfmg:coking` (e.g. `tfmg:coking/coal`, `tfmg:coking/charcoal`) | `findRecipe` returns `null` while locked: the oven never starts a locked coking cycle — no coal consumed, no creosote / ash filled, no item drop. Re-scans in lazy tick after a stage grant without moving items or fluids. |
| Blast Stove | Type `tfmg:hot_blast` (`tfmg:hot_blast/hot_air`) | `findRecipe` returns `null` while locked: no hot air is produced from locked fuel combinations; input tanks stay untouched. |
| Casting Basin | Type `tfmg:casting` (e.g. `tfmg:casting/steel`, `tfmg:casting/bronze`) | `findRecipe` returns `null` while locked: no cast output is rolled from the molten metal; the fluid stays stored in the basin. |
| Distillation Tower | Type `tfmg:distillation` (e.g. `tfmg:distillation/crude_oil`) | Controller `findRecipe` returns `null` while locked: the tower never starts distilling locked fluids; fluid insert stays allowed. |
| Blast Furnace | Type `tfmg:industrial_blasting` (e.g. `tfmg:industrial_blasting/steel`) | Output-hatch `findRecipe` returns `null` while locked: the furnace never starts smelting locked ores — no flux or hot-air consumption. |
| Winding Machine | Type `tfmg:winding` | Recipe acquisition and application both gated: no spool turns, no coil output while locked. |
| Vat | Type `tfmg:vat` (multiblock; machine attachments required per recipe) | `getMatchingRecipe` returns `null` while locked: the vat never starts a locked reaction — no fluid consumption, no machine operation. |
| Polarizer | Type `tfmg:polarizing` | The static lookup (`PolarizerCommons.getRecipe`) returns empty while locked: no charge cycle in the block and **no in-world lightning conversion** (struck items keep vanilla lightning behavior). |
| Mid-cycle lock grant | Any of the above | Wrapping `manageRecipe` / `handleRecipe` / `performRecipe` clears the active recipe when it got stage-locked after acquisition — the machine never finishes a locked cycle and tanks stay consistent (drain + fill are atomic at cycle end). |
| JEI recipe object | `RecipeHolder` for all TFMG types | Overlay/hide uses the datapack id; matchers apply (AND). Machines keep bare recipe values, but JEI and datapack share the same holder ids. |
| Config | `mixins.tfmg` default **on** (needs Create) | Mixins no-op when `false`. **Owner:** `MachineOwners`; **no owner still applies**. |
| Does **not** | — | Standard Create / vanilla types used by TFMG (crushing, mixing, pressing, smelting…) inherit the Create / vanilla locks. Machine block crafts inherit vanilla crafting. `tfmg:tag_filled` is a **datagen condition**, not a recipe type. |

**Create Big Cannons:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Cannon drill boring | Type `createbigcannons:drill_boring` (block recipes, e.g. `createbigcannons:unbored_steel_cannon_layer`) | A locked boring recipe resolves as unmatched: the drill treats the unbored block as non-borable and stalls — no lubricant drained, no block state change. Re-scans after a stage grant. |
| Built-up heating | Type `createbigcannons:built_up_heating` (e.g. `createbigcannons:built_up_steel_cannon_barrel`) | Locked recipes are removed from the finder result: `tryFinishHeating` (heating tick / wand use) matches nothing and the layered barrel is never assembled; layers and fluid stay in place. |
| Cannon casting | Type `createbigcannons:cannon_casting` (e.g. `createbigcannons:unbored_bronze_autocannon_barrel`) | Locked recipes are removed from the per-layer map: the cast reports an invalid-casting error instead of starting, and `finishCasting` never assembles the cannon. Molten metal stays stored; the cast starts normally after a stage grant. |
| Melting | Type `createbigcannons:melting` (basin foundry lid) | **No dedicated mixin** — the foundry BE extends Create's `BasinOperatingBlockEntity`, so the Create base gate (`mixins.create`) blocks it via `matchBasinRecipe`. |
| Munition assembly | Types `createbigcannons:munition_fuzing`, `cartridge_assembly`, `big_cartridge_filling`, `tracer_application`, `fuze_removal`, `tracer_removal`, `autocannon_ammo_container_filling` (+ `_deployer` variants) | **No dedicated mixin** — the manual variants are vanilla crafting `CustomRecipe`s (crafting-table lock), the `_deployer` variants are injected into the Create deployer recipe search (deployer lock). |
| Block recipe ids | `data/*/createbigcannons/block_recipes/*.json` | These recipes are **not** in the vanilla RecipeManager: ids are recovered from CBC's own manager (identity scan, ~70 entries). Gate rules match the JSON file id (e.g. `createbigcannons:built_up_steel_cannon_barrel`). |
| JEI recipe object | Casting / boring / built-up heating categories list CBC `BlockRecipe` values, **not** `RecipeHolder`. Melting lists Create basin recipes. | Overlay / hide recovers the block-recipe JSON id from CBC's synced `BlockRecipesManager` by identity (same map the machine gate uses). Lock id is that JSON path (e.g. `createbigcannons:built_up_steel_cannon_barrel`). Use `recipes: ["createbigcannons:…"]`. These block recipes are **not** vanilla `RecipeType`s, so `recipe_types` / `outputs` / `inputs` do **not** match the JEI block-recipe object. Melting overlay recovers the Create basin holder from the client `RecipeManager` when the JEI object is a bare basin recipe. `HardcodedBlockRecipe` entries with no map id cannot be locked. Client JEI only. |
| Config | `mixins.create_big_cannons` default **on** (needs Create) | Mixins no-op when `false`. **Owner:** `MachineOwners`; **no owner still applies**. |
| Does **not** | — | Cannon firing / projectile impact are not crafts. Cannon block **crafting** recipes are vanilla shaped (`createbigcannons:` ids) and inherit the vanilla crafting lock. |

**Powah recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder<EnergizingRecipe>` on **26.1.2 and 1.21.1** | Overlay/hide uses `RecipeHolder.id()` (datapack path under `powah:energizing/…`, type `powah:energizing`). |
| Config | `mixins.powah` default **on** | Orb mixin no-ops when `false`. |
| Does **not** | — | Magmator / Reactor / Furnator fuels are **data maps**, not datapack craft recipes, so they cannot be locked by recipe id. |

**Mystical Agriculture recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object (26.1.2) | `RecipeHolder` for infusion, awakening, reprocessor, soul extractor, soulium spawner, enchanter, ore infuser | Overlay/hide uses `RecipeHolder.id()`. |
| JEI recipe object (1.21.1) | Bare `IInfusionRecipe` / `IAwakeningRecipe` / `IEnchanterRecipe` / `IReprocessorRecipe` / `ISoulExtractionRecipe` / `ISouliumSpawnerRecipe` (no holder, no `getRegistryName`) | AS recovers the datapack `RecipeHolder` from the client / synced / SP `RecipeManager` by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `mysticalagriculture:infusion`, `awakening`, `enchanter`, `reprocessor`, `soul_extraction`, `soulium_spawner`; **26.1.2 also** `mysticalagriculture:ore_infusion` | `recipe_types` matches these **RecipeType** ids, not JEI category UIDs. |
| Essence Furnace | Vanilla **smelting** ids (`minecraft:…`) | Same lock as a vanilla furnace. Type `minecraft:smelting`. |
| Config | `mixins.mysticalagriculture` default **on** | Machine / Enchanter mixins no-op when `false`. 1.21.1 JEI id restore still scans MA recipes whenever they appear in JEI. |
| Does **not** | — | `farmland_till` is hoe till, not a machine recipe. `soul_jar_empty` and seed crafting-table recipes inherit the vanilla crafting lock. Crux JEI dummy has no datapack craft id. **Mystical Agradditions** adds more infusion / awakening / reprocessor recipes on these same machines; see [Mystical Agradditions](#recipe-viewer-jei-detail). |

**Oritech recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object (26.1.2) | `RecipeHolder<OritechRecipe>` | Overlay/hide uses `RecipeHolder.id()`. |
| JEI recipe object (1.21.1) | Bare `OritechRecipe` values | AS recovers the datapack holder by identity then `equals`. Machine gates also recover the real datapack id when `getRecipe()` rebuilds a holder whose id is the **recipe type** (e.g. `oritech:pulverizer`). |
| Recipe type ids (26.1.2) | `oritech:pulverizer`, `fragment_forge`, `assembler`, `foundry`, `centrifuge`, `centrifuge_fluid`, `atomic_forge`, `refinery`, `industrial_chiller`, `bedrock_extractor`, `laser`, `particle_collision`, `fuel_generator`, `bio_generator`, `lava_generator`, `steam_engine`, `reactor`, `furnace_adapter` | `recipe_types` matches these RecipeType ids. Powered Furnace adapter uses `oritech:furnace_adapter` and may also resolve vanilla smelting. |
| Recipe type ids (1.21.1) | Also `oritech:grinder`, `cooler`, `deep_drill` (pulverizer/grinder naming differs from 26) | List the type that exists on that version. |
| Config | `mixins.oritech` default **on** | Mixins no-op when `false`. 1.21.1 JEI id restore still scans Oritech recipes whenever they appear in JEI. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide. |

**Thaumaturge recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for Arcane Workbench, Crucible, Infusion / infusion enchantment / runic augment, and Dust Trigger on **26.1.2 and 1.21.1** | Overlay/hide uses `RecipeHolder.id()`. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). |
| Recipe type ids | `thaumaturge:arcane_workbench`, `thaumaturge:crucible`, `thaumaturge:infusion`, `thaumaturge:infusion_enchantment`, `thaumaturge:runic_augment`, `thaumaturge:dust_trigger` | `recipe_types` matches these **RecipeType** registry ids, **not** serializer ids such as `thaumaturge:arcane_workbench_shaped` or `thaumaturge:dust_trigger_simple`. `recipe_types: ["thaumaturge:arcane_workbench"]` locks every Arcane Workbench recipe. It does **not** lock vanilla crafting. |
| Recipe ids | Datapack path, e.g. `thaumaturge:arcane_workbench/activator_rail`, `thaumaturge:crucible/alumentum`, `thaumaturge:infusion/amulet_vis_crafted`, `thaumaturge:dust_trigger/advanced_alchemical_furnace` | Matcher `recipes` uses that registry id (exact / `@mod` / `regex:`). |
| Infernal Furnace JEI | Custom `InfernalBonusWrapper`, not a `RecipeHolder` | Process lock uses vanilla **smelting** ids (`minecraft:…`, type `minecraft:smelting`). The Infernal JEI bonus category itself is not a datapack holder, so overlay/hide on that tab is not the same as locking the smelting recipe. |
| Side effects | Client JEI only for overlay/hide | JEI uses the **client player** stages. Machine / workbench lock is server-side. |
| Config | `mixins.thaumaturge` default **on** | Mixins no-op when `false`. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide. Aspect composition / aspect-from-stacks JEI tabs have no craft recipe id. Advanced Alchemical Furnace is essentia smelting, not a datapack craft recipe. |

**Neo Vitae recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare recipe values (not `RecipeHolder`) on **26.1.2 and 1.21.1** | 26 categories implement `getIdentifier`; 1.21.1 categories implement `getRegistryName`. AS also recovers the datapack holder from the client / synced / SP `RecipeManager` by identity then `equals`. Lock id is the datapack path. |
| Recipe type ids | `neovitae:ara_vitae_recipe`, `neovitae:alchemytable`, `neovitae:flask`, `neovitae:hellfire_forge`, `neovitae:athanor`, `neovitae:array`, `neovitae:meteor` | `recipe_types` matches these **RecipeType** ids. Ara Vitae is **`neovitae:ara_vitae_recipe`**, not `neovitae:ara_vitae`. Tabula Vitae table recipes use type **`neovitae:alchemytable`**. Flask recipes use type **`neovitae:flask`**. Hellfire Forge serializers `hellfire_forge_upgrade` / `_transform` / `_spiritus_infusion` share type `neovitae:hellfire_forge`. Meteor recipes use type **`neovitae:meteor`**. |
| Recipe ids | Datapack path, e.g. `neovitae:ara_vitae/air_tool`, `neovitae:alchemytable/advance_cutting_fluid_sigil`, `neovitae:hellfire_forge/alternator`, `neovitae:array/air_sigil`, `neovitae:athanor/cutting_fluids/dustshellforged` | Matcher `recipes` uses that registry id. |
| Dedicated 26 client | Category `getIdentifier` | `recipes` still matches. Holder recovery for `recipe_types` / I/O on 26 prefers the integrated server in SP/dev. |
| Config | `mixins.neovitae` default **on** | Mixins no-op when `false`. JEI id restore still scans Neo Vitae recipes whenever they appear in JEI. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide. JEI ritual / imperfect ritual / dungeon / crystal / blood-tank wrapper tabs are not the same as the gated machine recipes. Rituals are Java / datamap entries, not datapack craft recipes. `neovitae:fluid_tiered` is a datapack-sync helper, not a machine craft. `neovitae:sentient_downgrade` is used by a ritual, not a process machine. |

**Ars Nouveau recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for Apparatus, Imbuement, Glyph (Scribes), Crush | Overlay/hide uses `RecipeHolder.id()`. |
| Recipe type ids | `ars_nouveau:enchanting_apparatus`, `ars_nouveau:enchantment`, `ars_nouveau:armor_upgrade`, `ars_nouveau:spell_write`, `ars_nouveau:prestidigitation`, `ars_nouveau:imbuement`, `ars_nouveau:glyph`, `ars_nouveau:crush` | `recipe_types` matches these **RecipeType** ids. Apparatus `getRecipe` scans the apparatus-family types (`enchanting_apparatus`, `enchantment`, `armor_upgrade`, `spell_write`, `prestidigitation`). `recipe_types: ["ars_nouveau:enchanting_apparatus"]` locks only that type; list the other apparatus types too if you want every Apparatus craft. |
| Recipe ids | e.g. `ars_nouveau:spell_bow` (type `enchanting_apparatus`), `ars_nouveau:punch_1` (type `enchantment`), `ars_nouveau:imbuement_water_essence`, `ars_nouveau:glyph_wither` | Matcher `recipes` uses that registry id. Glyph JSON files live at `data/ars_nouveau/recipe/glyph_*.json` (root recipe folder). |
| Ritual tablets vs ritual start | Tablet craft ids such as `ars_nouveau:ritual_sunrise` (vanilla shapeless). Ritual start ids such as `ars_nouveau:sunrise` | Crafting the tablet is gated by the vanilla crafting lock (`recipes: ["ars_nouveau:ritual_sunrise"]`). Starting the ritual on the Brazier uses `AbstractRitual.getRegistryName()`, which is **`ars_nouveau:` + ritual path** (`sunrise`, `awakening`, …), **not** the tablet recipe id. Lock ritual start with `recipes: ["ars_nouveau:sunrise"]`. A tablet-id rule does **not** lock ritual start. Crafting Lectern is a custom GUI: vanilla crafting ids are gated there with the interacting player. |
| Config | `mixins.ars_nouveau` default **on** | Mixins no-op when `false`. |
| Does **not** | — | No Ars Nouveau build on 26.1.2. EMI/REI still do **not** apply recipe overlay/hide. Crush has **no caster UUID** (world stages apply; player-stage rules fail-closed). JEI scry / summon ritual categories are ritual datapacks, not the Brazier start gate. Dye / book upgrade / potion flask / caster tome are shapeless crafting and inherit the vanilla crafting lock. Budding conversion and Alakarkinos conversion are entity processes, not Apparatus crafts. |

**Astral Sorcery recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare recipe values (Altar, Infuser, Lightwell, Lumen Crystallizer) | AS recovers the datapack `RecipeHolder` from the client / synced / SP `RecipeManager` by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `astralsorcery:altar_crafting`, `astralsorcery:infusion`, `astralsorcery:lightwell`, `astralsorcery:lumen_crystallization` | `recipe_types` matches these **RecipeType** ids, not JEI category UIDs. |
| Recipe ids | e.g. `astralsorcery:altar/infuser`, `astralsorcery:infusion/infused_wood_infused`, `astralsorcery:lightwell/liquid_starlight_aquamarine`, `astralsorcery:lumen_crystallization/evorsio_crystal` | Matcher `recipes` uses that registry id. |
| Attunement | Java ids `astralsorcery:player_attunement` and `astralsorcery:item_attunement` | Attunement start is gated with `AttunementRecipe.getIdentifier()`. Use `recipes: ["astralsorcery:player_attunement"]` and/or `["astralsorcery:item_attunement"]`. `recipe_types` / `outputs` / `inputs` need a datapack holder and do **not** match these Java identifiers. |
| Config | `mixins.astralsorcery` default **on** | Mixins no-op when `false`. JEI id restore still scans Astral recipes whenever they appear in JEI. |
| Does **not** | — | No Astral Sorcery build on 26.1.2. EMI/REI still do **not** apply recipe overlay/hide. Lumen generation, liquid starlight, liquid interaction, and focal combine / transmutation are not process-gated. |

**Cooking for Blockheads recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Cooking Table lists vanilla / datapack `RecipeHolder`s (crafting, cooking, `cookingforblockheads:kitchen` on 26.1.2) | Overlay/hide uses `RecipeHolder.id()`. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). |
| Oven | Vanilla **smelting** / **smoking** ids; **26.1.2 also** campfire cooking and `cookingforblockheads:oven` | Lock the vanilla cooking id / type. A locked oven recipe does **not** start. |
| Toaster | Type `cookingforblockheads:toaster`; ids such as `cookingforblockheads:…` toast recipes | `recipe_types: ["cookingforblockheads:toaster"]` locks every toaster recipe. |
| Config | `mixins.cookingforblockheads` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Cooking Table still **lists** a locked recipe; the craft itself is refused for the interacting player. Fridge / sink / cabinet storage is not a recipe lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Ex Deorum recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object (sieve) | Grouped `XeiSieveRecipe` wrappers (not a `RecipeHolder`, no single datapack id) | Process gating still uses each `exdeorum:sieve/…` / `exdeorum:compressed_sieve/…` id. JEI overlay/hide on the **grouped** sieve row cannot match one datapack id, so prefer process locks and exact hammer / crucible / barrel ids. |
| JEI recipe object (hammer / crucible / barrel) | Bare recipe values | AS recovers the datapack id from the recipe map when the holder can be resolved. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply when the holder is recovered. |
| Recipe type ids | `exdeorum:sieve`, `compressed_sieve`, `hammer`, `compressed_hammer`, `lava_crucible`, `water_crucible`, `barrel_compost`, `barrel_mixing`, `barrel_fluid_mixing`, `barrel_fluid_transformation` | `recipe_types` matches these **RecipeType** ids, not JEI category UIDs. Manual Sieve type does **not** cover Compressed Sieve. |
| Config | `mixins.exdeorum` default **on** | Mixins no-op when `false`. |
| Does **not** | — | **Crook** drops (`exdeorum:crook`) are **not** gated. Crucible heat-source recipes and ore-chunk crafting-table recipes are not process-gated (ore chunks inherit the vanilla crafting lock). EMI/REI still do **not** apply recipe overlay/hide. |

**Immersive Engineering recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for crusher, arc furnace, metal press, squeezer, fermenter, refinery, mixer, sawmill, bottling, coke oven, blast furnace, alloy, cloche, blueprint | Overlay/hide uses `RecipeHolder.id()`. Matchers apply (AND). |
| Recipe type ids | `immersiveengineering:crusher`, `arc_furnace`, `metal_press`, `squeezer`, `fermenter`, `refinery`, `mixer`, `sawmill`, `bottling_machine`, `coke_oven`, `blast_furnace`, `alloy`, `cloche`, `blueprint` | `recipe_types` matches these **RecipeType** ids. Blast furnace **fuel** (`blast_furnace_fuel`) is not a process craft lock. |
| Config | `mixins.immersiveengineering` default **on** | Mixins no-op when `false`. |
| Does **not** | — | No Immersive Engineering build on 26.1.2. Engineer's Workbench / hammer crushing (`immersiveengineering:hammer_crushing`) are **crafting** recipes and inherit the vanilla crafting lock. Mineral mix / thermoelectric / windmill / generator fuel are not machine craft locks. EMI/REI still do **not** apply recipe overlay/hide. |

**Industrial Foregoing recipes in JEI (26.1.2 and 1.21.1):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for dissolution, fluid extractor, laser drill ore/fluid, crusher, stonework generate | Overlay/hide uses `RecipeHolder.id()`. |
| Recipe type ids | `industrialforegoing:dissolution_chamber`, `fluid_extractor`, `laser_drill_ore`, `laser_drill_fluid`, `crusher`, `stonework_generate` | `recipe_types` matches these **RecipeType** ids. |
| Resourceful Furnace / StoneWork smelt | Vanilla **smelting** ids | Same lock as a vanilla furnace. Type `minecraft:smelting`. |
| StoneWork craft / saw | Vanilla **crafting** ids | Same lock as the crafting table, evaluated on the factory (`MachineOwners` / no-owner world stages). |
| Config | `mixins.industrialforegoing` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Machines **without** a datapack process recipe (mob crusher, slaughter factory, plant gatherer, …) are not recipe-gated. EMI/REI still do **not** apply recipe overlay/hide. |

**Create: Central Kitchen recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Converted ids | Cutting-board id `farmersdelight:cutting/…` plus synthetic `…_using_deployer` / `…_using_saw` | Dual-id matching: locking the Farmer's Delight cutting id **or** the converted Create id locks the Deployer / Saw conversion. |
| Cooking Pot | Farmer's Delight cooking ids | Already gated by the Farmer's Delight Cooking Pot mixin (`mixins.farmersdelight`). |
| Config | `mixins.create_central_kitchen` default **on**; Create mixins (`mixins.create`) still gate native Create saw / deployer recipes | CK mixins no-op when `false`. |
| Does **not** | — | No Central Kitchen build on 26.1.2. Extra Delight / Brewin' And Chewin' converters are not gated by this integration. EMI/REI still do **not** apply recipe overlay/hide. |

**Occultism recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for ritual, miner, crushing, crystallize, spirit fire | Overlay/hide uses `RecipeHolder.id()`. Matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND). |
| Recipe type ids | `occultism:ritual`, `occultism:miner`, `occultism:crushing`, `occultism:crystallize`, `occultism:spirit_fire` | `recipe_types` matches these **RecipeType** ids, not serializer ids. `recipe_types: ["occultism:crushing"]` locks every Crusher spirit recipe. It does **not** lock rituals. |
| Recipe ids | Datapack path, e.g. `occultism:ritual/craft_storage_controller_base`, `occultism:crushing/obsidian_dust`, `occultism:spirit_fire/otherworld_ashes` | Matcher `recipes` uses that registry id (exact / `@mod` / `regex:`). |
| Smelter spirit | Vanilla **smelting** / **blasting** / **smoking** / **campfire** ids | Same lock as a vanilla furnace / campfire. Types `minecraft:smelting`, `minecraft:blasting`, `minecraft:smoking`, `minecraft:campfire_cooking`. |
| Config | `mixins.occultism` default **on** | Mixins no-op when `false`. |
| Does **not** | — | EMI/REI still do **not** apply recipe overlay/hide. Spirit Trade (`occultism:spirit_trade`) is not process-gated. Crafting-table Occultism recipes inherit the vanilla crafting lock. |

**Ars Magica: Legacy recipes in JEI (26.1.2 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Spell-part craft ids | Spell-part **registry** id, e.g. `arsmagicalegacy:drought` | Crafting Altar ingredients live in spell-part data, not `RecipeManager`. Lock the part id with `recipes: ["arsmagicalegacy:drought"]`. `recipe_types` / `outputs` / `inputs` need a datapack holder and do **not** match these synthetic ids. |
| JEI skill category | `SkillCategory.Recipe` (skill holder + altar ingredients), **not** a `RecipeHolder` | Overlay / hide uses the skill registry id (`skill().unwrapKey()`). Same id as the spell-part lock when the skill and part share a path (`arsmagicalegacy:dig` is both). Default `recipe_viewer` is overlay. Matchers: `recipes` hits that skill id; `recipe_types` / `outputs` / `inputs` do **not** match this synthetic JEI object. Client JEI only; altar craft gating stays on the server altar mixin. |
| JEI altar materials | `AltarMaterialCategory.Recipe` (block / stair / power display) | Structure-material listing, **not** a craft. Overlay / hide is **not** applied. |
| Ritual ids | Datapack ritual registry id, e.g. `arsmagicalegacy:corruption` | Ritual perform uses that registry id. Files live under `data/arsmagicalegacy/arsmagicalegacy/ritual/`. This is **not** a `RecipeType`. Rituals are not a JEI recipe category. |
| Spell transformation | Type `arsmagicalegacy:spell_transformation`; ids such as `arsmagicalegacy:drought/clay` | Drought lookup uses that datapack holder. A locked transformation does **not** replace the block. Waterlogging still runs. JEI overlay uses the recovered holder when that type is listed. |
| Config | `mixins.arsmagicalegacy` default **on** | Mixins no-op when `false`. JEI skill-id recovery still runs when AML recipes appear in JEI. |
| Does **not** | — | No Ars Magica: Legacy build on 1.21.1. Inscription Table writes already-crafted parts (not the altar craft). Occulus / Obelisk fuels are not datapack craft recipes. Crafting-table AML recipes inherit the vanilla crafting lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Ars Elemental recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Apparatus / Imbuement / Glyph / Crush | Same Ars Nouveau types | Elemental `netherite_upgrade` and Sauce `sauce:armor_upgrade` / charm charging inherit the existing Ars Nouveau mixins (`mixins.ars_nouveau`). |
| Head Cut | Type `ars_elemental:head_cut`; ids such as `ars_elemental:head_cut/behead_creeper` | A locked Head Cut recipe does **not** drop the head. Subject is the caster when the caster is a player; otherwise world stages apply. |
| Rituals | Ars ritual start ids | Elemental rituals inherit Ritual Brazier `startRitual`. |
| Config | `mixins.ars_elemental` default **on**; Ars mixins stay `mixins.ars_nouveau` | Head Cut mixin no-ops when `ars_elemental` is `false`. |
| Does **not** | — | No Ars Elemental build on 26.1.2. Disenchanting Altar and Soul Brazier are hardcoded (no datapack recipe id). `ars_elemental:set_horn` is shapeless crafting and inherits the vanilla crafting lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Let's Do recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Let's Do JEI maps `RecipeHolder` lists through `holder.value()`, so categories show **bare** recipe values (`FermentationBarrelRecipe`, `ApplePressMashingRecipe`, Meadow / Bakery / Brewery / Farm & Charm machine recipes). Categories do **not** implement `getRegistryName`. | AS recovers the datapack `RecipeHolder` from the client / synced / SP `RecipeManager` by identity then `equals`. Lock id is `RecipeHolder.id()`. Overlay / hide and matchers `recipes`, `recipe_types`, `outputs`, `inputs` apply (AND) after recovery. Default `recipe_viewer` is overlay. If recovery fails, `recipes` cannot match that JEI entry. Client JEI only; machine gates already recover the same ids on the server. |
| Recipe type ids | `vinery:wine_fermentation`, `vinery:apple_mashing`, `vinery:apple_fermenting`, `brewery:brewing`, `farm_and_charm:pot_cooking`, `farm_and_charm:stove`, `farm_and_charm:roaster`, `farm_and_charm:mincer`, `farm_and_charm:crafting_bowl`, `farm_and_charm:cutting_board`, `farm_and_charm:cutting_board_assembly`, `farm_and_charm:drying`, `meadow:cooking`, `meadow:cheese`, `meadow:felting`, `meadow:woodcutting`, `bakery:jam_cooking`, `bakery:blank_cake_interaction` | `recipe_types` matches these **RecipeType** ids. Silo JSON files use `"type": "farm_and_charm:drying"`; that **is** the registered RecipeType id (`SILO_RECIPE_TYPE`). |
| Stove grill / Bakery campfire | Vanilla **campfire** ids | Same lock as a vanilla campfire. Grill placement still uses `findGrillRecipe`; cook tick is gated. |
| Meadow stove | Vanilla **smoking** ids | Meadow `StoveBlockEntity` extends `SmokerBlockEntity`, so the vanilla furnace/smoker gate applies. |
| Candlelight pan / pot / stove | Farm & Charm roaster / pot / stove types | Those blocks extend the Farm & Charm machines; parent mixins cover them. |
| Config | `mixins.letsdo` default **on** | Mixins no-op when `false`. |
| Does **not** | — | No Let's Do build on 26.1.2. `bakery:baking_station` recipe JSON is vanilla crafting of the station block. Baker Station only stores tools. EMI/REI still do **not** apply recipe overlay/hide. |

**Draconic Evolution fusion crafting in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | `RecipeHolder` for fusion recipes | Overlay/hide uses `RecipeHolder.id()`. Runtime fusion craft is gated on the core independently of JEI. |
| Recipe type id | `draconicevolution:fusion_crafting` | `recipe_types` matches this **RecipeType** id, not the serializer. Exact `recipes` uses the datapack path. |
| Config | `mixins.draconic_evolution` default **on** | Core mixin no-ops when `false`. JEI still uses the holder id. |
| Does **not** | — | No Draconic Evolution build on 26.1.2. Magnet item locks are Stage-Items / magnet mixins, not this recipe gate. |

**Ad Astra machines in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare recipe values | AS recovers the datapack `RecipeHolder` from the client / synced / SP `RecipeManager` by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `ad_astra:compressing`, `oxygen_loading`, `refining`, `cryo_freezing`, `nasa_workbench`, `alloying` | `recipe_types` matches these **RecipeType** ids. NASA Workbench is gated as a whole craft (`canCraft`), not per slot. Etrionic Blast Furnace blasting uses vanilla **blasting** ids; alloying uses `ad_astra:alloying`. |
| Config | `mixins.ad_astra` default **on** | Mixins no-op when `false`. JEI id restore still scans when Ad Astra recipes appear. |
| Does **not** | — | No Ad Astra NeoForge build on 26.1.2. Space station construction (`ad_astra:space_station_recipe`) is not a machine process gate. EMI/REI still do **not** apply recipe overlay/hide. |

**NauTec / Nautec 2 recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare recipe values (`holder.value()` from the synced recipe map) | AS recovers the datapack holder by identity then `equals`. **1.21.1:** client / synced / SP `RecipeManager`. **26.1.2:** synced client `RecipeMap` from `RecipesReceivedEvent`, then SP integrated server. Lock id is `RecipeHolder.id()`. Matchers apply (AND) after recovery. Original NauTec (`com.portingdeadmods.nautec`, **1.21.1 only**) and Nautec 2 (`com.breakinblocks.nautec`, **26.1.2 and 1.21.1**) share mod id `nautec` and **cannot load together**. |
| Recipe type ids (Nautec 2) | `nautec:mixing`, `pressure_forging`, `bacteria_incubation`, `bacteria_mutation`, `laser_crafting`, `resonance_crafting`, `aquatic_catalyst_channeling`, `laser_enchanting`, `augmentation`, `item_transformation`, `item_etching`, `colony_feeding`, `combustion_additive` | `recipe_types` matches these **RecipeType** ids. Laser Purification uses vanilla **smelting** ids. |
| Recipe type ids (original NauTec) | `nautec:mixing`, `bacteria_incubation`, `bacteria_mutation`, `aquatic_catalyst_channeling`, `augmentation`, `item_transformation`, `item_etching` | Same matcher rules. Original NauTec has no pressure forge / laser matrix / resonance / enchanter / colony feeding / combustion additive types. |
| Config | `mixins.nautec` default **on** | Mixins no-op when `false`. `@Pseudo` mixins apply only to the loaded package. |
| Does **not** | — | Grafting, colony replicator, and bioreactor bacteria production use **data maps**, not datapack recipes, so they cannot be locked by recipe id. EMI/REI still do **not** apply recipe overlay/hide. |

**Stellaris recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | **1.21.1:** bare `RocketStationRecipe` (only rocket station is registered in JEI). Runtime needs Stellaris (`-Pruntime_space_mod=stellaris`). AS recovers the holder from the client / synced / SP `RecipeManager` by identity then `equals`. **26.1.2:** Stellaris rewrite (`org.exodusstudio.stellaris`) lists cache copies from custom sync packets (blender, electrolyzer, fuel refinery, rocket station). AS recovers holders from the synced client `RecipeMap` / SP server by identity then `equals`. `BlendingRecipe` does **not** override `equals`, so blender recovery also matches ingredients / result / energy / duration. | Overlay / hide uses the datapack id when recovered. Matchers apply (AND) after recovery. Machine gates do not depend on JEI. |
| Recipe type ids 1.21.1 | `stellaris:fuel_refinery`, `stellaris:water_seperator` (mod spelling), `stellaris:rocket_station` | `recipe_types` matches these **RecipeType** ids. Fuel refinery and water separator are gated even when JEI does not list them. |
| Recipe type ids 26.1.2 | `stellaris:blending`, `electrolyze`, `fuel_refinery`, `rocket_station`, `vaccine` | Blender also falls back to vanilla **crafting** ids; those inherit the vanilla crafting lock. Vaccine is player-interactive. |
| Config | `mixins.stellaris` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Vacuumator (1.21.1) is hardcoded food packing, not a datapack recipe. Pumpjack is oil extraction, not a craft. EMI/REI still do **not** apply recipe overlay/hide. |

**PneumaticCraft: Repressurized recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare PNC recipe values (`PneumaticCraftRecipeType.allRecipes` unwraps holders) | AS recovers the datapack holder by identity then `equals`. **1.21.1:** client / synced / SP `RecipeManager`. **26.1.2:** synced client `RecipeMap`, then SP integrated server. Lock id is `RecipeHolder.id()`. Matchers apply (AND) after recovery. Default `recipe_viewer` is overlay. |
| Recipe type ids | `pneumaticcraft:pressure_chamber`, `thermo_plant`, `refinery`, `fluid_mixer`, `assembly_drill`, `assembly_laser`, `assembly_drill_laser`, `heat_frame_cooling`, `explosion_crafting` | `recipe_types` matches these **RecipeType** ids. Pressure-chamber disenchanting / enchanting variants use the pressure chamber type. Heat Frame cooking uses vanilla **smelting** ids. |
| Config | `mixins.pneumaticcraft` default **on** | Mixins no-op when `false`. |
| Does **not** | — | UV Light Box and Etching Tank progress is hardcoded (JEI categories are display records, not datapack crafts). Amadron trades, fuel quality, and block heat properties are not process-machine crafts. EMI/REI still do **not** apply recipe overlay/hide. |

**Apotheosis / Apothic Enchanting recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Salvaging / gem cutting often list `RecipeHolder`. Reforging and infusion JEI list **bare** recipe values. | AS recovers the datapack holder by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `apotheosis:salvaging`, `reforging`, `purity_upgrade`; smithing types `socketing`, `add_sockets`, `withdrawal`, `malice`, `supremacy`, `unnaming`, `sized_upgrade_recipe`, `potion_charm_infusion`; `apothic_enchanting:infusion`, `keep_nbt_infusion` | `recipe_types` matches these **RecipeType** ids, not serializer ids. Smithing-table Apotheosis recipes inherit the vanilla **smithing** gate (`SmithingMenu`): locking the holder id is enough. Potion charm **crafting** is vanilla crafting. |
| Stations | Salvaging Table, Reforging Table, Gem Cutting Table, Enchanting Table infusion | **Player-interactive.** Subject is the **interacting player**. A locked salvage match is stripped from `findMatch`, so that item is not salvaged. A locked reforging recipe makes `getRecipeFor` return null and the result slot cannot be taken. A locked gem cut cancels `clickMenuButton` for the **first** matching cut recipe (the one the table would run). A locked infusion click is cancelled before XP / lapis are spent; `findMatch` also returns null while locked. Insert into the station stays allowed. |
| Config | `mixins.apotheosis` default **on** | Mixins no-op when `false`. Infusion mixins apply only when `apothic_enchanting` is loaded. |
| Does **not** | — | Vanilla enchanting (non-infusion) is not a datapack craft. Apothic Spawners modifier recipes are not gated here. EMI/REI still do **not** apply recipe overlay/hide. |

**Forbidden & Arcanus recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | **26.1.2:** Clibano melting / alloying JEI lists **bare** recipe values. **1.21.1:** Clibano combustion. Hephaestus JEI lists **`Ritual`**, not `RecipeHolder`. | Clibano ids are recovered by identity then `equals`. Ritual lock id is the Hephaestus **registry** id (e.g. `forbidden_arcanus:draco_arcanus_boots`), not a datapack recipe path. |
| Recipe type ids | **26.1.2:** `forbidden_arcanus:clibano_melting`, `clibano_alloying`, `essence_transform`. **1.21.1:** `forbidden_arcanus:clibano_combustion`. | `recipe_types` matches these **RecipeType** ids. Rituals are **not** `RecipeType`s — lock them with `recipes: ["forbidden_arcanus:…"]`. |
| Process machines | Clibano (and 26 Essence Cauldron) | **Process:** a locked lookup resolves as unmatched, so melting / alloying / combustion / essence transform does **not** start. Insert stays allowed. After unlock the next tick rematches without moving items. **No owner still applies** world-stage locks. |
| Rituals | Hephaestus Forge `startRitual` | **Player-interactive.** Subject is the starting player. A locked ritual returns `false` and does not start. Pedestal insert stays allowed. |
| Config | `mixins.forbidden_arcanus` default **on** | Mixins no-op when `false`. |
| Does **not** | — | `apply_modifier` is smithing and inherits the vanilla smithing lock. `combine_aureal_tank` is a crafting special and inherits the vanilla crafting lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Botania Revived recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare Botania recipe values | AS recovers the datapack holder by identity then `equals`. Lock id is `RecipeHolder.id()`. Category `getIdentifier` / `getRegistryName` is used when present. |
| Recipe type ids | `botania:petal_apothecary`, `runic_altar`, `brew`, `mana_infusion`, `terra_plate`, `pure_daisy`, `state_copying_pure_daisy`, `orechid`, `orechid_ignem`, `marimorphosis`, `elven_trade`, `tree_suffusion` | `recipe_types` matches these **RecipeType** ids. Crafty Crate uses vanilla **crafting** ids. |
| Process machines | Petal Apothecary, Runic Altar, Botanical Brewery, Mana Pool, Terra Plate, Pure Daisy, Orechid / Orechid Ignem / Marimorphosis, Alfheim portal, Dendric Suffuser, Crafty Crate | **Process (recipe must not start):** a locked lookup resolves as unmatched (or is stripped from the candidate list). Throw / insert stays allowed. After unlock the next tick rematches. Petal / Mana Pool use the item **thrower UUID** when the owner is a player; otherwise `MachineOwners`. **No owner still applies**. |
| Config | `mixins.botania` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Lens / cosmetic / mana-upgrade specials that run on the crafting table inherit the vanilla crafting lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Actually Additions recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare AA recipe values (crusher, empowerer, fermenting, press, laser, coffee, color) | AS recovers the datapack holder by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `actuallyadditions:crushing`, `empowering`, `fermenting`, `pressing`, `laser`, `coffee_ingredient`, `color_change` | `recipe_types` matches these **RecipeType** ids. |
| Process machines | Crusher, Empowerer, Fermenting Barrel, Canola Press, Coffee Machine, Atomic Reconstructor conversion / color lenses | **Process (recipe must not start):** a locked lookup resolves as unmatched while the machine ticks **or** a redstone pulse fires the reconstructor, so crush / empower / ferment / press / brew-effect / laser convert does **not** start. Insert stays allowed. Coffee **bean storage** is tag-based and stays allowed; only `coffee_ingredient` effect recipes are gated. **No owner still applies**. |
| Config | `mixins.actuallyadditions` default **on** | Mixins no-op when `false`. No Actually Additions NeoForge build is gated on 26.1.2. |
| Does **not** | — | `liquid_fuel` and `mining_lens` are not craft conversions. `copy_nbt` recipes inherit the vanilla crafting lock. EMI/REI still do **not** apply recipe overlay/hide. |

**Mystical Agradditions (26.1.2 and 1.21.1):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Coverage | Addon of Mystical Agriculture. No Agradditions machine BE. | Infusion / awakening / reprocessor recipes shipped by Agradditions run on the Mystical Agriculture altars and inherit `mixins.mysticalagriculture`. |
| Recipe ids | e.g. `mysticalagriculture:seed/infusion/nitro_crystal`, `mysticalagriculture:seed/reprocessor/nitro_crystal`, `mysticalagradditions:awakened_supremium_paxel` | Lock the datapack holder id, same as Mystical Agriculture. `recipe_types` uses the **MA RecipeType** (`mysticalagriculture:infusion`, `awakening`, `reprocessor`, …), not the addon mod id. |
| Crafting | Vanilla crafting / smithing ids | Inherit the vanilla crafting / smithing lock. |
| Config | `mixins.mysticalagriculture` default **on** | No separate Agradditions mixin toggle. |
| Does **not** | — | Tinkers Construct casting / melting JSON in the Agradditions jar is **not** a gated path (TConstruct is not recipe-locked). `insanium_farmland_till` is hoe till, same as MA farmland till. |

**Just Dire Things recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare `GooSpreadRecipe` / `GooSpreadRecipeTag` / `FluidDropRecipe` / smithing values | AS recovers the datapack holder by identity then `equals`. Lock id is `RecipeHolder.id()`. |
| Recipe type ids | `justdirethings:goospread`, `justdirethings:fluiddrop`; **1.21.1 also** `justdirethings:goospread_tag` | `recipe_types` matches these **RecipeType** ids. 26.1.2 merged tag goo recipes into `goospread`. |
| Goo spread | Process conversion on the goo block | **Process (recipe must not start):** a locked goo recipe does **not** match, so the adjacent block is not converted. The goo cache is cleared every server tick, so unlock rematches without replacing the goo. **No owner still applies** world-stage locks. `MachineOwners` is used when the goo was claimed. |
| Fluid drop | Item entity inside the fluid block | **Process:** a locked `fluiddrop` recipe does **not** convert the fluid. The static craft cache is cleared on each lookup so unlock rematches. Subject is the item **thrower UUID** when the owner is a player; otherwise world stages. |
| Smithing | `justdirethings:paxel`, `justdirethings:ability` | Inherit the vanilla **smithing** lock (`SmithingMenu`). The interacting player is the subject. |
| Config | `mixins.justdirethings` default **on** | Mixins no-op when `false`. |
| Does **not** | — | Paradox Machine snapshot / restore is **not** a datapack recipe. Block breakers, placers, clickers, droppers, and item collectors are automation, not recipe crafts. Ore→resource JEI entries are not goo/fluid recipe holders. EMI/REI still do **not** apply recipe overlay/hide. |

**Just Dyna Things recipes in JEI:**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| JEI recipe object | Bare Dyna recipe values, or holders | AS recovers the datapack holder by identity then `equals` when JEI registers a bare value. Lock id is `RecipeHolder.id()`. |
| Recipe type ids (1.21.1) | `justdynathings:paradox_mixer`, `justdynathings:reforger` | `recipe_types` matches these **RecipeType** ids. |
| Recipe type ids (26.1.2) | `justdynathings:paradox_infusion`, `ferricore_anvil_fuels`, `blazegold_anvil_fuels`, `eclipsealloy_anvil_fuels` | Same matcher. 26 fluid mixer runs **Just Dire Things** `justdirethings:fluiddrop` ids, not a Dyna mixer type. |
| 1.21.1 machines | Paradox Mixer, Reforger | **Process (recipe must not start):** locked lookups resolve as unmatched while the machine ticks, so mix / reforge does **not** start. Insert stays allowed. After unlock the next tick rematches. **No owner still applies**. |
| 26.1.2 machines | Simple Fluid Mixer, Ferricore / Blaze Gold / Eclipse Alloy anvils, Paradox infusion | **Process:** a locked fluid-drop / anvil-fuel / paradox-infusion holder does **not** convert. Mixer insert stays allowed. Paradox infusion subject is the item thrower UUID when present. Anvil repair does not start while the matched fuel recipe is locked. |
| Config | `mixins.justdynathings` default **on** | Mixins no-op when `false`. Fluid mixer on 26 also needs `mixins.justdirethings` **on**, because the conversion is a JDT fluid-drop recipe. |
| Does **not** | — | **1.21.1** Ferricore / Blaze Gold / Eclipse Alloy / Celestigem anvils and Thermo generator use **data maps**, not datapack recipe ids, so they cannot be locked by recipe id. **26.1.2** Celestigem anvil is hardcoded FE repair, not a recipe holder. Solar panels, tickers, stabilizers, and goo variants are not recipe crafts. EMI/REI still do **not** apply recipe overlay/hide. |

**Ars Technica recipes in JEI (1.21.1 only):**

| Topic | Default / values | What it does |
|-------|------------------|--------------|
| Coverage | Addon of Ars Nouveau + Create | Apparatus / Imbuement / Glyph recipes inherit Ars Nouveau mixins. Spell glyphs that execute Create processing look up Create recipes **outside** Create machines. |
| Lock ids | The **Create** or **vanilla** datapack recipe id that the glyph actually executes | A stage rule on that holder id also blocks the Ars Technica glyph. Press = Create pressing; Pack = Create compacting **and** vanilla crafting packing; Carve = vanilla stonecutting **and** Create cutting; Polish = `create:sandpaper_polishing`; Obliterate = Create crushing; Whirl = Create splashing / haunting; Apply = Create item application / deploying; Fuse = Create mixing; Telefeast = Create filling. `recipe_types` uses that **RecipeType** (`create:pressing`, `minecraft:crafting`, `minecraft:stonecutting`, …), not `ars_technica`. |
| Subject | Casting player when the caster is a player | Immediate glyph lookups use the caster UUID. Spell entities (Press / Pack / Compact / Polish / Hammer / Whirl / Fuse) store that UUID when they spawn and reuse it on later ticks. If the caster is not a player, or the entity was reloaded without that stored UUID, world stages apply; player-stage rules stay fail-closed. |
| Process | Glyph conversion must not start | A locked lookup resolves as unmatched, so Press / Pack / Carve / Polish / Whirl / Apply / Obliterate / Fuse / Telefeast do **not** convert the item. The item entity stays. |
| Config | `mixins.ars_technica` default **on** | Needs Create recipe ids; Create machine mixins stay under `mixins.create`. |
| Does **not** | — | Source Motor is SU generation, not a craft. No Ars Technica build is gated on 26.1.2. EMI/REI still do **not** apply recipe overlay/hide. |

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

Shop / Suspicious Delivery / Arcane are **not** recipe-lock targets for AS; keep their JSON stages. Vanilla Utils recipes under `data/**/recipe/**` use normal AS matchers.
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

**Not** how you lock recipes. Use §1 managers (or datapack) for craft/JEI gates.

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
| `mekanism` | Mekanism | Mixins (Formulaic Assemblicator; electric Item→Item + smelting synthetic dual-id; QIO; Thermal Evaporation `evaporating/*` + `canHolder` AND; live-cache drop on re-lock). **Owner:** TE with Mek security → native `getOwnerUUID()` only; AS `MachineOwners` claim is **skipped** on those tiles (no duplicate attachment). Evaporation/`MultiblockData` (no `AttributeSecurity` → Mek owner null): Mek first, else AS `MachineOwners` fallback (claim place/open); scan structure locations; **never** `inventoryID`. **Not** stage-recipe: **SPS / Boiler / Fission** (and Matrix/Tank) — hardcoded process, no datapack recipe id. | 1.0.0.0.0 |
| `ftbic` | FTB Industrial Contraptions | Mixins (**26.1.2 only**; all machine recipes: powered furnaces, macerating, extruding, refining/centrifuging, …). On block: clears `cachedRecipe` / `runningRecipeId` / `recipeDirty` so unlock re-finds. JEI adapted cooking keeps **vanilla smelting ids/outputs** (`minecraft:glass` etc.) for RV locks. `MachineOwners` / no-owner OK | 1.0.0.0.0 |
| `create` | Create | Mixins (**1.21.1 NeoForge only** (no Create on AS 26). Gated: Mechanical Crafter; fan **BLASTING / SMOKING / HAUNTING / SPLASHING**; **BasinOperating** (Mixer + Press-in-basin); Press belt/world **PRESSING**; Millstone; Saw (`getRecipes` filter + `applyRecipe`; belt cutting); Crushing Wheels (`applyRecipe` no-op while locked — must **not** clear inventory / destroy the stack; Create then ejects the **unchanged** input = pass-through, no jam; next insert after stage grant crushes; controller auto-placed → owner from ItemEntity thrower or nearest player); Deployer; **manual item application**; Spout **filling** (`whenItemHeld` / `onItemReceived`); Item Drain **emptying** (`continueProcessing`); sandpaper **hand** (`SandPaperItem.finishUsingItem`) + deployer sandpaper via Deployer gate. **JEI dual-id:** `…_using_deployer` ↔ base for item_application / sandpaper. **Shared ids:** e.g. `create:honey_bottle` is both filling and emptying — distinguish with `recipe_types: create:filling` / `create:emptying`. Fan thrower via `CreateFanSubject`. Claim owner (place/open) for player-stage unlocks. **Owner:** `MachineOwners` / player (manual / sandpaper) / thrower UUID / null OK) | 1.0.0.0.0 |
| `createaddition` | Create Crafts & Additions | Mixins (**1.21.1 only:** Rolling Mill (`find` rolling); Tesla Coil charging (`find`). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `create_enchantment_industry` | Create Enchantment Industry | Mixins (**1.21.1 NeoForge:** Printer (`PrintingRecipe` + `MachineOwners` via belt bind); Grindstone Drain (`GrindingRecipe` / disenchant fluid path). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `create_dragons_plus` | Create Dragons Plus | Mixins (**1.21.1 only:** fan **ending** / **freezing** datapack recipes (`EndingFanProcessingType` / `FreezingFanProcessingType`, same subject as Create fans). **Owner:** thrower UUID / null OK). Ending / freezing are also covered by the addon fan-type catch-all (`mixins.create_fan_types`); the dedicated mixins stay for the per-type ids. | 1.0.0.0.0 |
| `create_new_age` | Create New Age | Mixins (**1.21.1 only:** Energiser (`EnergisingRecipe` via `EnergiserBehaviour.getRecipe`). **Owner:** `MachineOwners`) | 1.0.0.0.0 |
| `forestry` | Forestry CE | Mixins (**1.21.1 only**; no Forestry CE build on 26.1.2). **Worktable:** player-interactive crafter — gates `WorktableSlot` preview / pickup / take and `WorktableBlockEntity` result / craft start with the selected **vanilla crafting `RecipeHolder`** (`MemorizedRecipe.getSelectedRecipe()`). Matchers are the same as the crafting table: `recipes`, `recipe_types`, `outputs`, `inputs` (AND). An `outputs: ["minecraft:torch"]` rule locks torch crafts on the Worktable; you do **not** need a Worktable-specific recipe id. The Worktable is **not** a `CraftingMenu`. Client preview uses the selected holder plus client stages, so I/O matchers hide the result the same way the server refuses pickup. Worktable JEI already lists vanilla crafting holders. **Machines (process, recipe must not start):** Carpenter, Centrifuge (pending outputs already produced may still drain), Squeezer including container recipes, Still, Fermenter, Smelter, Thermionic Fabricator **craft** (e.g. `forestry:fabricator/solar_cell`), Moistener, Alveary Hygroregulator. Insert into slots/tanks stays allowed; locked machines do not consume, craft, or advance. After a stage grant they re-check on the next tick without moving items. Config `mixins.forestry` default **on** (mixin classes still load; gate no-ops if `false`). **Owner:** `MachineOwners` claim on place / right-click / menu open; **no owner still applies** world-stage locks. **JEI:** Forestry machine categories list bare `IForestryRecipe` values (no `RecipeHolder`, no `getRegistryName`, no recipe `getId()` on CE alpha10). AS recovers the holder from the client/synced/SP `RecipeManager` by identity then `equals`, uses `RecipeHolder.id()` as the lock id, and falls back to the bare recipe's `getType()` / I/O so overlay/hide and `recipe_types` / `outputs` / `inputs` match. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). **Cannot be locked:** **Thermionic Fabricator smelting** (e.g. melting glass/sand/wax into liquid glass), **Bottler** (hardcoded fill/empty, no datapack recipe id), **Rainmaker** (datamap fuels), bee/tree **mutations**. | 1.1.0.0.0 |
| `integrateddynamics` | Integrated Dynamics | Mixins (**26.1.2 and 1.21.1**). **Machines (process, recipe must not start):** manual **Squeezer**, **Drying Basin**, **Mechanical Squeezer**, **Mechanical Drying Basin** (including facade recipes). Gate wraps `getCurrentRecipe()` and returns empty while locked, so squeeze / dry / mechanical progress does **not** start. Insert into the slot or tank stays allowed; locked machines do not consume or craft. After a stage grant they re-find the recipe on the next tick without moving items. Worker helpers that ask `getCurrentRecipe` / `hasWork` see the same empty result. Config `mixins.integrateddynamics` default **on** (mixin classes still load; gate no-ops if `false`). **Owner:** `MachineOwners` claim on place / right-click / menu open (Mechanical machines have a menu; manual Squeezer jump often has **no owner**); **no owner still applies** world-stage locks. Player-stage rules stay fail-closed without an online owner. **Matchers:** datapack ids such as `integrateddynamics:squeezer/base/liquid_chorus`; types `integrateddynamics:squeezer`, `squeezer_facade`, `drying_basin`, `mechanical_squeezer`, `mechanical_squeezer_facade`, `mechanical_drying_basin`. Manual Squeezer type does **not** cover Mechanical Squeezer. **JEI:** see [Integrated Dynamics machine recipes in JEI](#recipe-viewer-jei-detail). **Does not** lock Integrated Dynamics **crafting-table** recipes (`integrateddynamics:crafting/…`) beyond the vanilla crafting-table / inventory gate. The Integrated Terminals 3×3 grid is gated separately (`integratedterminals`). | 1.1.0.0.0 |
| `integratedcrafting` | Integrated Crafting | Mixins (**26.1.2 and 1.21.1**; requires Integrated Dynamics). Gate is `CraftingJobHandler.insertCrafting` (simulate and real insert). Locked jobs do **not** run Crafting Table / Stonecutter / Smithing Table process overrides and do **not** insert ingredients into the adjacent machine. Returning `false` leaves the job pending; the interface retries on later ticks, so unlock resumes without resubmitting. Status UI may show invalid inputs while the lock applies. **Subject:** crafting-job **initiator UUID**; else `MachineOwners` on the crafting-interface cable; else `null` (world stages still apply). Config `mixins.integrateddynamics` default **on** (shared toggle). **Vanilla crafting / stonecutter / smithing ids** used by IC overrides inherit those recipe locks — you do **not** need an Integrated Crafting-specific id. **Does not** filter `getRecipes()` on the interface (that would hide recipes without a player subject). **Cannot be locked by recipe id:** vanilla **Brewing Stand** jobs — Common Capabilities builds those `IRecipeDefinition`s **without** a recipe id (`getRecipeId()` is null), so the IC gate skips them. Player brewing in the stand menu is also not a datapack recipe. | 1.1.0.0.0 |
| `integratedterminals` | Integrated Terminals | Mixins (**26.1.2 and 1.21.1**; requires Integrated Dynamics). **Player-interactive crafting grid** in the storage terminal: wraps recipe lookup in `TerminalStorageTabIngredientComponentItemStackCraftingCommon.updateCraftingResult` and returns empty while the matched holder is locked for the **interacting player**. The terminal then writes an empty result, so **preview**, **normal click**, and **shift-click** (same result slot) cannot take the craft. Ingredients stay in the 3×3 grid; the craft does **not** consume them. This menu is **not** a `CraftingMenu`. Config `mixins.integrateddynamics` default **on** (shared toggle; mixin classes still load; gate no-ops if `false`). **Matchers:** vanilla crafting ids / type `minecraft:crafting` / `outputs` / `inputs` (AND), same as the crafting table. An `outputs: ["minecraft:torch"]` rule locks torch crafts on the terminal; you do **not** need a Terminals-specific recipe id. **JEI:** vanilla crafting listing (no Terminals wrapper). **Does not** lock Integrated Crafting jobs (those stay on `integratedcrafting`) or Integrated Dynamics machine recipes. If the terminal stays open across a stage change, change a crafting slot or reopen so `updateCraftingResult` runs again. | 1.1.0.0.0 |
| `farmersdelight` | Farmer's Delight | Mixins (**26.1.2** unofficial Farmer's Delight Neoforged, same mod id `farmersdelight`; **1.21.1** official). **Cooking Pot (process):** wraps `getMatchingRecipe` and returns empty while locked, so cook progress does **not** start. Insert into the pot stays allowed. **Stove (process, 26.1.2 and 1.21.1):** wraps `AbstractStoveBlockEntity.getCookingRecipe` and returns empty while locked, so the stove does not cook or output; the item stays on the stove. On 1.21.1 the same wrap covers the **End's Delight** and **My Nether's Delight** stoves (they extend this class). **Skillet (process):** cooking uses vanilla **campfire** recipe ids. `addItemToCook` still matches so insert stays allowed; `cookingTick` is skipped while locked, so the stored item does not cook. **Cutting Board (player-interactive):** wraps `getMatchingRecipe`; subject is the **interacting player**. A locked cut does not process. Dispenser cuts pass a **null** player and use `MachineOwners` / world stages; **no owner still applies**. Config `mixins.farmersdelight` default **on**. **Matchers:** cooking ids `farmersdelight:cooking/…` type `farmersdelight:cooking`; cutting ids `farmersdelight:cutting/…` type `farmersdelight:cutting`; stove and skillet use `minecraft:campfire_cooking`. **Does not** specially gate FD crafting-table / vanilla cooking recipes beyond the vanilla crafting / furnace / campfire locks. See [Farmer's Delight JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `sliceanddice` | Create Slice & Dice | Mixins (**1.21.1 only**; Create-like Farmer's Delight addon). Slicer belt/world cutting wraps `recipeFor` and returns null while locked, so the cut does **not** start. Basin / Slicer `applyBasinRecipe` path is already gated by Create `BasinOperatingBlockEntityMixin` because the Slicer calls `super`. Insert / belt feed stays allowed. Config `mixins.sliceanddice` default **on**. Requires Create mixins for the basin path (`mixins.create`). **Owner:** `MachineOwners`; **no owner still applies**. **Does not** exist on AS 26.1.2 (no Create / Slice & Dice on that tree). | 1.1.0.0.0 |
| `powah` | Powah! Rearchitected | Mixins (**26.1.2 and 1.21.1**). **Energizing Orb (process):** after `checkRecipe`, a locked energizing recipe is cleared, `containRecipe` is set false, and the orb buffer is reset, so rods cannot charge a craft that must not start. Insert into the orb stays allowed. After unlock, the next slot/tick `checkRecipe` rematches without moving items. Config `mixins.powah` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** datapack ids such as `powah:energizing/niotic_crystal`, type `powah:energizing`. **Cannot be locked by recipe id:** Magmator / Reactor / Furnator fuels (data maps, not datapack craft recipes). See [Powah JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `mysticalagriculture` | Mystical Agriculture | Mixins (**26.1.2 and 1.21.1**; Cucumber runtime). **Machines (process, recipe must not start):** Infusion Altar, Awakening Altar, Reprocessor, Soul Extractor, Soulium Spawner, Essence Furnace; **26.1.2 also Ore Infuser**. Gate wraps `getActiveRecipe()` and returns null while locked, so progress does **not** start. Insert stays allowed. Essence Furnace uses **vanilla smelting ids**. **Enchanter (player GUI):** `slotsChanged` clears a locked result so it cannot be taken. If the GUI stays open across a stage change, change a slot or reopen so the result is recomputed. Config `mixins.mysticalagriculture` default **on**. **Owner:** `MachineOwners` claim on place / right-click / menu open (`getBlockPos`); **no owner still applies** world-stage locks. **Matchers:** types listed in the JEI section. **Does not** gate hoe `farmland_till` or crafting-table seed recipes beyond vanilla crafting. 1.21.1 has **no** Ore Infuser. See [Mystical Agriculture JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `oritech` | Oritech | Mixins (**26.1.2 and 1.21.1**). **Process machines / generators:** 26 wraps `MachineBlockEntity.findActiveRecipe` and returns `OritechRecipe.EMPTY` while locked; 1.21.1 wraps `getRecipe()` on the parent and on overrides (Centrifuge, Cooler, Refinery, Tainted Refinery, Fluid Multiblock Generator). Locked recipes do **not** start; insert stays allowed. **Also gated:** Laser block break (`finishBlockBreaking`), 26 Bedrock Extractor / 1.21.1 Deep Drill `craftResult`, Powered Furnace (26 adapter via `findActiveRecipe`; 1.21.1 vanilla smelting lookup in `serverTick`), particle collision craft, reactor fuel port `tryConsumeFuel`. Config `mixins.oritech` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** datapack ids, not the fake type-id holder that 1.21.1 `getRecipe()` may rebuild. See [Oritech JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `thaumaturge` | Thaumaturge | Mixins (**26.1.2 and 1.21.1**). **Player-interactive:** Arcane Workbench server match (`ArcaneCraftingTransactions.match`) returns research-locked so preview / craft fail without consuming ingredients; vanilla crafting on the same menu is also gated; Infusion Matrix start reuses `Match.locked()`; Salis Mundus dust lookup returns empty so Salis is **not** consumed. Subject is the interacting player. **Process (recipe must not start):** Crucible (`findMatchingCrucibleRecipe`; throwing player when present), Thaumatorium (26 `findRecipe` / 1.21.1 `recipe` returns null), Infernal Furnace (vanilla smelting ids), Pattern Crafter (vanilla crafting ids). Insert stays allowed. Config `mixins.thaumaturge` default **on**. **Owner:** player for workbench / infusion / dust / crucible thrower; `MachineOwners` on Thaumatorium / Infernal / Pattern Crafter; **no owner still applies**. **Matchers:** types `thaumaturge:arcane_workbench`, `crucible`, `infusion`, `infusion_enchantment`, `runic_augment`, `dust_trigger` — **not** serializer ids. **Cannot be locked by recipe id:** Advanced Alchemical Furnace essentia smelting; JEI aspect tabs. See [Thaumaturge JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `neovitae` | Neo Vitae | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Ara Vitae (`getCurrentRecipe` → null), Vitae Link (`getRecipe` → null; same Ara Vitae ids), Tabula Vitae (`getRecipe` / `getFlaskRecipe` empty), Hellfire Forge (`findRecipe` empty), Athanor (`canCraft` / `canCraftFurnace` false; athanor type **or** vanilla cooking ids), Alchemy Array (`getRecipeFor` empty), Sanguine Crafter (crafting / packing / tabula / forge plans), meteor catalyst lookup (`MeteorRecipeHelper.findRecipe` → null). Insert stays allowed. Config `mixins.neovitae` default **on**. **Owner:** Sanguine native `getOwner()`; else `MachineOwners`; meteor lookup has **no owner** (world stages; player-stage rules fail-closed); **no owner still applies**. **Matchers:** types `neovitae:ara_vitae_recipe`, `alchemytable`, `flask`, `hellfire_forge`, `athanor`, `array`, `meteor`. **Cannot be locked by recipe id:** rituals / imperfect rituals (Java registry / datamaps, not datapack craft recipes); `sentient_downgrade` (ritual); dungeon / crystal growth. See [Neo Vitae JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `ars_nouveau` | Ars Nouveau | Mixins (**1.21.1 only**; no Ars build on 26.1.2). **Player-interactive:** Enchanting Apparatus (`getRecipe` → null; interacting player), Scribes Table (`setRecipe` cancelled; tick aborted if a craft is already running), Ritual Brazier `startRitual` cancelled, Crafting Lectern (vanilla crafting ids; result stays empty and `craft` does not run). **Process:** Imbuement Chamber (`getRecipeNow` → null), Wixie Cauldron (locked vanilla crafting ids removed from the wrapper), Crush spell (`getAllRecipesFor` filtered). Pedestal / chamber insert stays allowed. Config `mixins.ars_nouveau` default **on**. **Owner:** player on Apparatus / Scribes / ritual start / Lectern; `MachineOwners` on Imbuement / Wixie; Crush has **no caster UUID** (world stages; player-stage rules fail-closed); **no owner still applies**. Ritual start uses `AbstractRitual.getRegistryName()` (`ars_nouveau:sunrise`, not the tablet id `ars_nouveau:ritual_sunrise`). **Matchers:** types listed in the JEI section. See [Ars Nouveau JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `astralsorcery` | Astral Sorcery | Mixins (**1.21.1 only**; no Astral build on 26.1.2). **Process (recipe must not start):** Starlight Crafting Altar (`findMatchingRecipe` empty; crafter UUID when present), Starlight Infuser, Lightwell (`Data.findMatchingRecipe` in `doCraftingCycle`), Lumen Crystallizer (item and lumen overloads), Attunement Altar (`canStartCrafting` false when `getIdentifier()` is locked: `astralsorcery:player_attunement` / `astralsorcery:item_attunement`). Insert stays allowed. Config `mixins.astralsorcery` default **on**. **Owner:** Altar crafter UUID; else `MachineOwners`; **no owner still applies**. **Matchers:** types `astralsorcery:altar_crafting`, `infusion`, `lightwell`, `lumen_crystallization`. Attunement uses Java identifiers. **Cannot be locked:** lumen generation, liquid starlight / interaction, focal combine / transmutation. See [Astral Sorcery JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `cookingforblockheads` | Cooking for Blockheads | Mixins (**26.1.2 and 1.21.1**; Balm runtime). **Cooking Table (player-interactive):** wraps `KitchenMenu.craft` and returns without crafting when the recipe is locked for the **interacting player**. **Oven (process):** `getSmeltingResult` returns empty while the matched cooking recipe is locked, so cook progress does **not** start. Oven looks up vanilla **smelting** / **smoking**; **26.1.2 also** campfire cooking and `cookingforblockheads:oven`. **Toaster (process):** `toastItem` leaves the input unchanged while the `cookingforblockheads:toaster` recipe is locked. Insert stays allowed. Config `mixins.cookingforblockheads` default **on**. **Owner:** Cooking Table = player; Oven / Toaster = `MachineOwners`; **no owner still applies**. See [Cooking for Blockheads JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `exdeorum` | Ex Deorum | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Sieve / Mechanical Sieve / Compressed Sieve (locked sieve recipes stripped from the drop list), Hammer / Compressed Hammer (locked hammer recipe does **not** replace drops), Mechanical Hammer (locked recipe refused), Lava / Water Crucible (locked melt hidden), Barrel compost / mixing / fluid mixing / fluid transformation (locked lookup returns empty). Hopper / capability {@code insertItem} and fluid fill bind the barrel the same way as the ticker, so a locked compost or mix does **not** start and does **not** consume the item even when the lookup runs outside the tick. Fluid fill itself stays allowed; a locked fluid mix or transformation does not start. Item insert stays allowed when the recipe is not a compost / mix start. Config `mixins.exdeorum` default **on**. **Owner:** manual sieve / hammer = interacting player when present; mechanical machines / barrel / crucible = `MachineOwners`; **no owner still applies**. **Matchers:** types listed in the JEI section. **Does not** gate Crook. See [Ex Deorum JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `immersiveengineering` | Immersive Engineering | Mixins (**1.21.1 only**; no IE build on 26.1.2). **Process (recipe must not start):** Crusher, Arc Furnace, Metal Press, Squeezer, Fermenter, Refinery, Mixer, Sawmill, Bottling Machine, Coke Oven, Blast Furnace, Advanced Blast Furnace, Alloy Smelter (`findRecipe` returns null while locked), Garden Cloche (tick skipped while the cached recipe is locked), Auto Workbench (locked blueprint holders stripped), Assembler (locked vanilla crafting recipe cleared). Insert stays allowed. Config `mixins.immersiveengineering` default **on**. **Owner:** multiblock master / cloche `MachineOwners`; **no owner still applies**. **Matchers:** types listed in the JEI section. Engineer's Workbench and hammer crushing inherit the vanilla crafting lock. See [Immersive Engineering JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `industrialforegoing` | Industrial Foregoing | Mixins (**26.1.2 and 1.21.1**; Titanium runtime). **Process (recipe must not start):** Dissolution Chamber (`currentRecipe` cleared while locked), Fluid Extractor (`findRecipe` → null), Ore / Fluid Laser Base (locked drill recipe skipped), Material StoneWork Factory (locked generate recipe empty; crusher / smelt / craft / saw lookups filtered while the factory processes), Resourceful Furnace (locked vanilla smelting slot cleared). Insert stays allowed. Config `mixins.industrialforegoing` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** types listed in the JEI section. Resourceful Furnace and StoneWork smelt use vanilla smelting ids; StoneWork craft / saw use vanilla crafting ids. See [Industrial Foregoing JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `create_central_kitchen` | Create: Central Kitchen | Mixins (**1.21.1 only**; requires Create + Farmer's Delight). **Deployer:** after CK adds a converted cutting-board recipe (`…_using_deployer`), a locked converted **or** parent cutting id cancels that search result so the deploy does **not** start. **Saw:** converted `…_using_saw` holders are stripped from `getRecipes` while locked. Dual-id matching applies both ways. Cooking Pot automation reuses Farmer's Delight cooking ids. Config `mixins.create_central_kitchen` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Does not** gate Extra Delight / Brewin' And Chewin' converters. See [Create: Central Kitchen JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `occultism` | Occultism | Mixins (**26.1.2 and 1.21.1**). **Player-interactive:** Golden Sacrificial Bowl `startRitual` returns false when the ritual recipe is locked for the casting player. **Process (recipe must not start):** Spirit Fire conversion is cancelled while the `occultism:spirit_fire` recipe is locked (item thrower UUID when present); Crusher / Crystallizer spirits clear a locked `currentRecipe` and reset the timer (pickup stays allowed); Smelter spirit uses vanilla cooking ids; Dimensional Mineshaft `mine` is cancelled while the miner recipe is locked. Insert / pickup stays allowed. Config `mixins.occultism` default **on**. **Owner:** ritual = player; spirits = tamed owner UUID; Miner = `MachineOwners`; **no owner still applies**. See [Occultism JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `arsmagicalegacy` | Ars Magica: Legacy | Mixins (**26.1.2 only**; no AML build on 1.21.1). **Crafting Altar (process):** after `checkRecipe`, a locked spell-part id clears the active craft so ingredients are **not** consumed. Lock ids are spell-part registry ids (`arsmagicalegacy:drought`), not datapack recipe holders. **Rituals:** `Ritual.perform` is cancelled when the ritual registry id is locked for the casting player (`arsmagicalegacy:corruption`). **Spell transformation:** Drought `getRecipeFor` returns empty while the `arsmagicalegacy:spell_transformation` holder is locked, so the block is not replaced; waterlogging still runs. Config `mixins.arsmagicalegacy` default **on**. **Owner:** Altar = `MachineOwners`; ritual / Drought = caster when the caster is a player; **no owner still applies**. **Cannot be locked by recipe id:** Inscription Table part writing; Occulus / Obelisk fuels. See [Ars Magica: Legacy JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `ars_elemental` | Ars Elemental | Mixins (**1.21.1 only**; requires Ars Nouveau 5.14+). Apparatus / Imbuement / Glyph / Crush / Ritual Brazier inherit Ars Nouveau mixins, including `ars_elemental:netherite_upgrade` and Sauce armor / charm recipes. **Head Cut:** `DamageEvents.vorpalCut` is cancelled when the matching `ars_elemental:head_cut` recipe is locked, so the head does **not** drop. Config `mixins.ars_elemental` default **on**. **Owner:** caster player when present; otherwise world stages. **Cannot be locked by recipe id:** Disenchanting Altar, Soul Brazier. `set_horn` is shapeless crafting. See [Ars Elemental JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `vinery` | Let's Do: Vinery | Mixins (**1.21.1 only**; Farm & Charm + Foundation runtime). **Fermentation Barrel (process):** `findRecipe` returns null while locked, so fermentation does **not** start. **Apple Press (process):** `canProcessMashing` / `canProcessFermenting` return false while locked. Insert stays allowed. Config `mixins.letsdo` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. Types `vinery:wine_fermentation`, `vinery:apple_mashing`, `vinery:apple_fermenting`. Current Vinery uses Apple Press + Fermentation Barrel. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `bakery` | Let's Do: Bakery | Mixins (**1.21.1 only**). **Jam pot (process):** `stepCooking` is cancelled while `recipeId` is locked; `addIngredient` stays allowed. **Blank Cake (player-interactive):** `useItemOn` fails when the matching `bakery:blank_cake_interaction` recipe is locked for the interacting player. Farm & Charm pot / stove / cutting assembly inherit `farm_and_charm` mixins. Config `mixins.letsdo`. **Owner:** jam pot `MachineOwners`; Blank Cake = player. Baker Station is tool storage; `bakery:baking_station` JSON is vanilla crafting of the station. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `brewery` | Let's Do: Brewery | Mixins (**1.21.1 only**). **Brewstation (process):** `findActiveRecipe` returns null while locked, so brewing does **not** start. Insert stays allowed. Farm & Charm machines used by Brewery inherit those mixins. Config `mixins.letsdo`. **Owner:** `MachineOwners`; **no owner still applies**. Type `brewery:brewing`. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `candlelight` | Let's Do: Candlelight | Mixins (**1.21.1 only**). Cooking Pan / Large Cooking Pot / Candlelight Stove extend Farm & Charm Roaster / Cooking Pot / Stove, so the parent mixins gate them. Config `mixins.letsdo`. **Owner:** `MachineOwners`; **no owner still applies**. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `meadow` | Let's Do: Meadow | Mixins (**1.21.1 only**). **Process:** Cooking Cauldron `findRecipe` → null; Cheese Form `turn` cancelled while the cheese recipe is locked (milk / rennet insert stays allowed). **Player-interactive:** Felting Needle `getFeltingResult` empty while locked; Woodcutter `populateResult` clears a locked result. Meadow stove extends vanilla smoker (vanilla smoking gate). Config `mixins.letsdo`. **Owner:** cauldron / cheese = `MachineOwners`; felting / woodcutter = player; **no owner still applies**. Types `meadow:cooking`, `meadow:cheese`, `meadow:felting`, `meadow:woodcutting`. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `farm_and_charm` | Let's Do: Farm & Charm | Mixins (**1.21.1 only**; required kitchen layer for Bakery / Brewery / Candlelight). **Process (recipe must not start):** Cooking Pot / Stove / Roaster `getRecipe` → null; Mincer `findRecipe` → null; Crafting Bowl `findRecipe` empty; Stove grill lookup in `tickGrill` empty while the vanilla campfire recipe is locked (placing the item stays allowed); Silo `getDryItemRecipe` empty. **Cutting Board (player-interactive):** `chop` fails when the cut / assembly recipe is locked for the interacting player. Insert stays allowed. Config `mixins.letsdo`. **Owner:** machines = `MachineOwners`; Cutting Board = player; Silo lookup has **no** BE (world stages; player-stage rules fail-closed); **no owner still applies**. See [Let's Do JEI](#recipe-viewer-jei-detail). | 1.1.0.0.0 |
| `irons_spellbooks` | Iron's Spells 'n Spellbooks | Mixins (**1.21.1 only**). **Player-interactive (block_encoding):** Alchemist Cauldron `handleUse` fails when the previewed recipe output is a locked spell container; Arcane Anvil `onTake` refuses picking up an upgraded item when either input carries a locked spell; Scroll Forge never materializes a locked spell's scroll (result stays empty) and refuses shift-clicking a locked result out. Insert stays allowed. Config `mixins.irons_spellbooks` default **on**. **Subject:** the interacting player (no `MachineOwners`). **Matchers:** whole-spell registry ids such as `irons_spellbooks:fireball` (the id stored on the spell container item). **Cast-side locks** (casting / inscribing these spells) are **[Stage-Spells](Stage-Spells)**, not recipes. | 1.1.0.0.0 |
| `mynethersdelight` | My Nether's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). **Nether Stove / Cooking Pot / Cutting Board** extend FD classes and inherit the FD gates (`mixins.farmersdelight`) with no addon mixin. **Blazier (process):** `getRecipeFor` → empty while the vanilla cooking recipe is locked, so the cook does not start; insert stays allowed. Config `mixins.delight_addons` default **on** (Blazier only). **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** Blazier = vanilla smelting / blasting / smoking / campfire ids; FD cooking / cutting ids for the inherited machines. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `ends_delight` | End's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). End Stove extends FD `AbstractStoveBlockEntity` — the FD stove gate covers it; Cooking Pot / Cutting Board inherit the FD mixins. No dedicated addon mixin. **Matchers:** vanilla campfire ids (stove), `farmersdelight:cooking` / `farmersdelight:cutting` for pot / board. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `oceansdelight` | Ocean's Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). No custom machines: Cooking Pot / Cutting Board / fork uses inherit the FD gates. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `expandeddelight` | Expanded Delight | Mixins (**1.21.1 only**; Farmer's Delight runtime). **Juicer (process):** `getMatchingRecipe` → empty while the juicing holder is locked, so the juice does not start; insert stays allowed. Cooking Pot / stove inherit the FD gates. Config `mixins.delight_addons` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** `expandeddelight:…` juicing ids for the Juicer. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `brewinandchewin` | Brewin' And Chewin' | Mixins (**1.21.1 only**). **Keg (process):** `getMatchingRecipe` → empty while the `brewinandchewin:fermenting` holder is locked, so fermentation does not start; item / fluid insert stays allowed; the Keg re-scans after unlock without moving items. Config `mixins.brewin_and_chewin` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** type `brewinandchewin:fermenting`. **Does not** gate Keg pouring (drink serving, not a craft). See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `garnished` | Create: Garnished | Mixins (**1.21.1 only**; Create runtime). Fan processing types (`garnished:freezing` + 16 `garnished:*_dye_blowing` recipe types) are gated by the **addon fan-type catch-all** (`mixins.create_fan_types`); all other machines (mixing, crushing, milling, …) run Create's own types and inherit `mixins.create`. **Owner:** thrower UUID / null OK (fan). See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `dndesires` | Create: Dreams n' Desires | Mixins (**1.21.1 only**; Create runtime). Fan processing types (`dndesires:sanding`, `seething`, `freezing`, `dragon_breathing`) are gated by the **addon fan-type catch-all** (`mixins.create_fan_types`); Gold Mixer / other basin machines run Create's own types and inherit `mixins.create` (BasinOperating). **Owner:** thrower UUID / null OK (fan). See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `create_diesel_generators` | Create: Diesel Generators | Mixins (**1.21.1 only**; Create runtime). **Process (recipe must not start):** Distillation Tank (`createdieselgenerators:distillation`; `getMatchingRecipes` strips locked holders), Bulk Fermenter (`bulk_fermenting`, same), Basin Spout Casting (`casting`; spout `fillBlock` cancelled for the spout owner). **Player-interactive:** Wire Cutters / Hammer right-click **use** cancelled while the `wire_cutting` / `hammering` single-item recipe is locked for the using player (held stack = input). Basin fermenting runs through the Create basin mixins. Insert stays allowed everywhere. Config `mixins.create_diesel_generators` default **on**. **Owner:** machines = `MachineOwners`; tools = player; **no owner still applies**. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `ars_additions` | Ars Additions | Mixins (**1.21.1 only**; requires Ars Nouveau). Apparatus / Enchantment / Glyph / Crush recipes ship on the standard Ars Nouveau types and inherit `mixins.ars_nouveau`. **Enchanting Wixie Cauldron:** dedicated mixin strips locked vanilla crafting ids from its `getRecipesForStack` override (the base Wixie mixin does not see the override). Config `mixins.ars_additions` default **on** (needs `mixins.ars_nouveau`). **Owner:** same as Ars Nouveau paths. See [Recipe viewer (JEI) detail](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `ars_creo` | Ars Creo | No recipe gates (**1.21.1 only**; integration mod). Contraption behaviors and SU generation are not craft recipes — nothing to stage-lock. | 1.2.0.0.0 |
| `fluxnetworks` | Flux Networks | Mixins (**1.21.1 only**). **In-world flux dust recipe:** the obsidian-bonk conversion (redstone ItemEntity below obsidian, bedrock / flux block two below) is cancelled when the synthetic id `fluxnetworks:flux_dust` is locked for the clicking player — the setup stays in place and unlock needs no re-build. **Crafting recipes** (flux dust -> blocks, storage upgrade, config wipe) are vanilla shaped / shapeless crafts and inherit the vanilla crafting lock. Config `mixins.flux_networks` default **on**. **Subject:** clicking player. See [Flux Networks](#flux-networks). | 1.2.0.0.0 |
| `create_mechanical_extruder` | Create: Mechanical Extruder | Mixins (**1.21.1 only**; Create + Mechanicals Lib runtime). **Extruder (process):** `getRecipe` returns empty while the `create_mechanical_extruder:extruding` holder is locked, so the cycle never actuates — side blocks are not consumed, no output is rolled; re-scans after unlock without moving blocks. Covers andesite + brass machines (single abstract BE). Config `mixins.mechanical_extruder` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. See [Create: Mechanical Extruder](#create-mechanical-extruder). | 1.2.0.0.0 |
| `tfmg` | Create: The Factory Must Grow (community edition) | Mixins (**1.21.1 only**; Create runtime). **Process (recipe must not start):** Coke Oven (`tfmg:coking`), Blast Stove (`tfmg:hot_blast`), Casting Basin (`tfmg:casting`), Distillation Tower (`tfmg:distillation`), Blast Furnace (`tfmg:industrial_blasting`), Winding Machine (`tfmg:winding`), Vat (`tfmg:vat`), Polarizer (`tfmg:polarizing`, static lookup + lightning conversion) — `findRecipe` / `getMatchingRecipe` / static lookup return nothing while locked, mid-cycle wraps clear a recipe that got locked after acquisition, so no output is ever rolled. Insert stays allowed. Config `mixins.tfmg` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. See [TFMG (The Factory Must Grow, community edition)](#tfmg-the-factory-must-grow-community-edition). | 1.2.0.0.0 |
| `createbigcannons` | Create Big Cannons | Mixins (**1.21.1 only**; Create runtime). **Block-recipe machines (recipe must not start):** cannon drill boring (`createbigcannons:drill_boring` — locked recipe resolves as unmatched, drill stalls), built-up heating (`built_up_heating` — wand / heating never assembles the barrel), cannon casting (`cannon_casting` — cast reports invalid casting, never assembles). Ids come from CBC's own block-recipe manager (not the vanilla RecipeManager). **Inherited gates:** melting = Create base basin gate; munition assembly = vanilla crafting / deployer. Config `mixins.create_big_cannons` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. See [Create Big Cannons](#create-big-cannons). | 1.2.0.0.0 |
| `draconicevolution` | Draconic Evolution | Mixins (**1.21.1 only**; Brandon's Core runtime). **Fusion Crafting (process):** after `startCraft` commits the holder, a locked `draconicevolution:fusion_crafting` recipe is cleared and the start is cancelled — the core never reaches START. Injectors / pedestal insert stays allowed. Config `mixins.draconic_evolution` default **on**. **Owner:** `MachineOwners` on the core; **no owner still applies**. See [Draconic Evolution fusion crafting in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `ad_astra` | Ad Astra | Mixins (**1.21.1 only**; Resourceful Lib / Common Storage Lib runtime). **Process (recipe must not start):** Compressor, Oxygen Loader, Fuel Refinery, Cryo Freezer (`canCraft` false while locked), NASA Workbench (`canCraft` false for the whole 14-slot craft), Etrionic Blast Furnace (`canCraft` vanilla blasting + `canCraftAlloying`). A locked lookup clears the stored recipe. Insert stays allowed. Config `mixins.ad_astra` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. **Matchers:** types listed in the JEI section. See [Ad Astra machines in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `nautec` | NauTec / Nautec 2 | Mixins (**Nautec 2: 26.1.2 and 1.21.1**; **original NauTec: 1.21.1 only**). Same mod id `nautec`; the two jars cannot load together. **Nautec 2 process (recipe must not start):** Mixer, Pressure Forge, Incubator, Mutator, Laser Crafting Matrix, Resonance Chamber, Aquatic Catalyst, Abyssal Enchanter, Laser Purification (vanilla smelting ids), Combustion Dynamo additive, BioReactor colony feeding. **In-world:** item etching and laser item transformation. **Player-interactive:** Augmentation Station start. **Original NauTec:** Mixer, Incubator, Mutator, Aquatic Catalyst, laser transformation, item etching, Augmentation Station. Insert stays allowed. Config `mixins.nautec` default **on**. **Owner:** machines = `MachineOwners`; augmentation = player; etching / laser transform = thrower when present; **no owner still applies**. See [NauTec / Nautec 2 recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `stellaris` | Stellaris | Mixins (**26.1.2 and 1.21.1**; Potentials runtime). **1.21.1 process:** Fuel Refinery, Water Separator, Rocket Station (`CachedCheck.getRecipeFor` empty while locked). **26.1.2 process:** Fuel Refinery, Electrolyzer, Blender (incl. vanilla crafting fallback), Engineering Station. **26 vaccine (player-interactive):** result stays empty for the interacting player. Insert stays allowed. Config `mixins.stellaris` default **on**. **Owner:** machines = `MachineOwners`; vaccine = player; **no owner still applies**. See [Stellaris recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `pneumaticcraft` | PneumaticCraft: Repressurized | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** Pressure Chamber (locked recipes never enter the applicable list, including disenchant / enchant variants), Thermopneumatic Processing Plant, Refinery, Fluid Mixer (cached holder empty; mid-cycle lock clears the active recipe), Assembly drill / laser / drill+laser (locked recipes stripped from the program list and IO pickup). **Heat Frame:** locked cooling recipes and vanilla smelting ids resolve as unmatched. **Explosion crafting:** locked `explosion_crafting` holder yields no conversion. Insert stays allowed. Config `mixins.pneumaticcraft` default **on**. **Owner:** machines = `MachineOwners`; heat frame = BE under the frame when present; explosion = world stages; **no owner still applies**. See [PneumaticCraft: Repressurized recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `apotheosis` | Apotheosis | Mixins (**26.1.2 and 1.21.1**; Placebo + Apothic Attributes runtime). **Player-interactive:** Salvaging Table (locked matches stripped from `findMatch`), Reforging Table (`getRecipeFor` null; result cannot be taken), Gem Cutting Table (`clickMenuButton` cancelled). Smithing-table recipes (`socketing`, `add_sockets`, `withdrawal`, `malice`, `supremacy`, `unnaming`, charm infusion) inherit the vanilla **smithing** gate. Insert stays allowed. Config `mixins.apotheosis` default **on**. **Subject:** interacting player. See [Apotheosis / Apothic Enchanting recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `apothic_enchanting` | Apothic Enchanting | Mixins (**26.1.2 and 1.21.1**; optional Apotheosis module). **Player-interactive:** enchanting-table infusion. A locked infusion click is cancelled **before** XP / lapis are spent; `InfusionRecipe.findMatch` returns null while locked. Types `apothic_enchanting:infusion`, `keep_nbt_infusion`. Config `mixins.apotheosis` default **on**. **Subject:** interacting player. See [Apotheosis / Apothic Enchanting recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `forbidden_arcanus` | Forbidden & Arcanus | Mixins (**26.1.2 and 1.21.1**; Valhelsia Core runtime). **Process (recipe must not start):** **1.21.1** Clibano combustion (`canSmelt` false while locked). **26.1.2** Clibano melting / alloying and Essence Cauldron `essence_transform` (locked lookup empty). **Player-interactive:** Hephaestus ritual start returns false when the ritual **registry** id is locked (`forbidden_arcanus:draco_arcanus_boots`). Insert stays allowed. Config `mixins.forbidden_arcanus` default **on**. **Owner:** Clibano / cauldron = `MachineOwners`; ritual = player; **no owner still applies**. See [Forbidden & Arcanus recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `botania` | Botania Revived | Mixins (**26.1.2 and 1.21.1**; Patchouli runtime). **Process (recipe must not start):** Petal Apothecary, Runic Altar, Botanical Brewery, Mana Pool, Terra Plate, Pure Daisy, Orechid / Ignem / Marimorphosis, Alfheim elven trade, Dendric Suffuser, Crafty Crate (vanilla crafting ids, including last-recipe `byKey`). Locked lookups resolve as unmatched. Insert / throw stays allowed. Config `mixins.botania` default **on**. **Owner:** petal / mana pool = thrower UUID when present; else `MachineOwners`; **no owner still applies**. See [Botania Revived recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `actuallyadditions` | Actually Additions | Mixins (**1.21.1 only**). **Process (recipe must not start):** Crusher, Empowerer, Fermenting Barrel, Canola Press, Coffee Machine (`coffee_ingredient` effects), Atomic Reconstructor conversion / color lenses (tick **and** redstone `activateOnPulse`). Locked lookups resolve as unmatched while the machine runs. Insert stays allowed. Coffee bean storage is tag-based and stays allowed. Config `mixins.actuallyadditions` default **on**. **Owner:** `MachineOwners`; **no owner still applies**. See [Actually Additions recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `mysticalagradditions` | Mystical Agradditions | Inheritance (**26.1.2 and 1.21.1**). No addon machine. Infusion / awakening / reprocessor recipes run on Mystical Agriculture machines and inherit `mixins.mysticalagriculture`. Crafting-table recipes inherit the vanilla crafting lock. See [Mystical Agradditions](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `justdirethings` | Just Dire Things | Mixins (**26.1.2 and 1.21.1**). **Process (recipe must not start):** goo spread (`goospread`, plus 1.21.1 `goospread_tag`) and in-world fluid drop (`fluiddrop`). Locked matches do not convert. Paxel / ability recipes inherit the vanilla **smithing** lock. Config `mixins.justdirethings` default **on**. **Owner:** goo = `MachineOwners` when claimed; fluid drop = thrower UUID when present; **no owner still applies**. **Does not** gate Paradox Machine snapshot restore. See [Just Dire Things recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `justdynathings` | Just Dyna Things | Mixins (**26.1.2 and 1.21.1**; requires Just Dire Things; 26 also CakeStickLib). **1.21.1 process:** Paradox Mixer (`paradox_mixer`), Reforger (`reforger`). **26.1.2 process:** fluid mixer (JDT `fluiddrop` ids), Ferricore / Blaze Gold / Eclipse Alloy anvil fuel recipes, Paradox infusion (`paradox_infusion`). Locked lookups resolve as unmatched. Insert stays allowed. Config `mixins.justdynathings` default **on**. **Owner:** machines = `MachineOwners`; paradox infusion = thrower when present; **no owner still applies**. **Does not** gate 1.21.1 data-map anvil repair / Thermo, or 26 Celestigem FE repair. See [Just Dyna Things recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |
| `ars_technica` | Ars Technica | Mixins (**1.21.1 only**; Ars Nouveau + Create runtime). Apparatus recipes inherit Ars Nouveau. Glyphs Press / Pack / Carve / Polish / Whirl / Apply / Obliterate / Fuse / Telefeast execute Create **or** vanilla holder ids (pressing, compacting, crafting pack, stonecutting, cutting, sandpaper, crushing, splashing, haunting, item application, mixing, filling); a locked holder does not convert. Config `mixins.ars_technica` default **on**. **Subject:** casting player when present; spell entities reuse the UUID stored at spawn. See [Ars Technica recipes in JEI](#recipe-viewer-jei-detail). | 1.2.0.0.0 |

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
