# Stage Dimensions

| [KubeJS](#1-kubejs-preferred) | [JSON](#2-datapack-json) |
| --- | --- |

[← Home](Home) · [Overlapping restrictions](Overlapping-Restrictions) · [KubeJS ↑](#1-kubejs-preferred) · [Datapack ↓](#2-datapack-json)

Lock **dimension travel** by stage. A rule lists one or more dimension ids. When the rule's `stages` **apply** to the player, those dimensions are locked:

> **Advanced message:** the `message` field also accepts a **MessageSpec object** (`{"target": ..., "distance": ..., "color": "#RRGGBB", "in": "chat|action_bar|title", "text": "lang.key"}`) and the Kube `.message(...)` verb accepts an `IskaLib.message()` builder — **since AS 1.1.0.0.0** (Library 1.16.0.0.0+). Legacy string form is unchanged. Full schema: [Message-Spec](#/iskandert-utilities/Message-Spec).

1. Portal / `/tp` / other `EntityTravelToDimensionEvent` travel is **cancelled**. The player stays in the current dimension. Action-bar message.
2. If the player is already inside (command, mod, login, respawn, stage change), they are sent back using this order: remembered **origin** (if it exists, is not locked, and this is not a re-entry loop) at a pose from **5–30 seconds** before arrival; else the rule's optional **`fallback`** dimension at spawn / a safe stand; else `minecraft:overworld` spawn / safe stand.
3. Portal cancel does **not** use `fallback`. The player stays in the current dimension.

Spectators are skipped. Operators are **not** exempt. Config `mixins.dimension_travel` (default `true`) gates the whole travel path.

When several rules lock the same dimension, **any** active rule locks. The action-bar text comes from the highest `priority`; ties keep load order. See [Overlapping restrictions](Overlapping-Restrictions).

Stay timers and max visits are **not** JSON / restriction fields. They are KubeJS scripts on the runtime events in [section 1](#1-kubejs-preferred).

Dimension gating is **new in Another Stages** (Since **1.1.0.0.0**). Stage CRUD still comes from Library.

| Feature | Since |
|---------|--------|
| Datapack `another_stages:stage_dimension` | Another Stages 1.1.0.0.0 |
| KubeJS `event.dimensions` / legacy `AnotherStages.dimensions` | Another Stages 1.1.0.0.0 |
| Runtime `dimensionEntered` / `dimensionDenied` | Another Stages 1.1.0.0.0 |
| Portal cancel + 5–30s return + safe landing | Another Stages 1.1.0.0.0 |
| Optional JSON / Kube `fallback` + `AnotherStages.returnFromDimension` | Another Stages 1.1.0.0.0 |

---

## 1. KubeJS (preferred)

Prefer **`AnotherStagesEvents.restrictions`**. Legacy `AnotherStages.dimensions.restrict()…` still works.

Script queries/mutators (`AnotherStages.playerHasStage` / `addPlayerStage` / …) work in any `server_scripts` handler — full catalog: **[Kube-Stage-API](Kube-Stage-API)**.

```js
AnotherStagesEvents.restrictions(event => {
  event.dimensions.restrict()
    .id('pack:nether_gate') // optional
    .priority(0)
    .logicAnd()
    .stages([
      { stage_type: 'player', stage: 'nether_access', is: false }
    ])
    .dimensions(['minecraft:the_nether'])
    .fallback('minecraft:overworld') // optional; used only when origin is missing / locked / loop
    .message(true) // default lang key message.another_stages.dimension_locked
    // .message('message.another_stages.dimension_locked') // lang key (translated)
    // .message('The Nether is locked') // literal (not translated)
    // .message(Text.translate('pack.msg.nether_locked')) // formatted Text
})
```

Auto-id: `another_stages:kjs/dimension/<fingerprint>`.

`.logicDefAnd` / `.when` / `.claim` / `.visible` are **not** dimension verbs.

### Method reference

| Kube | JSON | Default | What it does |
|------|------|---------|----------------|
| `.id('…')` | `id` | auto `another_stages:kjs/dimension/…` | Silent catalog / merge id. |
| `.priority(n)` | `priority` | `0` | When several stage-active rules lock the same dimension, **higher wins** for the exclusive message **and** for that locking rule's `fallback`. Tie → load order. |
| `.logicAnd()` / `.logicOr()` | `stages_logic` | `AND` | How `stages` combine. `AND`: lock only if every condition matches `is`. `OR`: lock if any matches. |
| `.stages([...])` | `stages` | `[]` | `{ stage_type, stage, is }`. `is` default `false` = lock while the stage is **missing**. Empty list = always locked. |
| `.dimensions([...])` | `dimensions` / `dimension` | `[]` | Registry ids (`minecraft:the_nether`). Empty = rule ignored. |
| `.fallback('…')` | `fallback` | omitted / blank = no declared fallback | Single return dimension used only when the origin is missing, locked, equal to the current dim, or a re-entry loop. Spawn / safe stand of that dim. |
| `.message(true\|false\|string\|Text)` | `message` | blank/omitted → `message.another_stages.dimension_locked` | Action-bar when travel is cancelled or the player is ejected. Lang key **or** literal; Kube `Text` for formatting. |

### `.id` / `id`

| | |
|--|--|
| **What it does** | Names the rule for merge / silent catalog. |
| **Default** | File key + index (JSON) or `another_stages:kjs/dimension/<fingerprint>` (Kube). |
| **Accepted values** | String id. |
| **How it combines** | Same id from several files accumulates as separate rules unless the loader replaces by id on script reload. |
| **Side effects** | None on gameplay by itself. |
| **What it does *not* do** | Does not unlock or lock a dimension by itself. |

### `.priority` / `priority`

| | |
|--|--|
| **What it does** | Among rules that currently lock the same dimension, picks the message **and** the stage-eject `fallback` of the highest value. |
| **Default** | `0` |
| **Accepted values** | int (negative allowed; still higher wins) |
| **How it combines** | Compared across matching active rules only. Any matching active rule still **locks**. |
| **Side effects** | Message and, when origin return is unusable, the declared fallback of that winning lock. |
| **What it does *not* do** | A lower-priority rule cannot unlock a higher one. A lower rule's `fallback` is not used for stage eject while a higher lock is active. |

### `.logicAnd` / `.logicOr` / `stages_logic`

| | |
|--|--|
| **What it does** | Combines the `stages` list. |
| **Default** | `AND` |
| **Accepted values** | `AND` / `OR` (Kube `.logicAnd()` / `.logicOr()`). |
| **How it combines** | Per rule. |
| **Side effects** | Re-evaluated on each travel / tick check. |
| **What it does *not* do** | No `DEF_*` / `.when` on dimensions. |

### `.stages` / `stages`

| | |
|--|--|
| **What it does** | Stage conditions that decide whether the rule applies. |
| **Default** | `[]` = always locked while the dimension matcher hits. |
| **Accepted values** | `{ stage_type: 'player'\|'team'\|'world', stage, is }`. `stage_type` default `player`. `is` default `false`. |
| **How it combines** | `AND` / `OR` via `stages_logic`. |
| **Side effects** | player / team / world checks. `team` needs a ServerPlayer. |
| **What it does *not* do** | Does not grant stages. Does not hide the dimension from commands. |

### `.dimensions` / `dimensions`

| | |
|--|--|
| **What it does** | Lists dimension registry ids this rule locks. |
| **Default** | `[]` = restriction ignored. |
| **Accepted values** | Exact registry ids (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`, mod dimensions). JSON also accepts singular `dimension`. |
| **How it combines** | A rule matches if the destination / current dimension id is in the list. |
| **Side effects** | Server travel cancel + eject. |
| **What it does *not* do** | Does not accept tags, `@mod`, or regex. Does not create dimensions. |

### `.fallback` / `fallback`

| | |
|--|--|
| **What it does** | Declares **one** dimension registry id used as the return destination when Another Stages cannot send the player back to a remembered origin. Landing pose is that dimension's spawn, or a safe stand near `0,0` if spawn is unusable. Used by stage eject **and** by `AnotherStages.returnFromDimension`. |
| **Default** | omitted / blank / whitespace → no declared fallback. After an unusable origin, runtime uses `minecraft:overworld` spawn / safe stand. |
| **Accepted values** | One registry id string (`minecraft:overworld`, `minecraft:the_end`, a mod dimension). Not a list, not a tag, not `@mod`. |
| **How it combines** | Stage eject: the highest-`priority` locking rule's `fallback`. If that value is blank, the lock is treated as having no declared fallback. Script helper, when **no** rule currently locks the current dimension: highest-`priority` rule that **lists** that dimension and has a non-blank `fallback`. Origin return still wins first when the origin exists, is loaded, is not the current dim, and is not locked for that player, and the trip is not a re-entry loop. |
| **Side effects** | Server `teleportTo` (vanilla dimension change: chunks load, client stays synced). Spawn / safe-stand pose in the fallback dim — **not** the 5–30s history pose. History samples belong to the origin dim. |
| **What it does *not* do** | Does **not** unlock any dimension. Does **not** change portal cancel (player stays put). Does **not** run on every eject. If the fallback id is missing, unloaded, locked for that player, blank, or equal to the current dimension, runtime skips it and uses overworld. Does **not** stay-timer or visit-limit; those stay Kube scripts. |

Typical cases that use the declared fallback: login or respawn after logout (RAM origin cleared), command / mod arrival with no origin, origin dimension also locked, re-entry within ~3s after an eject, fallback id absent or equal to the current dim, timer / visit return with no saved origin.

### Feedback `message` (Kube + JSON)

Same contract as [Stage-Guis](Stage-Guis) feedback `message`. Always **lang key** (traducible) **or** **literal string** (not translated). Prefer Kube `Text.translate` / `Text.of` for formatting.

| Call / JSON | Effect |
|-------------|--------|
| omitted / blank string | Default lang key `message.another_stages.dimension_locked` |
| `.message(true)` | Same default lang key |
| `.message(false)` | Writes blank; runtime blank still resolves to the default |
| `.message('message.another_stages.dimension_locked')` | Lang key — dotted, no spaces → translated |
| `.message('The Nether is locked')` | Literal — shown as-is, **not** translated |
| `.message(Text…)` | Formatted `Component` (priority over string) |

JSON `message` is string-only (same lang-key vs literal heuristic). Blank does **not** silence.

| | |
|--|--|
| **What it does** | Action-bar when portal travel is cancelled or the player is ejected. |
| **Default** | `message.another_stages.dimension_locked` when omitted / blank. |
| **Accepted values** | `true`, `false`, lang-key string, literal string, Kube `Text`/`Component`. JSON: string only. |
| **How it combines** | Highest-priority locking rule supplies the message. Kube `Text` wins over the string on that rule. |
| **Side effects** | Server → client action bar (`sendSystemMessage(..., true)`). |
| **What it does *not* do** | Does not unlock the dimension. Does not use the item/block silent-opt-in model (`pickupMessage` / `breakMessage`). |

### Runtime events

Server-only notification events. The stage gate has already decided. They are **not** cancellable. No `stay_seconds` / `max_visits` on `.restrict()` or JSON.

| Event | When | Fields |
|-------|------|--------|
| `AnotherStagesEvents.dimensionEntered` | Player was **allowed** into a dimension | `player`, `from`, `to`, `fromX`, `fromY`, `fromZ`, `server` |
| `AnotherStagesEvents.dimensionDenied` | Travel cancelled or player ejected | `player`, `from`, `to`, `reason`, `server` |

`from` / `to` are registry id strings. `fromX/Y/Z` is the pose in the origin dimension **before** travel. `reason` is `portal`, `eject`, or `safe_fallback`.

If `.restrict()` locks the destination, `dimensionEntered` does **not** fire.

### Helpers used by the examples

On 26.1.2 `CompoundTag` uses `get*Or`; on 1.21.1 it uses `get*`. Same pattern as [Stage-Runtime](Stage-Runtime).

```js
function readLong(tag, key) {
  return typeof tag.getLongOr === 'function' ? tag.getLongOr(key, 0) : tag.getLong(key)
}
function readString(tag, key) {
  return typeof tag.getStringOr === 'function' ? tag.getStringOr(key, '') : tag.getString(key)
}
function readDouble(tag, key) {
  return typeof tag.getDoubleOr === 'function' ? tag.getDoubleOr(key, 0) : tag.getDouble(key)
}
function dimId(player) {
  const d = player.level.dimension
  if (typeof d === 'string') return d
  if (d.location) return String(d.location())
  if (d.identifier) return String(d.identifier())
  return String(d)
}

// Prefer AnotherStages.returnFromDimension — same origin / fallback / overworld path as stage eject.
```

### `AnotherStages.returnFromDimension`

Script helper on the `AnotherStages` binding. Same destination order as stage eject. Full catalog: [Kube-Stage-API](Kube-Stage-API).

| Call | Origin used |
|------|-------------|
| `AnotherStages.returnFromDimension(player)` | RAM `lastOrigin` + 5–30s history in that dim. Missing / locked / loop-equivalent unusable origin → rule `fallback` for the **current** dim, then overworld. |
| `AnotherStages.returnFromDimension(player, from, x, y, z)` | Explicit origin (`dimensionEntered` or `persistentData` after restart). If `from` is blank, unloaded, locked, or equal to the current dim: same fallback path. Explicit xyz is used as the landing pose when `from` is usable (no 5–30s lookup). |

| | |
|--|--|
| **What it does** | Teleports a server player out of the current dimension using origin-then-fallback-then-overworld. Returns `true` if the teleport started. |
| **Default** | First overload: RAM origin. Second: the arguments. Blank `from` falls through to fallback. |
| **Accepted values** | `player` must be a server player. `from` is a dimension registry id. xyz are doubles. Client / non-server players return `false` and do nothing. |
| **How it combines** | If a rule currently locks the current dim, that lock's `fallback` is used when origin is unusable. If nothing is locking, the highest-`priority` rule that lists the current dim and has a non-blank `fallback`. |
| **Side effects** | Vanilla `teleportTo` (same sync as stage eject). Works with `mixins.dimension_travel` off. Spectators and an in-progress eject return `false`. |
| **What it does *not* do** | Does **not** fire `dimensionDenied` (that stays the stage gate). Does **not** show the dimension-locked action bar. Does **not** replace `.restrict()`. Does **not** stay-timer by itself. |

### Stay timer (KubeJS)

Restart-safe: store the deadline in `player.persistentData`, check on `PlayerEvents.tick` and `PlayerEvents.loggedIn`. Leaving the dimension early clears the timer. On expiry, call `AnotherStages.returnFromDimension` with the saved origin. After a restart the RAM origin is gone; the explicit `from` / xyz still work. If `from` is blank or unusable, the helper uses the rule `fallback`, then overworld.

```js
// server_scripts — stay timer for minecraft:the_nether (5 minutes)
const TIMER_DIM = 'minecraft:the_nether'
const TIMER_MS = 5 * 60 * 1000
const TIMER_UNTIL = 'as_dim_until'
const TIMER_FROM = 'as_dim_from'
const TIMER_FROM_X = 'as_dim_from_x'
const TIMER_FROM_Y = 'as_dim_from_y'
const TIMER_FROM_Z = 'as_dim_from_z'

AnotherStagesEvents.dimensionEntered(event => {
  if (event.to !== TIMER_DIM) return
  const player = event.player
  const data = player.persistentData
  data.putLong(TIMER_UNTIL, Date.now() + TIMER_MS)
  data.putString(TIMER_FROM, event.from)
  data.putDouble(TIMER_FROM_X, event.fromX)
  data.putDouble(TIMER_FROM_Y, event.fromY)
  data.putDouble(TIMER_FROM_Z, event.fromZ)
})

function tickStayTimer(player) {
  const data = player.persistentData
  if (!data.contains(TIMER_UNTIL)) return
  if (dimId(player) !== TIMER_DIM) {
    data.remove(TIMER_UNTIL)
    data.remove(TIMER_FROM)
    return
  }
  if (Date.now() < readLong(data, TIMER_UNTIL)) return
  const from = readString(data, TIMER_FROM)
  const x = readDouble(data, TIMER_FROM_X)
  const y = readDouble(data, TIMER_FROM_Y)
  const z = readDouble(data, TIMER_FROM_Z)
  data.remove(TIMER_UNTIL)
  data.remove(TIMER_FROM)
  AnotherStages.returnFromDimension(player, from, x, y, z)
}

PlayerEvents.loggedIn(event => tickStayTimer(event.player))
PlayerEvents.tick(event => {
  if (event.player.tickCount % 20 === 0) tickStayTimer(event.player)
})
```

This script does **not** replace the stage gate.

### Max visits (KubeJS)

Per-player counter in `persistentData`. On `dimensionEntered`, increment. Over the cap: eject to the origin pose and show a literal. Second variant removes the access stage so the built-in gate blocks re-entry.

```js
// server_scripts — max 3 visits to minecraft:the_end
const VISIT_DIM = 'minecraft:the_end'
const VISIT_MAX = 3
const VISIT_KEY = 'as_dim_visits_the_end'

AnotherStagesEvents.dimensionEntered(event => {
  if (event.to !== VISIT_DIM) return
  const player = event.player
  const visits = readLong(player.persistentData, VISIT_KEY) + 1
  player.persistentData.putLong(VISIT_KEY, visits)
  if (visits <= VISIT_MAX) return
  AnotherStages.returnFromDimension(player, event.from, event.fromX, event.fromY, event.fromZ)
  player.tell(Text.of('You have used all End visits'))
})
```

Variant: after the last allowed visit, remove the access stage so the restriction gate blocks later entries:

```js
AnotherStagesEvents.dimensionEntered(event => {
  if (event.to !== VISIT_DIM) return
  const player = event.player
  const visits = readLong(player.persistentData, VISIT_KEY) + 1
  player.persistentData.putLong(VISIT_KEY, visits)
  if (visits < VISIT_MAX) return
  AnotherStages.removePlayerStage(player, 'end_access')
})
```

Reset visits from a pack script (command, `stageChanged`, item) with `player.persistentData.remove(VISIT_KEY)`.

### Timer and visits together

Count the visit first. Over the cap: eject immediately and do **not** start the timer. Otherwise start a 5-minute stay timer.

```js
const GATE_DIM = 'minecraft:the_nether'
const GATE_MAX_VISITS = 3
const GATE_STAY_MS = 5 * 60 * 1000
const GATE_VISITS = 'as_dim_nether_visits'
const GATE_UNTIL = 'as_dim_nether_until'
const GATE_FROM = 'as_dim_nether_from'

AnotherStagesEvents.dimensionEntered(event => {
  if (event.to !== GATE_DIM) return
  const player = event.player
  const data = player.persistentData
  const visits = readLong(data, GATE_VISITS) + 1
  data.putLong(GATE_VISITS, visits)
  if (visits > GATE_MAX_VISITS) {
    AnotherStages.returnFromDimension(player, event.from, event.fromX, event.fromY, event.fromZ)
    return
  }
  data.putLong(GATE_UNTIL, Date.now() + GATE_STAY_MS)
  data.putString(GATE_FROM, event.from)
})
```

Reuse `tickStayTimer` with the `GATE_*` keys (and save `fromX/Y/Z` the same way as the timer example). Optional extra text after a stage denial:

```js
AnotherStagesEvents.dimensionDenied(event => {
  // event.reason is portal / eject / safe_fallback
  event.player.tell(Text.of('Dimension travel blocked: ' + event.to))
})
```

### Reload commands

| Command | What it reloads |
|---------|-----------------|
| `/iska_lib_stage reload` / `/another_stages reload` | AS stage JSON including `stage_dimension` + Kube soft-reload |
| `/reload` | Full datapack reload |
| `/kubejs reload server-scripts` | Kube dimension rules |
| world start | Datapack `stage_dimension` after scripts commit |

---

## 2. Datapack (JSON)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_dimension` | Canonical |

**Path:** any `data/<namespace>/load/**/*.json` with matching `type` (recommended `another_stages_dimensions/` optional). Prefer **bundling**: one file, many entries in `restrictions`. Library `bootstrap.datapack_paths` (KubeJS / Open Loader / Global Packs / `datapacks`, including `.zip`) are scanned.

```json
{
  "type": "another_stages:stage_dimension",
  "restrictions": [
    {
      "id": "pack:nether_gate",
      "priority": 0,
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "nether_access", "is": false }
      ],
      "dimensions": ["minecraft:the_nether"],
      "fallback": "minecraft:overworld"
    }
  ]
}
```

Custom message:

```json
"message": "The Nether is locked"
```

or `"message": "message.another_stages.dimension_locked"`.

| Field | Default | Accepted | What it does | Combines with | Side effects | Does not |
|-------|---------|----------|--------------|---------------|--------------|----------|
| `id` | file key + index | string | Silent merge / catalog id. | Same id handling as other stage JSON. | Catalog only. | Does not lock by itself. |
| `priority` | `0` | int | Message and eject-`fallback` winner when several rules lock the same dimension. | Higher wins; tie = load order. | Action-bar text + declared fallback of that lock. | Does not let a lower rule unlock. |
| `stages_logic` | `AND` | `AND` / `OR` | How `stages` combine. | Per rule. | Re-checked on travel and tick. | No `DEF_*`. |
| `stages` | `[]` | `{stage_type, stage, is}` | Lock when the conditions apply. Empty = always locked. | `AND`/`OR`. | player/team/world. | Does not grant stages. |
| `dimensions` | `[]` | dimension registry ids | Dimensions this rule locks. Singular `dimension` also loads. | Exact id match. | Travel cancel / eject. | Empty = rule ignored. No tags. |
| `fallback` | omitted / blank | one dimension registry id | Return dim when origin is missing, locked, same as current, or a re-entry loop. | Highest-priority locking rule on stage eject. | Spawn / safe stand of that dim. | Not a list. Does not unlock. Does not change portal cancel. Locked / missing fallback → overworld. |
| `message` | omitted / blank = `message.another_stages.dimension_locked` | lang key or literal | Action-bar on cancel / eject. | Highest-priority locking rule. | Server action bar. | JSON cannot take `Text`. Blank still uses the default. |
| `mods` / load gates | include all | Library `LoadModGate` fields | Skip the restriction when required mods are absent. | Same as other stage JSON. | Load-time only. | Does not hot-swap without reload. |

### `fallback` (JSON)

Same contract as Kube `.fallback`. Full six-point table: [`.fallback` / `fallback`](#fallback--fallback). JSON accepts one registry id string. A JSON array is ignored (only a primitive is parsed). Blank / omitted keeps overworld as last resort. Does not unlock. Does not change portal cancel.

### Runtime behaviour

| | |
|--|--|
| **Portal / travel** | `EntityTravelToDimensionEvent` is cancelled when the destination is locked. Player stays put. `fallback` is not used. |
| **Already inside** | Login, respawn, stage change, or a travel that skipped the first check. Destination order: usable origin at a 5–30s-old pose (then saved origin pose, latest sample, safe stand); else declared `fallback` spawn / safe stand; else `minecraft:overworld` spawn / safe stand. |
| **Re-entry loop** | Another entry within ~3s after eject skips the origin pose and uses declared `fallback`, then overworld. |
| **Missing origin** | Logout clears RAM history and origin. Login already inside a locked dim uses `fallback`, then overworld. |
| **History** | Server RAM, sampled about once per second, kept ~40s. Visits / stay timers stay in pack scripts. |
| **Helper** | `AnotherStages.returnFromDimension` uses the same destination order. It still works when `mixins.dimension_travel` is off. It does **not** fire `dimensionDenied`. |
| **Spectators** | Skipped. |
| **Operators** | Not exempt. |
| **Config** | `mixins.dimension_travel` default `true`. Off skips **stage** cancel and eject. Pack scripts can still call `returnFromDimension`. |

Reload: same commands as Kube.

---

## See also

- [Stage-Guis](Stage-Guis) — same `message` standard
- [Stage-Runtime](Stage-Runtime) — `stageChanged` and restart-safe Kube timers
- [Kube-Stage-API](Kube-Stage-API)
- [Stage-Generator](Stage-Generator) — Dimensions tab (`fallback` field)
- [Overlapping-Restrictions](Overlapping-Restrictions)
