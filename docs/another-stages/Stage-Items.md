# Stage Items

| [KubeJS](#1-kubejs-preferred) | [JSON](#2-datapack-json) |
| --- | --- |

[← Home](Home) · [Overlapping restrictions](Overlapping-Restrictions) · [Stage-Curios](Stage-Curios)

Restrict items based on player, team, or world stages.

> **Advanced message:** `pickup_message` and `hidden_item_name` also accept a **MessageSpec object** (`{"target": ..., "distance": ..., "color": "#RRGGBB", "in": "chat|action_bar|title", "text": "lang.key"}`) and the Kube `.pickupMessage(...)` / `.hiddenItemName(...)` verbs accept an `IskaLib.message()` builder — **since AS 1.1.0.0.0** (Library 1.16.0.0.0+). Legacy string form is unchanged (for names/presentation, `target`/`in` are ignored; text + color apply). Full schema: [Message-Spec](#/iskandert-utilities/Message-Spec).

When several rules match the same item, see **[Overlapping restrictions](Overlapping-Restrictions)** (`.priority` picks primary for exclusive presentation; some effects may still stack).

### Heritage

Same feature as the old Utils / Library wiki (JSON only there) ([Stage-Items](#/iskandert-utilities/Stage-Items)):

1. **Utilities** — `iska_utils:stage_item` (any `load/**`; recommended `load/iska_utils_stage_items/`).
2. **Library `1.12.0.0.0+`** — alias `iska_lib:stage_item`.
3. **Another Stages** — owns gating when installed (Library skips its handler). Old packs keep working without edits.

> **Backward compatibility is JSON only.** Old `iska_utils:` / `iska_lib:` JSON files keep working, but there was never a KubeJS API for stages in Utilities or Library: KubeJS stage scripts (managers, recipe / block / GUI locks) require **Another Stages**.

Canonical new type: `another_stages:stage_item`. **Path:** any `data/<ns>/load/**/*.json` with matching `type` (subfolders are conventions only).

| Feature | Since |
|---------|--------|
| Core JSON gating (`stages`, `items`, `exclude`, containers, `other_case`, consequences, DEF_*) | Utilities → Library (see [old wiki](#/iskandert-utilities/Stage-Items)); still valid; **moved to Another Stages** when AS is installed |
| Types `iska_utils:stage_item` / `iska_lib:stage_item` | Pre-AS (legacy, still accepted) |
| Mod conditions on load JSON | Utilities **3.5.0.0.0+** (still valid); owned by AS when installed |
| Datapack `another_stages:stage_item` | Another Stages 1.0.0.0.0 |
| KubeJS fluent managers (`AnotherStages.items`) | Another Stages 1.0.0.0.0 |
| KubeJS `AnotherStagesEvents.restrictions` (preferred) | Another Stages 1.0.0.0.0 |
| `priority` / `.priority(n)` (overlap primary) | Another Stages 1.0.0.0.0 (see [Overlapping-Restrictions](Overlapping-Restrictions)) |
| `tooltips` / `hide_default_tooltips` | Another Stages 1.0.0.0.0 |
| `recipe_viewer` (`overlay` / `hardcore` / `hide`) | Another Stages 1.0.0.0.0 |
| `hide_item_name` / `hidden_item_name` (Unfamiliar or custom) | Another Stages 1.0.0.0.0 |
| `other_case: ["all"]` shorthand | Another Stages 1.0.0.0.0 |
| `cases` alias of `other_case` (both accepted; merge if both present) | Another Stages 1.0.0.0.0 |
| Case `inventory` (player inv scan; default every 30 ticks) | Another Stages 1.0.0.0.0 |
| `inventory_ticks` | Another Stages 1.0.0.0.0 |
| `can_pickup` / `pickup_message` | Another Stages 1.0.0.0.0 |
| Kube `.caseAll(X)` (click+hands+inventory) | Another Stages 1.0.0.0.0 |
| Kube `.caseRightClick` / `.consequenceBlock` / `.cases` / `.consequences` | Another Stages 1.0.0.0.0 |
| Click cancel client+server (`cases` + `consequence`) | Another Stages 1.0.0.0.0 |
| Overlay lock without dark tint; lock also on JEI ingredient list | Another Stages 1.0.0.0.0 |
| `bundle_pickup` (redirect locked items into an equipped Stage Bundle) | Another Stages 1.1.0.0.0 |
| Case `case_armor` (throttled armor-slot sweep) | Another Stages 1.1.0.0.0 |
| Case `case_curio` (throttled Curios-slot sweep; no-op without Curios) | Another Stages 1.1.0.0.0 |
| `block_magnets` / `.blockMagnets(bool)` (deny magnet-style attraction of locked ItemEntities) | Another Stages 1.1.0.0.0 |

`overwritable` is obsolete and ignored if present.

---

## 1. KubeJS (preferred)

Register restrictions with **`AnotherStagesEvents.restrictions`** in **`server_scripts`**. Stage **queries and mutators** (`AnotherStages.playerHasStage` / `addPlayerStage` / …) stay on the **`AnotherStages`** binding for any server script event (no `Stages` alias) — full catalog + classic JS `if`/`for`/`while`: **[Kube-Stage-API](Kube-Stage-API)**. Fluent `.logic*` / `.stages` / `.when` below remain valid for persistent gating. Legacy top-level `AnotherStages.items.restrict()…` still works.

### Classic AND

```js
AnotherStagesEvents.restrictions(event => {
  event.items.restrict()
    .id('pack:bronze_swords') // optional; otherwise auto-id
    .logicAnd()
    .stages([
      { stage_type: 'player', stage: 'bronze_age', is: false },
    ])
    .items(['minecraft:diamond_sword', '#c:tools', '@ae2'])
    .exclude(['minecraft:wooden_sword'])
    .caseRightClick().caseMainHand()
    // or .caseAll() / .caseAll(20) — click+hands+inventory (ticks <1 → 30)
    // .caseInventory() / .caseInventory(20)
    // .cases(['right_click', 'inventory'])  // array or string
    .canPickup(false)
    .blockMagnets(true) // magnets must not vacuum/pull/teleport locked items
    .pickupMessage(true) // or String / Text; omit/false = silent
    .consequenceBlockDrop()
    // or .consequences('block_drop') / .consequences(['block_drop'])
    .tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
    .tooltip(Text.of('Requires bronze age'))
    .hideDefaultTooltips(false)
    .viewerOverlay() // or .viewerHardcore() / .viewerHide()
    .hideItemName(true) // default: Unfamiliar Item (red); false = real name + lock chars
    .hiddenItemName(Text.translate('pack.custom.locked_name')) // optional custom name
})
```

Prefer **bundled** datapack files (one JSON, many `restrictions`) when not using Kube.

Auto-id form: `another_stages:kjs/item/<fingerprint>` (collisions get `_2`, `_3`, …).

### DEF_OR (branches)

Indices in `.when([...], …)` match positions in `.stages([...])` (same model as JSON `if` / `conditions`). Indices inside one branch are always AND.

```js
AnotherStagesEvents.restrictions(event => {
  event.items.restrict()
    .id('pack:def_or_demo')
    .logicDefOr()
    .stages([
      { stage_type: 'player', stage: 'example_stage', is: false },       // 0
      { stage_type: 'world', stage: 'example_world_stage', is: false }, // 1
      { stage_type: 'player', stage: 'admin', is: true },               // 2
    ])
    .when([0], branch => branch
      .containersWhitelist(true)
      .containers(['net.namespace.inventory.container.ExampleCraftingContainer'])
      .items(['minecraft:diamond_sword'])
      .consequenceDrop()
    )
    .when([1], branch => branch
      .containers(['net.namespace.inventory.container.ExampleChestContainer'])
      .caseRightClick().caseLeftClick()
      .items(['minecraft:nether_star'])
      .consequenceBlockDelete()
    )
})
```

`.logicDefOr()` — the rule is active if **any** `.when()` branch passes. Empty `.when()` list = not active. Per-branch inventory / click consequences still apply on every passing branch.

### DEF_AND (all branches)

Same `.stages` + `.when` model; the rule is active only if **every** `.when()` branch passes.

```js
AnotherStagesEvents.restrictions(event => {
  event.items.restrict()
    .id('pack:def_and_demo')
    .logicDefAnd()
    .stages([
      { stage_type: 'player', stage: 'bronze_age', is: false }, // 0 — lock while missing
      { stage_type: 'world', stage: 'raid_week', is: true },    // 1 — lock while present
    ])
    .when([0], branch => branch
      .items(['minecraft:diamond_sword'])
      .consequenceBlockDrop()
    )
    .when([1], branch => branch
      .items(['minecraft:nether_star'])
      .caseRightClick()
      .consequenceBlock()
    )
})
```

Here both branches must match their stage indices before the rule as a whole is considered active (tooltips / viewer / pickup gates). Consequences of each passing branch still apply individually.

`DEF_OR` / `DEF_AND` / `.when()` exist on **stage items only** (not recipes / blocks / guis). JSON Stage Actions use a different DEF model — see [Stage-Actions](Stage-Actions).

### Verb ↔ JSON

| Kube | JSON | Default | What it does |
|------|------|---------|--------------|
| `.priority(n)` | `priority` | `0` | When several stage-active rules match the same item, **higher wins** for exclusive presentation (viewer / hidden name). Tie → load order. Some cases/consequences may still stack. Full flow → [Overlapping-Restrictions](Overlapping-Restrictions). |
| `.caseRightClick()` | `cases` / `other_case`: `right_click` | (absent) | Cancel right-click / use-item **client+server** when rule applies |
| `.caseLeftClick()` | `left_click` | (absent) | Cancel left-click / attack **client+server** when rule applies (client also cancels attack key before dig prediction) |
| `.caseMainHand()` | `main_hand` | (absent) | Apply `consequence` when item is in main hand |
| `.caseOffHand()` | `off_hand` | (absent) | Apply `consequence` when item is in off hand |
| `.caseInventory()` / `.caseInventory(X)` | `inventory` + `inventory_ticks` | ticks `30` | Adds inventory case; apply `consequence` to **player** inv (items+armor+offhand). `X` omitted or `&lt; 1` → 30 |
| `.caseAll()` / `.caseAll(X)` | four click/hand + `inventory` | ticks `30` | All interaction cases **including** inventory; sets `inventory_ticks` like `.caseInventory(X)`. Does **not** add `case_armor` or `case_curio`. |
| `.caseArmor()` | `cases` / `other_case`: `case_armor` | (absent) | Throttled sweep of the 4 armor slots; applies `consequence` (and `bundle_pickup` redirect when that rule resolves true) |
| `.caseCurio()` | `cases` / `other_case`: `case_curio` | (absent) | Throttled sweep of **all** Curios slots; silent no-op when Curios is absent |
| `.cases([...])` / `.cases('…')` | `cases: [...]` | `[]` | Array or string; merges into the same case list (`other_case` still accepted in JSON) |
| `.canPickup(bool)` | `can_pickup` | `true` | If `false`, blocks picking up matching ItemEntities while the rule is active |
| `.blockMagnets(bool)` | `block_magnets` | `false` | If `true`, magnet-style attraction (vacuum / pull / teleport) of matching ItemEntities is denied while the rule is active — see [`block_magnets` detail](#block_magnets-detail) and [Magnet gating](#magnet-gating-supported-mods) |
| `.bundlePickup(bool)` | `bundle_pickup` | dynamic: `true` if `can_pickup: false`, else `false` | When true and a Stage Bundle is equipped, blocked pickups and `drop`/`delete` sweeps park the item in the bundle |
| `.pickupMessage(true/false/String/Text)` | `pickup_message` | `""` (silent) | Action-bar when pickup denied; `true` = default lang key |
| `.consequenceDrop()` | `consequence: "drop"` | `drop` | Drop / remove stack (hand/inventory/container) |
| `.consequenceDelete()` | `delete` | — | Delete stack |
| `.consequenceBlock()` | `block` | — | Cancel click/use only; alone does **not** eject inventory; no attribute hacks |
| `.consequenceBlockDrop()` | `block_drop` | — | Block use + drop outside container |
| `.consequenceBlockDelete()` | `block_delete` | — | Block use + delete outside container |
| `.consequences([...])` / `.consequences('…')` | `consequence` (string) | last wins | Array or string; runtime keeps **one** consequence (last non-blank). JSON is always a single string |
| `.viewerOverlay()` | `recipe_viewer: "overlay"` | `overlay` | Lock badge on item (GUI + JEI list); no dark tint |
| `.viewerHardcore()` | `hardcore` | — | Replace model with flat hardcore lock |
| `.viewerHide()` | `hide` | — | Remove from JEI ingredients while rule applies |
| `.hideItemName(true)` | `hide_item_name: true` | `true` | Unfamiliar / custom name |
| `.hideItemName(false)` / `.showRealName()` | `false` | — | Real name + lock chars |
| `.hiddenItemName(...)` | `hidden_item_name` | `""` | Custom hidden name |
| `.logicAnd()` | `stages_logic: "AND"` | `AND` | All stages must match |
| `.logicOr()` / `.logicDefOr()` / `.logicDefAnd()` | `OR` / `DEF_OR` / `DEF_AND` | — | See Logic |

Multiple case verbs = union (same as a JSON list). Legacy JSON key `other_case` still loads; Kube short verbs (`.rightClick()`, `.block()`, …) are **removed**.

### Tooltips / feedback text (Kube + JSON)

Feedback and tooltip strings are always either:

- a **lang key** (traducibile) — dotted, no spaces → `Component.translatable`, or
- a **literal string** (non traducibile) — shown as-is.

Prefer Kube `Text.translate` / `Text.of` for full formatting (colors, style). JSON stays string-only with the same lang-key vs literal heuristic.

```js
.tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
.tooltip(Text.of('Requires bronze age'))
.hideDefaultTooltips(false)
```

Optional `.tooltips(['lang.key', 'literal'])` mirrors datapack string arrays.

### Arrays

Wherever JSON has an array, the builder takes an array: `.stages([...])`, `.items([...])`, `.exclude([...])`, `.containers([...])`, `.tooltips([...])`.

---

## 2. Datapack (JSON)

### Types (all accepted)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_item` | Canonical (new packs) |
| `iska_utils:stage_item` | Legacy |
| `iska_lib:stage_item` | Legacy |

**Path:** any `data/<namespace>/load/**/*.json` with a matching `type` (recommended `another_stages_items/` or legacy `iska_utils_stage_items/` — conventions only).

### Example

```json
{
  "type": "another_stages:stage_item",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "containers_whitelist": false,
      "containers_list": [],
      "cases": ["all", "inventory"],
      "inventory_ticks": 30,
      "can_pickup": false,
      "block_magnets": false,
      "pickup_message": "message.another_stages.item_pickup_blocked",
      "items": ["minecraft:diamond_sword", "#c:tools", "@ae2"],
      "exclude": ["minecraft:wooden_sword"],
      "consequence": "block_drop",
      "tooltips": [
        "another_stages.tooltip.locked_bronze",
        "Requires bronze age"
      ],
      "hide_default_tooltips": false,
      "hide_item_name": true,
      "hidden_item_name": "",
      "recipe_viewer": "overlay"
    }
  ]
}
```

(`other_case` alone still works; if both `cases` and `other_case` are present they are **merged**.)

### Optional fields

- `tooltips` — string array: each entry is a **lang key** (dotted, no spaces → translated) **or** a **literal** (not translated). Kube `.tooltip(Text…)` preferred for formatting.
- `hide_default_tooltips` — clear default tooltip lines before appending custom ones.
- `hide_item_name` — default `true`. When the item stays visible (`overlay` / `hardcore`), replace the display name. Set `false` to keep the real name with lock characters.
- `hidden_item_name` — optional custom name when hiding (**lang key** or **literal**, same rules). Empty = red **Unfamiliar Item**. Kube: `.hiddenItemName(Text…)` takes priority.
- `recipe_viewer` — `overlay` (default), `hardcore`, or `hide` (no aliases).
- `cases` / `other_case: ["all"]` — expands to right/left click + main/off hand (**not** `inventory`, **not** `case_armor`, **not** `case_curio`). `case_armor` / `case_curio` listed alongside `all` are preserved.
- `can_pickup` / `block_magnets` / `pickup_message` / `inventory_ticks` / `bundle_pickup` — see field references below.
- Curios bundle + curio stage runtime: [Stage-Curios](Stage-Curios).

### `can_pickup` (detail)

| | |
|--|--|
| **What it does** | While the rule is active for that item: if `false`, `ItemEntityPickupEvent` is denied — the player cannot pick the item up from the world. |
| **Default** | `true` (omit = legacy behavior, pickup allowed). |
| **Accepted values** | boolean. |
| **How it combines** | Independent of `cases` / containers. If **any** active rule for the item has `can_pickup: false`, pickup is blocked. |
| **Side effects** | Server-only. Does not drop or delete stacks already in inventory (use `cases: ["inventory"]` for that). |
| **What it does *not* do** | Does not hide JEI, change models, or eject from chests. Does not affect hopper/machine insertion. When `bundle_pickup` resolves true and a Stage Bundle is equipped, the denied pickup **parks** the stack in the bundle instead of leaving it on the ground. |

### `block_magnets` (detail)

| | |
|--|--|
| **What it does** | While the rule is active for that item: if `true`, magnet-style attraction is denied — magnet items / effects / spells must **not** attract, pull, vacuum or teleport matching ItemEntities toward the holder player. The item simply stays in the world where it was dropped. Vanilla walk-over pickup is **not** affected here (that is `can_pickup`), but it stays blocked by `can_pickup: false` anyway when the magnet cannot move the item closer. |
| **Default** | `false` (omit = magnets behave vanilla). |
| **Accepted values** | boolean. JSON `block_magnets`; Kube `.blockMagnets(true)` / `.blockMagnets(false)`. |
| **How it combines** | Per-rule, evaluated like `can_pickup`: if **any** active rule for the item has `block_magnets: true`, attraction is denied. Independent of `can_pickup` (a rule may block magnets only, pickup only, or both). Independent of `cases` / containers / consequences. |
| **Side effects** | Server-side only, silent (no action-bar feedback — attraction happens passively). Only affects the **attracted ItemEntity** in the world; it does not scan inventories. Each supported mod is gated at its own scan/claim point via compat mixins (see [Magnet gating](#magnet-gating-supported-mods)); each mixin applies only when its mod is installed. |
| **What it does *not* do** | Does **not** gate the magnet *item itself* (crafting/use of the magnet is a normal `stage_item` rule on the magnet id). Does **not** stop magnets from moving items that are **not** stage-locked. Does **not** block machine/hopper suction (Create funnels, AE2 annihilation planes etc. — those are recipe/block systems). Does **not** prevent *dropping* the locked item or picking it up by hand (still governed by `can_pickup`). No JEI/tooltip/model impact. |

### Magnet gating (supported mods)

`block_magnets: true` is enforced per mod via compat mixins. Vanilla pickup stays governed by `can_pickup`.

**Availability per mod version:** supported on **26.1.2** for Simple Magnets 1.1.13+ (`neoforge-mc26.1`), Sophisticated Backpacks / Storage (Sophisticated Core 1.5.34+ for 26.1.2), Ender IO 9.0.8-alpha+ (26.1 builds), Artifacts 15.1.3+ (NeoForge 26.1 line), AdvancedAE (26.1.2 build). **1.21.1 only** (no 26.1.2 build exists): Draconic Evolution, Ars Elemental. The flag itself works on both versions; unsupported mods simply have no gate hook there.

| Mod (id) | Available on | How | Coverage |
|----------|--------------|-----|----------|
| Simple Magnets (`simplemagnets`) | 1.21.1, 26.1.2 | Cancels `MagnetItem.claim` for blocked ItemEntities | Basic + advanced magnet item attraction (claim → teleport-to-player) |
| Sophisticated Backpacks / Storage (`sophisticatedcore`) | 1.21.1, 26.1.2 | Cancels `MagnetUpgradeWrapper.tryToInsertItem` | Magnet upgrade direct-to-storage insertion (bypasses the vanilla pickup event) |
| Ender IO (`enderio`) | 1.21.1, 26.1.2 | Filters blocked ItemEntities from the `ElectromagnetItem.onTickWhenActive` scan | Electromagnet attraction/orbit |
| Draconic Evolution (`draconicevolution`) | 1.21.1 only | Filters the `Magnet.updateMagnet` entity scans | Draconic magnet item (wide scan + 5-block follow-up + teleport under player) |
| Artifacts (`artifacts`) | 1.21.1, 26.1.2 | Filters the `MagnetismMobEffect.applyEffectTick` scan | Universal Attraction Charm and the magnetism mob effect |
| AdvancedAE (`advanced_ae`) | 1.21.1, 26.1.2 | `MagnetHelpers.validEntities` returns `false` for blocked items | Quantum Armor magnet upgrade card |
| Ars Elemental (`ars_elemental`) | 1.21.1 only | Filters the `EntityMagnetSpell.tick` scan for the spell owner | Linger Magnet spell (attraction toward the spell emitter) |

Create addons were audited for item magnets on 1.21.1 (Create core, TFMG, CBC, Diesel Generators, Enchantment Industry, Central Kitchen, New Age, Dragons Plus, Crafts & Additions, plus a sweep of the most-downloaded addons): none add player-side item attraction — vanilla Create `MagnetBlock` (pulley) is visual only. On 26.1.2 Create exists only as a Fabric-family port, so no NeoForge Create hook applies. Support for new magnet mods can be added in future versions.


### `pickup_message` (detail)

| | |
|--|--|
| **What it does** | When pickup is denied (`can_pickup: false`), shows this text on the action bar (if non-blank). |
| **Default** | `""` = **silent**. |
| **Accepted values** | Lang key (dotted, no spaces) or literal string. Kube: `true` → `message.another_stages.item_pickup_blocked`; `false` → silent; `String` / `Text`. |
| **How it combines** | Uses the **first** active blocking rule that has a non-blank message (Component wins over string). Independent of consequence messages. |
| **Side effects** | Server action-bar only on denied pickup attempts. |
| **What it does *not* do** | Does not itself block pickup (needs `can_pickup: false`). Does not chat-log. |

### `inventory_ticks` (detail)

| | |
|--|--|
| **What it does** | Server-tick interval for this rule’s `inventory` case scan. |
| **Default** | `30`. Omit or value `&lt; 1` → `30`. |
| **Accepted values** | positive int (normalized). |
| **How it combines** | Per-rule: scan runs when `player.tickCount % inventory_ticks == 0`. DEF branches with `inventory` use the **parent** rule’s interval. |
| **Side effects** | Only matters if `inventory` is in `cases` / `other_case`. |
| **What it does *not* do** | Does not change container-open scanning. Does not add the `inventory` case by itself. |

### `cases` / `other_case` (detail)

| | |
|--|--|
| **What it does** | Lists contexts where `consequence` (and click cancel) apply beyond container-open filtering. |
| **Default** | `[]` (no click/hand/inventory case; containers still use `containers_*` on open). |
| **Accepted values** | `right_click`, `left_click`, `main_hand`, `off_hand`, `inventory`, `case_armor`, `case_curio`, `all`. JSON key **`cases`** (preferred) or legacy **`other_case`**; both → merge. Kube: `.caseRightClick()` … / `.caseArmor()` / `.caseCurio()` or `.cases([...])` / `.cases('…')`. |
| **How it combines** | Union of listed cases. `all` → four click/hand cases only; keep `inventory` / `case_armor` / `case_curio` if listed with `all`. Kube `.caseAll(X)` = four + `inventory` + `inventory_ticks` and does **not** add armor/curio cases — call `.caseArmor()` / `.caseCurio()` separately (or after `.caseAll()`, because `.caseAll()` clears the case list). DEF `if[]` branches may set their own case lists. Armor/curio sweeps use the **parent** rule’s `inventory_ticks`. |
| **Side effects** | `right_click` / `left_click`: cancel interact / use-item / attack **on client and server**. Client also cancels `InteractionKeyMappingTriggered` (attack=0 / use=1) so dig hold and use prediction never start — `LeftClickBlock` alone is too late for survival hold dig. `inventory`: every `inventory_ticks` server ticks scans **player** inventory only (items+armor+offhand on 1.21.1; player item slots on 26.1.2) and applies `consequence` (drop/delete/…). `case_armor` / `case_curio`: same throttle, dedicated slot lists. No open GUI required. When the matching rule’s `bundle_pickup` is true and a Stage Bundle is equipped, `drop`/`delete` park the stack in the bundle instead of ejecting it. |
| **What it does *not* do** | `inventory` does **not** scan open chests/TE menus (that remains `containers_*`). JSON `all` does **not** imply `inventory`, `case_armor`, or `case_curio`. `consequence: "block"` alone does not eject inventory/armor/curio stacks and does not change attack attributes. Empty hand is never gated by click cases. `case_curio` does **not** grant stages — that is the [curio stage runtime](Stage-Curios). |

### `bundle_pickup` (detail)

| | |
|--|--|
| **What it does** | When the rule is active for that item **and** the player wears `another_stages:stage_bundle` **and** config `items.bundle` is true: a blocked pickup (`can_pickup: false`) and `drop`/`delete` consequences from `inventory` / `case_armor` / `case_curio` park the stack inside the bundle instead of leaving it on the ground / destroying it. |
| **Default** | **Dynamic:** `true` when the same rule has `can_pickup: false`; `false` otherwise. An explicit JSON/`bundlePickup` value always wins. |
| **Accepted values** | boolean. JSON `bundle_pickup`; Kube `.bundlePickup(true)` / `.bundlePickup(false)`. There is no zero-arg form. |
| **How it combines** | Per-rule. Independent of `can_pickup` in the sense that you can force redirect on a pickup-allowed rule that only sweeps inventory. Requires an equipped bundle; if the bundle is missing or `items.bundle` is false, the standard cancel/drop/delete path runs. Storage is unbounded — there is no “bundle full” fallback except when the bundle is absent. |
| **Side effects** | Server-only. Redirected stacks never enter the player inventory. Action-bar `message.another_stages.bundle_redirect`. Right-click on the bundle later releases items that are no longer locked **and** whose active rules do not have `bundle_pickup: true` (anti-loop). |
| **What it does *not* do** | Does not change `can_pickup`, JEI, tooltips, or models. Does not affect `consequence: "block"` (cancel-only does not move items). Does not auto-release. Does not scan the bundle’s internal storage during sweeps. Bundle details: [Stage-Curios](Stage-Curios). |

### `case_armor` (detail)

| | |
|--|--|
| **What it does** | Throttled server sweep of the **4 armor slots** (HEAD/CHEST/LEGS/FEET). Matching stacks receive the rule’s `consequence` (`drop`/`delete`; `block` does not eject). |
| **Default** | Off. Explicit opt-in. |
| **Accepted values** | case key `case_armor` in `cases` / `other_case`; Kube `.caseArmor()`. |
| **How it combines** | Same throttle as `inventory` (`inventory_ticks`, default 30, parent interval on DEF branches). May be listed together with other cases. If the rule’s `bundle_pickup` is true and a bundle is equipped, the stack parks in the bundle. |
| **Side effects** | Server-only. Standard drop/delete action-bar messages, or the bundle-redirect message. |
| **What it does *not* do** | JSON/`cases: ["all"]` and Kube `.caseAll()` do **not** include it. Does not scan the normal inventory (`inventory`) or Curios (`case_curio`). Does not grant stages. |

### `case_curio` (detail)

| | |
|--|--|
| **What it does** | Throttled server sweep of **every Curios slot**. Matching stacks receive the rule’s `consequence`. The Stage Bundle item itself is never ejected by this sweep. |
| **Default** | Off. Explicit opt-in. |
| **Accepted values** | case key `case_curio` in `cases` / `other_case`; Kube `.caseCurio()`. |
| **How it combines** | Same throttle as `inventory`. Combinable with curio stage runtime on the same item id (runtime grants stages; this case removes blocked stacks). `bundle_pickup` redirect works like armor/inventory. |
| **Side effects** | Server-only. **Silent no-op when Curios is not installed** (no error). |
| **What it does *not* do** | JSON/`cases: ["all"]` and Kube `.caseAll()` do **not** include it. Does not scan armor or the player inventory. Does not prevent *equipping*. Does not grant/revoke stages — see [Stage-Curios](Stage-Curios). |

### `consequence` (detail)

| | |
|--|--|
| **What it does** | Action when a matching case fires: drop/delete stack, or cancel click/use (`block` / `block_*`). |
| **Default** | `drop` |
| **Accepted values** | `drop`, `delete`, `block`, `block_drop`, `block_delete`. JSON string. Kube: `.consequenceBlock()` … or `.consequences('block')` / `.consequences(['block'])` (last non-blank wins). |
| **How it combines** | One consequence per rule (or per DEF `if` branch). With `right_click`/`left_click`, any non-null consequence gates cancel; `block` is cancel-only. |
| **Side effects** | Server action-bar message on click cancel. Hand/inventory cases may eject stacks for drop/delete variants. |
| **What it does *not* do** | Does **not** mutate player attack damage or send fake block updates. Does **not** turn JSON into an array. |

### Recipe viewer (JEI)

| Value | Behavior |
|-------|----------|
| `overlay` (default) | Item stays visible + lock badge (`textures/stage_locking/stage_locked.png`, scaled into 16×16) in inventory GUI **and** JEI ingredient list (no darkening tint) + locked tooltip |
| `hardcore` | Real item model is never shown: replaced by the flat 2D lock (`textures/item/stage_locked_hardcore.png`) in GUI, hand, item frames, pedestals. Jade treats it as the generic hardcore item. |
| `hide` | Removed from JEI ingredient list while the rule applies |

After a stage grant or loss, JEI hide/unhide runs on the **next client tick**. The final hidden set is the same as before; a 20-tick poll remains as a fallback if a tick is missed.

**Display name** (when `overlay` / `hardcore` and `hide_item_name` is true):

- Custom `hidden_item_name` / `.hiddenItemName(...)` if set
- Else red **Unfamiliar Item**

### Generic hardcore item

Registered item `another_stages:stage_locked_hardcore` (internal presentation). It is **always** removed from JEI / EMI / REI ingredient lists (even with no stage rules). Packdevs should not give it to players as a real reward.

### Jade (optional)

With Jade installed, looking at a staged **item entity**:

- `overlay` + `hide_item_name` → Unfamiliar / custom hidden name (no real id/mod)
- `hardcore` → icon/name of `stage_locked_hardcore` / Unfamiliar

Custom `tooltips` / component tooltips replace the default “locked until stage …” line. Stages sync to the client for overlays/hide. Full EMI/REI stage_item hide (beyond the hardcore placeholder) is not wired yet.

### Logic

Two `DEF_*` meanings exist in this family of mods. **Stage Items use branch combination** (this page). Per-`if` index evaluation is [Stage Actions](Stage-Actions) (first matching branch) and Utils [Command Items](#/iskandert-utilities/Command-Items) / [Command Macros](#/iskandert-utilities/Command-Macros) / [Suspicious Delivery](#/iskandert-utilities/Suspicious-Delivery#mod-and-stage-gates-3500000) (every passing `if` in `do[]`).

| `stages_logic` | Rule is active when | Indices inside one `if[]` / `.when()` branch |
|----------------|---------------------|-----------------------------------------------|
| `AND` (default) | All `stages[]` match | — (no `if[]`) |
| `OR` | Any `stages[]` entry matches | — |
| `DEF_OR` | Any `if[]` branch passes | Always AND |
| `DEF_AND` | Every `if[]` branch passes | Always AND |

| | |
|--|--|
| Empty `if[]` | Rule is not active |
| Per-branch consequences | Inventory / click consequences of **every passing branch** still apply, including under `DEF_AND` (the all-branches gate decides whether the rule itself is active for tooltips, viewer, pickup, etc.) |
| Client | Overlays, tooltips, and click-cancel preview treat `DEF_*` as **AND over all `stages[]`**, not as `if[]` branches. Server evaluates branches. DEF click-cancel is server-only |
| Kube | `.logicDefOr()` / `.logicDefAnd()` / `.when()` exist **only** on items |

### Items / exclude

Each entry: item id, `#tag`, `@modid`, or `regex:<javaPattern>` (`Pattern.find()` on full item id; invalid pattern = no hit).

### Consequences

`drop`, `delete`, `block`, `block_drop`, `block_delete`.

### DEF_OR example

```json
{
  "type": "another_stages:stage_item",
  "restrictions": [
    {
      "stages_logic": "DEF_OR",
      "stages": [
        { "stage_type": "player", "stage": "example_stage", "is": false },
        { "stage_type": "world", "stage": "example_world_stage", "is": false },
        { "stage_type": "player", "stage": "admin", "is": true }
      ],
      "if": [
        {
          "conditions": [0],
          "containers_whitelist": true,
          "containers_list": ["net.namespace.inventory.container.ExampleCraftingContainer"],
          "items": ["minecraft:diamond_sword"],
          "consequence": "drop"
        },
        {
          "conditions": [1],
          "containers_list": ["net.namespace.inventory.container.ExampleChestContainer"],
          "other_case": ["right_click", "left_click"],
          "items": ["minecraft:nether_star"],
          "consequence": "block_delete"
        }
      ]
    }
  ]
}
```

---

## 3. Stage bindings (query + mutate)

Prefer managers (§1) for pack **gating** (including `.logic*` / `.when` — still valid). For **script** logic use classic JS (`if` / `else` / `for` / `while` / …) with the `AnotherStages` binding from any **server** Kube event.

These call **IskaLib `StageRegistry` only**. They are **not** KubeJS’s built-in stage system — do not mix the two.

**Full method catalog + examples in every context (login, item, block, tick, `stageChanged`, …):** **[Kube-Stage-API](Kube-Stage-API)**. Queries/mutators work in **any** `server_scripts` handler that has a `player`/`level` — not only stage events.

```js
// usable anywhere you have player — e.g. ItemEvents, PlayerEvents, …
if (AnotherStages.playerHasStage(player, 'bronze_age')) { /* … */ }
else { AnotherStages.addPlayerStage(player, 'bronze_age') }

for (const id of ['a', 'b']) {
  if (!AnotherStages.playerHasStage(player, id)) {
    AnotherStages.addPlayerStage(player, id, true) // hideLog
  }
}
```

Summary: query (`playerHasStage` / `teamHasStage` / `worldHasStage` / `*Matching`), mutate (`add*` / `remove*` / `set*` for player/world/team/named team), `registerStage` / `registerStages`. Per-method `if` examples → [Kube-Stage-API](Kube-Stage-API). `hideLog=true` skips the Library INFO line; hooks still run. Client-side / invalid args → `false`. Commands `/iska_lib_stage …` / `/another_stages …` remain valid. Manual JSON actions: `/another_stages call_action …`.

---

## Reload

- `/iska_lib_dev reload` — Utils quick reload **and** AS stage JSON + Kube soft-reload
- `/iska_lib_stage reload` or `/another_stages reload` — datapack restrictions
- `/reload` — full datapack reload  
- `/kubejs reload server-scripts` — all KubeJS stage rules

See also [Stage-Curios](Stage-Curios) for the Stage Bundle and curio stage runtime.
