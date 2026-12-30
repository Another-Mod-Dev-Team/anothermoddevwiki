# Stage Curios (bundle + curio stage runtime)

| [Stage Bundle](#1-stage-bundle) | [Curio stage runtime](#2-curio-stage-runtime) | [JSON](#3-datapack-json) |
| --- | --- | --- |

[← Home](Home) · [Stage-Items](Stage-Items)

Curios integration of Another Stages, two independent systems:

1. **Stage Bundle** — a curio item (`another_stages:stage_bundle`) that collects stage-locked items instead of letting them drop/vanish. No GUI, no slot limit, right-click to release unlocked items.
2. **Curio stage runtime** — grants/revokes **player** stages while any item-id is equipped in a Curios slot (rules attach to the item id, not to a dedicated AS item).

Both require **Curios** to be installed. Without Curios everything is a silent no-op.

Requires **Another Stages + Iskandert Library** (stages live in Library's `StageRegistry`). Supported on NeoForge **26.1.2** and **1.21.1**.

| Feature | Since |
|---------|--------|
| `stage_bundle` item (any Curios slot, unbounded storage) | Another Stages (Curios integration) |
| `bundle_pickup` on `stage_item` rules | Another Stages (Curios integration) |
| `case_armor` / `case_curio` on `stage_item` rules | Another Stages (Curios integration) |
| `another_stages:curio_runtime` JSON type | Another Stages (Curios integration) |
| Kube `event.curioRuntime(...)` manager | Another Stages (Curios integration) |
| `bundle_has_releasable` client model property (overlay) | Another Stages (Curios integration) |
| Releasable overlay **inventory GUI only** | Another Stages (Curios integration) |

---

## 1. Stage Bundle

`another_stages:stage_bundle` is a **curio item** equippable in **any** Curios slot (tag `curios:any`). It is an internal storage for items your stages would otherwise drop or delete.

### Behavior

- **No GUI, no slot limit.** Storage is an unbounded internal list serialized on the item (`bundle_content` data component). Stacks merge first, new stacks are appended as needed.
- **Collects locked items automatically** when a `stage_item` rule with **`bundle_pickup`** active would drop/delete them (see below): the item parks inside the bundle instead.
- **Right-click release:** using the bundle scans its content. Every item that is **no longer stage-blocked** for that player is moved back to the inventory (dropped at the player's feet when the inventory is full). Items still locked stay inside.
- **Overlay texture:** inventory GUI only. Details in the table below.
- The bundle itself is exempt from `stage_item` inventory sweeps (holding locked items is its purpose) and is never ejected by `case_curio`.
- **Creative tab:** `another_stages:stage_bundle` is listed in the Another Stages creative tab (`itemGroup.another_stages`). The hardcore placeholder is **not** in that tab.
- **Recipe viewers:** the bundle is **always visible** in JEI / EMI / REI. There is **no** config flag that hides it. Config `items.bundle` only turns redirect/release on or off; it does **not** remove the item from the creative tab or recipe viewers. JEI also refuses to hide `another_stages:stage_bundle` even if a pack `stage_item` rule uses `recipe_viewer: hide` on that id.

### `bundle_has_releasable` overlay

Client-only model swap. Not a datapack / Kube field.

| | |
|--|--|
| **What it does** | When the bundle stack is drawn in **inventory GUI** and at least one stored item is releasable for the local player, the item model swaps to `stage_bundle_full` (adds `layer1` = `textures/item/stage_bundle_overlay.png`) so the player sees "there is something to take back". Driven by client property `another_stages:bundle_has_releasable`. On **26.1.2** `assets/another_stages/items/stage_bundle.json` uses `"type": "minecraft:condition"`. On **1.21.1** the same swap is a model `overrides` entry with predicate `another_stages:bundle_has_releasable`. |
| **Default** | Overlay off. The property is `false` / `0.0` unless every check below passes. There is no packdev toggle. |
| **Accepted values** | Internal boolean / `0.0`–`1.0` predicate. True only when **all** of: render context is inventory GUI (`ItemDisplayContext.GUI`); a `Player` entity is present; the stack is a Stage Bundle; `hasReleasableItems` finds at least one stored stack that is no longer stage-blocked. Inventory GUI includes container screens (player inventory, chests, creative tabs, Curios inventory slots) and the HUD hotbar / offhand icons, because those draws use the same GUI item path. |
| **How it combines** | Overlay is **AND**: GUI context **and** local player **and** releasable content. Empty bundle, all stored items still locked, missing player, or any non-GUI context → plain `stage_bundle` model. Config `items.bundle` does not change the overlay draw. |
| **Side effects** | Client model only. Does not release items, change storage, or run on the server. On 1.21.1 the GUI flag is set around `GuiGraphics.renderItem` / `ItemRenderer.renderStatic(GUI)` because item properties have no display context and `getModel` evaluates overrides before render. |
| **What it does *not* do** | Does **not** show the overlay in the **hand** (first / third person), on the **ground**, in **item frames** / shelves / `FIXED`, on a **worn Curios** body render, or in **JEI / EMI / REI** (`fakeItem` draws with a null owner). Does not tint the item. Does not appear when nothing inside can be released. |

### `bundle_pickup` (on `stage_item` rules)

| | |
|--|--|
| **What it does** | When the rule is active for an item and the player wears a Stage Bundle, blocked **pickups** (`can_pickup: false`) and `drop`/`delete` consequences park the item inside the bundle instead of ejecting/destroying it. |
| **Default** | **Dynamic:** `true` when the same rule has `can_pickup: false`; `false` otherwise. An explicit value always wins. |
| **Accepted values** | boolean. JSON `bundle_pickup`; Kube `.bundlePickup(true)` / `.bundlePickup(false)`. |
| **How it combines** | Per-rule. Requires `another_stages:stage_bundle` equipped in a Curios slot and the bundle config enabled. `can_pickup: false` + default → pickups redirect into the bundle. Storage is unbounded; if the player has no equipped bundle (or `items.bundle` is false) the standard blocked behavior runs (pickup denied / item dropped). |
| **Side effects** | Server-only. Redirected items never reach the player inventory; an action-bar line (`message.another_stages.bundle_redirect`) confirms the parking. |
| **What it does *not* do** | Does not release items back automatically (that is the right-click). Does not change `recipe_viewer`, tooltips, or JEI. Does not affect `consequence: "block"` (cancel-only does not move items). |

### `case_armor` (on `stage_item` rules)

| | |
|--|--|
| **What it does** | Throttled sweep of the **4 armor slots** (HEAD/CHEST/LEGS/FEET): applies the rule's `consequence` (drop/delete, with `bundle_pickup` redirect) to matching worn armor. |
| **Default** | Not applied. **Explicit opt-in** — `cases: ["all"]` does **not** include it. |
| **Accepted values** | case key `case_armor` in `cases` / `other_case`; Kube `.caseArmor()`. |
| **How it combines** | Runs on the same throttled server tick as the `inventory` case (interval = `inventory_ticks` of the rule, default 30). DEF `if` branches may list it too. |
| **Side effects** | Server-only; standard consequence feedback messages apply. |
| **What it does *not* do** | Does not touch the player's normal inventory (use `inventory` for that) and does not scan Curios slots (`case_curio`). |

### `case_curio` (on `stage_item` rules)

| | |
|--|--|
| **What it does** | Throttled sweep of **all Curios slots**: applies the rule's `consequence` (drop/delete, with `bundle_pickup` redirect) to matching equipped curios. |
| **Default** | Not applied. **Explicit opt-in** — `cases: ["all"]` does **not** include it. |
| **Accepted values** | case key `case_curio` in `cases` / `other_case`; Kube `.caseCurio()`. |
| **How it combines** | Same throttle as `inventory`. The Stage Bundle itself is never ejected by this sweep. DEF `if` branches may list it too. |
| **Side effects** | Server-only; silent no-op when Curios is absent. |
| **What it does *not* do** | Does not touch armor (`case_armor`) or the player inventory. Does not prevent *equipping* — use `case_curio` consequences for removal-after-equip. |

KubeJS example:

```js
AnotherStagesEvents.restrictions(event => {
  event.items.restrict()
    .stages([{ stage_type: 'player', stage: 'bronze_age', is: false }])
    .items(['minecraft:iron_sword', '#forge:ingots/iron'])
    .canPickup(false)          // blocked pickups park in the bundle (dynamic default)
    // .bundlePickup(true)     // explicit override (3-state in the Stage Generator)
    .caseInventory(30)         // sweep the player inventory
    .caseArmor()               // sweep armor slots (opt-in)
    .caseCurio()               // sweep Curios slots (opt-in)
    .consequenceBlockDrop()
})
```

JSON example:

```json
{
  "type": "another_stages:stage_item",
  "restrictions": [
    {
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "items": ["minecraft:iron_sword", "#forge:ingots/iron"],
      "can_pickup": false,
      "bundle_pickup": true,
      "cases": ["inventory", "case_armor", "case_curio"],
      "inventory_ticks": 30,
      "consequence": "block_drop"
    }
  ]
}
```

---

## 2. Curio stage runtime

Generic stage-granting curios: rules attach **directly to an item id**. Any item that a packdev (or another mod/addon) declares as a Curio can grant stages while worn — Another Stages ships **no dedicated ring item**.

> **This system reacts to equipped item ids. It does not block items from Curios slots.** Blocking / ejecting worn curios is `case_curio` on [Stage-Items](Stage-Items). The two systems can apply to the same item id.

> **No validation by design.** AS does **not** check that `target` is actually a registered Curio. If the scripter never made the item a Curio (KubeJS / ContentTweaker / another mod), the rule simply never triggers — that is the script author's problem, not AS's. The runtime observes item ids showing up in Curios slots and applies the mapped actions.

### How it works

- Server-side reconcile loop (every 20 ticks) + login: for each equipped item id with a rule, the **`equip[]`** actions are re-checked. A grant or revoke that already matches the player is skipped. The Library is not called, `stageChanged` does not fire, and the client cache / JEI do not refresh.
- When a previously-applied id leaves all Curios slots, the **`unequip[]`** actions run once (tracked per player; cleared on logout). The same skip applies: revoking a stage the player does not have is a no-op.
- Only **player** stages are touched. Real mutations go through the Library `StageRegistry`, so `stageChanged` hooks run only when the stage actually changes.
- The 20-tick pass still scans Curios slots so a missed equip, dimension change, or login can restore a missing grant. It does not rewrite stages that are already correct.

### Actions

Each equip/unequip entry:

### `stage`

| | |
|--|--|
| **What it does** | Names the **player** stage the action grants or revokes. |
| **Default** | Required. Empty entries are skipped. |
| **Accepted values** | Stage id string (same ids as Library `/iska_lib_stage`). |
| **How it combines** | Same stage twice in one array: last write wins at apply time only insofar as later mutations run after earlier ones. Equip grant + unequip revoke of the same id is the usual pair. |
| **Side effects** | Mutations go through Library `StageRegistry`, so `stageChanged` hooks run. |
| **What it does *not* do** | Does not touch world or team stages. Does not register the stage. |

### `add`

| | |
|--|--|
| **What it does** | `true` grants the stage; `false` revokes it. |
| **Default** | `true` in `equip[]`; `false` in `unequip[]`. |
| **Accepted values** | boolean. |
| **How it combines** | Independent per array entry. Kube: `.equip(stage, add)` / `.unequip(stage, add)`; list form shares the flag. |
| **Side effects** | Same as any Library player-stage mutation. |
| **What it does *not* do** | Does not invert automatically unless you write the opposite `add` on the other list. |

### `log`

| | |
|--|--|
| **What it does** | When `true`, the Library INFO line for that mutation is emitted. |
| **Default** | **`false` always**, both equip and unequip. |
| **Accepted values** | boolean. JSON `log`; Kube third argument. |
| **How it combines** | Per entry. `log: true` maps to Library `hideLog=false`. |
| **Side effects** | When the stage actually changes, `stageChanged` hooks still run even if `log` is false. A no-op reconcile does not fire hooks. |
| **What it does *not* do** | Does not print a player chat/action-bar message. Does not change grant/revoke. |

### KubeJS

```js
AnotherStagesEvents.restrictions(event => {
  event.curioRuntime(curio => {
    curio.target('kubejs:ring_bronze')
      .equip('bronze_age')                     // add=true, log=false (defaults)
      .equip('mining_1', false)                // revoke on equip
      .unequip('bronze_age')                   // add=false, log=false (defaults)
      .unequip('mining_1', true, true)         // grant on unequip + log
  })
})
```

### `.target('<item-id>')`

| | |
|--|--|
| **What it does** | Starts a runtime rule bound to that existing item id. |
| **Default** | Required. Empty id is ignored on commit. |
| **Accepted values** | Namespaced item id (`namespace:path`). Vanilla, KubeJS, ContentTweaker, another mod. |
| **How it combines** | Re-registering the same id overwrites the Kube rule. Datapack JSON with the same id **wins** over Kube. |
| **Side effects** | Server-only. Observed when that id appears in a Curios slot (reconcile every 20 ticks + login). |
| **What it does *not* do** | Does not create the item. Does not validate Curio registration. No aliases (`define`, `worn`, `restrict`, …). |

### `.equip(stage|array, add = true, log = false)`

| | |
|--|--|
| **What it does** | Appends equip action(s) applied while the item is worn (and on the 20-tick reconcile when the requested state is not already true). |
| **Default** | `add=true`, `log=false`. |
| **Accepted values** | Stage string or array of strings; optional booleans `add` then `log`. |
| **How it combines** | Multiple `.equip` calls append. Array form shares the two flags. |
| **Side effects** | Same as JSON `equip[]`. |
| **What it does *not* do** | Does not run on unequip. Does not add tooltips. |

### `.unequip(stage|array, add = false, log = false)`

| | |
|--|--|
| **What it does** | Appends unequip action(s) applied once when the equipped count of that item id drops to 0. |
| **Default** | `add=false`, `log=false`. |
| **Accepted values** | Stage string or array; optional `add` then `log`. |
| **How it combines** | Multiple `.unequip` calls append. Two copies of the same item: unequip runs only when **both** leave. |
| **Side effects** | Per-player applied-id tracking; cleared on logout. |
| **What it does *not* do** | Does not run while the item stays equipped. |

> **Naming note:** this system is the **curio stage runtime**. It is **not** the item gating system: to *block* items from being worn/kept use [Stage-Items](Stage-Items) (`case_curio`). The JSON `type` is `another_stages:curio_runtime` (legacy scripts named it "stage ring" — that item no longer exists).

---

## 3. Datapack (JSON)

**Type:** `another_stages:curio_runtime` — loads from any `data/<ns>/load/**/*.json` with matching root `type` (recommended folder `another_stages_curios/`, conventions only). Re-registering the same `target` overwrites (last load wins; JSON wins over Kube for the same id).

```json
{
  "type": "another_stages:curio_runtime",
  "rules": [
    {
      "target": "kubejs:ring_bronze",
      "equip": [
        { "stage": "bronze_age", "add": true },
        { "stage": "mining_1", "add": false }
      ],
      "unequip": [
        { "stage": "bronze_age", "add": false },
        { "stage": "mining_1", "add": true, "log": true }
      ]
    }
  ]
}
```

### Field reference

### `target`

| | |
|--|--|
| **What it does** | Item id the rule attaches to. When that id is equipped in any Curios slot, `equip[]` / `unequip[]` apply. |
| **Default** | Required. |
| **Accepted values** | Namespaced item id string. |
| **How it combines** | Same `target` in a later file overwrites. JSON wins over Kube for the same id. Rules merge across namespaces only by exact id (last load wins). |
| **Side effects** | Open registry: any pack or addon may add rules. |
| **What it does *not* do** | Does not create the item. Does not require a dedicated AS ring item. |

### `equip[]`

| | |
|--|--|
| **What it does** | Actions applied while the item is equipped. The 20-tick reconcile re-checks them and mutates only when the player stage is not already in the requested state. |
| **Default** | `[]`. A rule with empty `equip` and empty `unequip` is dropped. |
| **Accepted values** | Array of `{stage, add, log}` objects. |
| **How it combines** | Re-check on the 20-tick pass: granting a stage the player already has, or revoking one they already lack, is a no-op (no `stageChanged`, no JEI refresh). |
| **Side effects** | Server-only. Requires config `items.ring` true and Curios installed. |
| **What it does *not* do** | Does not fire when the item sits in the player inventory. |

### `unequip[]`

| | |
|--|--|
| **What it does** | Actions applied once when the item id is no longer in any Curios slot. |
| **Default** | `[]`. |
| **Accepted values** | Array of `{stage, add, log}` objects. |
| **How it combines** | Tracking is per player + item id. Count must reach 0. |
| **Side effects** | Logout clears tracking (does not itself run unequip). |
| **What it does *not* do** | Does not run every tick while unequipped. |

`stage` / `add` / `log` on each entry: see the tables in §2.

### Config flags

| Flag | Default | What it does |
|------|---------|--------------|
| `items.bundle` | `true` | Master switch for Stage Bundle redirect + right-click release. `false` = inert item (`gameRestart`). Does **not** hide the item from the creative tab or JEI/EMI/REI — the bundle stays visible. There is no separate recipe-viewer hide flag for the bundle. |
| `items.ring` | `true` | Master switch for curio stage runtime. `false` = no stage mutations from equipped item ids. `gameRestart`. |

`bundle_pickup`, `case_armor`, `case_curio` are **`stage_item` fields** — full six-point reference on [Stage-Items](Stage-Items).

Put a pack item in a Curios slot with Curios config / slot tags (`curios.json` or the slot’s item tag). AS does not register pack items as curios.

Stage Generator editing of `bundle_pickup`, `case_armor` / `case_curio`, and runtime rows: [Stage-Generator](Stage-Generator).

---

## Reload

- `/iska_lib_stage reload` or `/another_stages reload` — reloads `curio_runtime` JSON together with the other stage restrictions. Reloads do **not** change the inventory-only overlay rule (client model).
- `/reload` — full datapack reload (also reloads curio runtime rules).
- `/kubejs reload server-scripts` — reloads `curioRuntime` Kube rules.

Stage changes from equip/unequip are immediate (no reload needed). A newly releasable bundle updates the inventory overlay on the next GUI item draw.
