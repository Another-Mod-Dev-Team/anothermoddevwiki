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
| JEI recognition of additional modded recipes | Another Stages 1.1.0.0.0 |
| Additional mod integrations; supported mods vary by Minecraft version — see [Compatibility list](#compatibility-list-full-support) | Another Stages 1.1.0.0.0 |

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
| `polymorph_plus` | Polymorph+ | Mixin | 1.0.0.0.0 |
| `polymorph` | Polymorph | Mixin | 1.0.0.0.0 |
| `toms_storage` | Tom's Simple Storage | Mixin (Crafting Terminal) | 1.0.0.0.0 |
| `sophisticatedcore` | Sophisticated Core | Mixins (crafting upgrades; cooking/auto-cooking; block converter) | 1.0.0.0.0 |
| `ae2` | Applied Energistics 2 | Mixins | 1.0.0.0.0 |
| `extendedae` | ExtendedAE | Mixins | 1.0.0.0.0 |
| `advanced_ae` | AdvancedAE | Mixins | 1.0.0.0.0 |
| `refinedstorage` | Refined Storage 2 | Mixins (pattern encoding; autocrafting; Autocrafter) | 1.0.0.0.0 |
| `craftingstation` | Crafting Station | Mixin (menu) | 1.0.0.0.0 |
| `energizedpower` | Energized Power | Mixins (processing machines; powered furnaces; alloy smelting; auto-crafter) | 1.0.0.0.0 |
| `enderio` | Ender IO | Mixins (Crafter; Alloy Smelter; Sag Mill; Slicer; Painting Machine; Soul Binder; Vat) | 1.0.0.0.0 |
| `mekanism` | Mekanism | Mixins (processing machines; Formulaic Assemblicator; QIO; Thermal Evaporation). Owner: Mekanism security takes priority on secured machines. **26.1.2:** targets Mekanism Modern; previously tested on Version Locked too | 1.0.0.0.0 |
| `ftbic` | FTB Industrial Contraptions | Mixins (**26.1.2 only**: powered furnaces; macerating; extruding; refining; centrifuging). Adapted cooking uses vanilla smelting ids | 1.0.0.0.0 |
| `create` | Create | Mixins (**1.21.1 only**: Mechanical Crafter; fans; Mixer; Press; Millstone; Saw; Crushing Wheels; Deployer; manual item application; Spout; Item Drain; sandpaper). Fans use the item thrower. Filling and emptying may share ids: distinguish with `recipe_types` `create:filling` / `create:emptying` | 1.0.0.0.0 |
| `createaddition` | Create Crafts & Additions | Mixins (**1.21.1 only**: Rolling Mill; Tesla Coil charging) | 1.0.0.0.0 |
| `create_enchantment_industry` | Create Enchantment Industry | Mixins (**1.21.1 only**: Printer; Grindstone Drain) | 1.0.0.0.0 |
| `create_dragons_plus` | Create Dragons Plus | Mixins (**1.21.1 only**: fan ending and freezing; item thrower as owner) | 1.0.0.0.0 |
| `create_new_age` | Create New Age | Mixins (**1.21.1 only**: Energiser) | 1.0.0.0.0 |
| `forestry` | Forestry CE | Mixins (**1.21.1 only**: Worktable (vanilla crafting ids); Carpenter; Centrifuge; Squeezer; Still; Fermenter; Smelter; Thermionic Fabricator; Moistener; Alveary Hygroregulator) | 1.1.0.0.0 |
| `integrateddynamics` | Integrated Dynamics | Mixins (manual and mechanical Squeezer and Drying Basin, including facade recipes). Manual and mechanical machines have separate recipe types | 1.1.0.0.0 |
| `integratedcrafting` | Integrated Crafting | Mixins (crafting jobs; inherits vanilla crafting, stonecutter and smithing locks) | 1.1.0.0.0 |
| `integratedterminals` | Integrated Terminals | Mixins (terminal crafting grid; vanilla crafting ids) | 1.1.0.0.0 |
| `farmersdelight` | Farmer's Delight | Mixins (Cooking Pot; Cutting Board; Stove and Skillet). Stove and Skillet use `minecraft:campfire_cooking` | 1.1.0.0.0 |
| `sliceanddice` | Create Slice & Dice | Mixins (**1.21.1 only**: Slicer belt, in-world and basin cutting) | 1.1.0.0.0 |
| `powah` | Powah! Rearchitected | Mixins (Energizing Orb) | 1.1.0.0.0 |
| `mysticalagriculture` | Mystical Agriculture | Mixins (Infusion Altar; Awakening Altar; Reprocessor; Soul Extractor; Soulium Spawner; Essence Furnace; Enchanter; Ore Infuser (**26.1.2 only**)). Essence Furnace uses vanilla smelting ids | 1.1.0.0.0 |
| `oritech` | Oritech | Mixins (processing machines; generators; Powered Furnace; Laser; particle collision; reactor fuel; Bedrock Extractor (**26.1.2 only**); Deep Drill (**1.21.1 only**)) | 1.1.0.0.0 |
| `thaumaturge` | Thaumaturge | Mixins (Arcane Workbench; Infusion Matrix; Salis Mundus; Crucible; Thaumatorium; Infernal Furnace; Pattern Crafter). Infernal Furnace uses vanilla smelting ids; Pattern Crafter uses vanilla crafting ids | 1.1.0.0.0 |
| `neovitae` | Neo Vitae | Mixins (Ara Vitae; Vitae Link; Tabula Vitae; Hellfire Forge; Athanor; Alchemy Array; Sanguine Crafter; meteor catalyst). Tabula Vitae uses `neovitae:alchemytable` | 1.1.0.0.0 |
| `ars_nouveau` | Ars Nouveau | Mixins (**1.21.1 only**: Enchanting Apparatus; Scribes Table; Ritual Brazier; Crafting Lectern; Imbuement Chamber; Wixie Cauldron; Crush spell). Rituals use `recipes` with the ritual id (e.g. `ars_nouveau:sunrise`). Enchanting Apparatus types: `ars_nouveau:enchanting_apparatus`, `enchantment`, `armor_upgrade`, `spell_write`, `prestidigitation` | 1.1.0.0.0 |
| `astralsorcery` | Astral Sorcery | Mixins (**1.21.1 only**: Starlight Crafting Altar; Starlight Infuser; Lightwell; Lumen Crystallizer; Attunement Altar). Attunement uses `recipes` `astralsorcery:player_attunement` / `astralsorcery:item_attunement` | 1.1.0.0.0 |
| `cookingforblockheads` | Cooking for Blockheads | Mixins (Cooking Table; Oven; Toaster). Oven uses `minecraft:smelting` and `minecraft:smoking`; **26.1.2** also `minecraft:campfire_cooking` and `cookingforblockheads:oven` | 1.1.0.0.0 |
| `exdeorum` | Ex Deorum | Mixins (manual, mechanical and compressed Sieves; manual, mechanical and compressed Hammers; Lava and Water Crucibles; Barrel) | 1.1.0.0.0 |
| `immersiveengineering` | Immersive Engineering | Mixins (**1.21.1 only**: Crusher; Arc Furnace; Metal Press; Squeezer; Fermenter; Refinery; Mixer; Sawmill; Bottling Machine; Coke Oven; Blast Furnaces; Alloy Smelter; Garden Cloche; Auto Workbench; Assembler; Engineer's Workbench; hammer crushing) | 1.1.0.0.0 |
| `industrialforegoing` | Industrial Foregoing | Mixins (Dissolution Chamber; Fluid Extractor; Ore and Fluid Lasers; Material StoneWork Factory; Resourceful Furnace). Inherits vanilla smelting and crafting locks for those processes | 1.1.0.0.0 |
| `create_central_kitchen` | Create: Central Kitchen | Mixins (**1.21.1 only**: Deployer and Saw cutting; Cooking Pot automation; inherits Farmer's Delight recipe locks) | 1.1.0.0.0 |
| `occultism` | Occultism | Mixins (Golden Sacrificial Bowl rituals; Spirit Fire; Crusher, Crystallizer and Smelter spirits; Dimensional Mineshaft). Spirit Fire uses the item thrower | 1.1.0.0.0 |
| `arsmagicalegacy` | Ars Magica: Legacy | Mixins (**26.1.2 only**: Crafting Altar; rituals; spell transformation). Altar and rituals use `recipes` with spell-part or ritual ids (e.g. `arsmagicalegacy:drought`, `arsmagicalegacy:corruption`) | 1.1.0.0.0 |
| `ars_elemental` | Ars Elemental | Mixins (**1.21.1 only**: inherits Ars Nouveau; Head Cut; horn crafting) | 1.1.0.0.0 |
| `vinery` | Let's Do: Vinery | Mixins (**1.21.1 only**: Fermentation Barrel; Apple Press) | 1.1.0.0.0 |
| `bakery` | Let's Do: Bakery | Mixins (**1.21.1 only**: Jam Pot; Blank Cake; Farm & Charm kitchen machines) | 1.1.0.0.0 |
| `brewery` | Let's Do: Brewery | Mixins (**1.21.1 only**: Brewstation; Farm & Charm machines) | 1.1.0.0.0 |
| `candlelight` | Let's Do: Candlelight | Mixins (**1.21.1 only**: Cooking Pan; Large Cooking Pot; Stove). Uses `farm_and_charm` recipe types | 1.1.0.0.0 |
| `meadow` | Let's Do: Meadow | Mixins (**1.21.1 only**: Cooking Cauldron; Cheese Form; Felting Needle; Woodcutter; Stove). Stove uses `minecraft:smoking` | 1.1.0.0.0 |
| `farm_and_charm` | Let's Do: Farm & Charm | Mixins (**1.21.1 only**: Cooking Pot; Stove; Roaster; Mincer; Crafting Bowl; Silo; Cutting Board). Stove grills use `minecraft:campfire_cooking`; Silo uses `farm_and_charm:drying` | 1.1.0.0.0 |
| `irons_spellbooks` | Iron's Spells 'n Spellbooks | Mixins (**1.21.1 only**: Alchemist Cauldron; Arcane Anvil; Scroll Forge). Uses spell ids (e.g. `irons_spellbooks:fireball`); casting locks: [Stage-Spells](Stage-Spells) | 1.1.0.0.0 |
| `mynethersdelight` | My Nether's Delight | Mixins (**1.21.1 only**: Stove; Cooking Pot; Cutting Board; Blazier). Blazier uses vanilla cooking ids | 1.1.0.0.0 |
| `ends_delight` | End's Delight | Mixins (**1.21.1 only**: Stove (`minecraft:campfire_cooking`); Cooking Pot; Cutting Board) | 1.1.0.0.0 |
| `oceansdelight` | Ocean's Delight | Mixins (**1.21.1 only**: Farmer's Delight Cooking Pot; Cutting Board; fork use) | 1.1.0.0.0 |
| `expandeddelight` | Expanded Delight | Mixins (**1.21.1 only**: Juicer; Farmer's Delight Cooking Pot and Stove) | 1.1.0.0.0 |
| `brewinandchewin` | Brewin' And Chewin' | Mixins (**1.21.1 only**: Keg) | 1.1.0.0.0 |
| `garnished` | Create: Garnished | Mixins (**1.21.1 only**: fan freezing and dye blowing; Create machines) | 1.1.0.0.0 |
| `dndesires` | Create: Dreams n' Desires | Mixins (**1.21.1 only**: fan sanding, seething, freezing and dragon breathing; Gold Mixer; Create machines) | 1.1.0.0.0 |
| `create_diesel_generators` | Create: Diesel Generators | Mixins (**1.21.1 only**: Distillation Tank; Bulk Fermenter; Basin Fermenter; Spout Casting; Wire Cutters; Hammer). Recipe types use the `createdieselgenerators:` namespace | 1.1.0.0.0 |
| `ars_additions` | Ars Additions | Mixins (**1.21.1 only**: inherits Ars Nouveau; Enchanting Wixie Cauldron) | 1.1.0.0.0 |
| `fluxnetworks` | Flux Networks | Mixins (**1.21.1 only**: in-world flux dust conversion; crafting). Dust conversion uses `recipes` `fluxnetworks:flux_dust` | 1.1.0.0.0 |
| `create_mechanical_extruder` | Create: Mechanical Extruder | Mixins (**1.21.1 only**: Andesite and Brass Extruders) | 1.1.0.0.0 |
| `tfmg` | Create: The Factory Must Grow (community edition) | Mixins (**1.21.1 only**: Coke Oven; Blast Stove; Casting Basin; Distillation Tower; Blast Furnace; Winding Machine; Vat; Polarizer) | 1.1.0.0.0 |
| `createbigcannons` | Create Big Cannons | Mixins (**1.21.1 only**: cannon drill boring; built-up heating; cannon casting; melting; munition assembly). Block recipes use `recipes` with the file ids from `data/<namespace>/createbigcannons/block_recipes/` (e.g. `createbigcannons:built_up_steel_cannon_barrel`) | 1.1.0.0.0 |
| `draconicevolution` | Draconic Evolution | Mixins (**1.21.1 only**: Fusion Crafting) | 1.1.0.0.0 |
| `ad_astra` | Ad Astra | Mixins (**1.21.1 only**: Compressor; Oxygen Loader; Fuel Refinery; Cryo Freezer; NASA Workbench; Etrionic Blast Furnace). Etrionic Blast Furnace blasting uses `minecraft:blasting` | 1.1.0.0.0 |
| `nautec` | NauTec / Nautec 2 | Mixins (**Nautec 2:** Mixer; Pressure Forge; Incubator; Mutator; Laser Crafting Matrix; Resonance Chamber; Aquatic Catalyst; Abyssal Enchanter; Laser Purification; Combustion Dynamo; BioReactor; item etching; laser transformation; Augmentation Station. **Original NauTec, 1.21.1 only:** Mixer; Incubator; Mutator; Aquatic Catalyst; item etching; laser transformation; Augmentation Station). In-world etching and laser transformation use the item thrower | 1.1.0.0.0 |
| `stellaris` | Stellaris | Mixins (**1.21.1:** Fuel Refinery; Water Separator; Rocket Station. **26.1.2:** Fuel Refinery; Electrolyzer; Blender; Engineering Station; vaccines) | 1.1.0.0.0 |
| `pneumaticcraft` | PneumaticCraft: Repressurized | Mixins (Pressure Chamber; Thermopneumatic Processing Plant; Refinery; Fluid Mixer; Assembly; Heat Frame; explosion crafting) | 1.1.0.0.0 |
| `apotheosis` | Apotheosis | Mixins (Salvaging Table; Reforging Table; Gem Cutting Table; Smithing Table) | 1.1.0.0.0 |
| `apothic_enchanting` | Apothic Enchanting | Mixins (enchanting-table infusion) | 1.1.0.0.0 |
| `forbidden_arcanus` | Forbidden & Arcanus | Mixins (Clibano; Essence Cauldron (**26.1.2 only**); Hephaestus rituals). Rituals use `recipes` with the ritual registry id (e.g. `forbidden_arcanus:draco_arcanus_boots`) | 1.1.0.0.0 |
| `botania` | Botania Revived | Mixins (Petal Apothecary; Runic Altar; Botanical Brewery; Mana Pool; Terra Plate; Pure Daisy; Orechid; Ignem; Marimorphosis; elven trade; Dendric Suffuser; Crafty Crate). Petal Apothecary and Mana Pool use the item thrower | 1.1.0.0.0 |
| `actuallyadditions` | Actually Additions | Mixins (**1.21.1 only**: Crusher; Empowerer; Fermenting Barrel; Canola Press; Coffee Machine; Atomic Reconstructor) | 1.1.0.0.0 |
| `mysticalagradditions` | Mystical Agradditions | Inheritance (Mystical Agriculture machines and recipe types; vanilla crafting) | 1.1.0.0.0 |
| `justdirethings` | Just Dire Things | Mixins (goo spread; in-world fluid drop; Smithing Table). Fluid drop uses the item thrower | 1.1.0.0.0 |
| `justdynathings` | Just Dyna Things | Mixins (**1.21.1:** Paradox Mixer; Reforger. **26.1.2:** fluid mixer; anvil fuel recipes; Paradox Infusion) | 1.1.0.0.0 |
| `ars_technica` | Ars Technica | Mixins (**1.21.1 only**: Ars Nouveau Apparatus; processing glyphs). Glyphs use Create or vanilla recipe ids | 1.1.0.0.0 |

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
