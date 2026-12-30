# Stage Claims

| [KubeJS](#1-kubejs-preferred) | [JSON](#2-datapack-json) | [Commands](#3-commands) |
| --- | --- | --- |

[← Home](Home)

Stage-lock **break / place / use / entity interact** and **explosions** inside a Library admin claim. Geometry, maps, chunkload, and Library explosion flags stay on Iskandert's Library. Another Stages only evaluates stage rules bound to a claim id.

| Feature | Since |
|---------|--------|
| Stage claims (`another_stages:stage_claim`, `event.claims`) | Another Stages 1.1.0.0.0 |
| Command bind `rule` / `rule clear` | Library 1.16.0.0.0 + Another Stages 1.1.0.0.0 |
| Map `visible` + admin `show` | Library 1.16.0.0.0 + Another Stages 1.1.0.0.0 |

Volumes are **Library admin claims** (`/iska_lib_claim` or `/another_stages claim`). There is no AS-owned box / sphere / chunk geometry. Create the claim first, then bind a stage rule.

> **Advanced message:** the `message` field also accepts a **MessageSpec object** (`{"target": ..., "distance": ..., "color": "#RRGGBB", "in": "chat|action_bar|title", "text": "lang.key"}`) and the Kube `.message(...)` verbs accept an `IskaLib.message()` builder — **since AS 1.1.0.0.0** (Library 1.16.0.0.0+). Legacy string form is unchanged. Full schema: [Message-Spec](#/iskandert-utilities/Message-Spec).

Without Another Stages, Library claims keep Library behaviour: no stage interact lock. Stage rules cannot be edited without both mods (AS requires `iska_lib`). Without a `stage_claim` rule and without a command bind, a Library claim does **not** deny break / place / use.

Maps, chunkload (`chunkloaded` / `adminChunkloadEnabled`), and Library flags `protectVanillaExplosions` / `protectLibraryExplosions` are documented on [Claims](#/iskandert-utilities/Claims). AS `explosion_stages` is an **additional** stage gate on top of those flags.

---

## What this system gates

When a player breaks, places, uses a block, or interacts with an entity whose position lies inside a bound claim, and the resolved lock rule's `stages` currently apply, the event is cancelled and the lock `message` is shown on the action bar.

Explosions have no player. A bound claim blocks affected blocks and entities unless world `explosion_stages` currently unlock (conditions do **not** apply). Empty `explosion_stages` on a bound claim means explosions stay blocked.

Config `mixins.claim_interact` (default `true`) turns the interact / explosion gate off.

Operators are not exempt. Spectators are skipped. A missing Library claim id means the bind does not match. A missing named rule id fail-closes (the claim stays locked).

Command bind vs JSON/Kube: `/iska_lib_claim rule` and `/another_stages claim rule` write `stageRule` on the Library claim. JSON/Kube `restrict().claim(id).rule(ruleId)` is a separate bind. If the command bind is present it **wins**. `rule clear` removes the command bind and JSON/Kube binds apply again. The same named `rule` id from several files/scripts **accumulates** (stages lists concatenate). Several JSON/Kube binds on the same claim id: **any** locking bind locks.

Matcher / stage logic: `stages_logic` `AND` (default) locks only when every condition matches `is`. `OR` locks when any condition matches `is`. Typical `{ stage_type: 'player', stage: 'mining_tier_2', is: false }` locks until the player has `mining_tier_2`. `team_player` is accepted as `team`. Explosion stages must be `world`.

---

## Full example

Create the volume, then bind a named rule.

```
/iska_lib_claim create spawn_mine box ~ ~ ~ ~16 ~16 ~16
/another_stages claim rule spawn_mine pack:mine_gate
```

Kube:

```js
AnotherStagesEvents.restrictions(event => {
  event.claims.rule('pack:mine_gate')
    .logicAnd()
    .stages([{ stage_type: 'player', stage: 'mining_tier_2', is: false }])
    .explosionStages([{ stage: 'mining_open', is: false }])
    .message('message.another_stages.claim_locked')

  event.claims.restrict()
    .claim('spawn_mine')
    .rule('pack:mine_gate')
})
```

JSON (`data/<namespace>/load/….json`, type `another_stages:stage_claim`):

```json
{
  "type": "another_stages:stage_claim",
  "restrictions": [
    {
      "id": "pack:mine_gate",
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "mining_tier_2", "is": false }
      ],
      "explosion_stages_logic": "AND",
      "explosion_stages": [
        { "stage_type": "world", "stage": "mining_open", "is": false }
      ],
      "message": "message.another_stages.claim_locked",
      "visible": true
    },
    {
      "id": "pack:spawn_mine_bind",
      "claim": "spawn_mine",
      "rule": "pack:mine_gate"
    }
  ]
}
```

Inline bind (no named rule) is also valid: put `claim` plus `stages` / `message` / `explosion_stages` on the same restriction object.

---

## 1. KubeJS (preferred)

Prefer `AnotherStagesEvents.restrictions(event => { event.claims… })`. Legacy `AnotherStages.claims` still works.

| Kube | JSON | Default | What it does |
|------|------|---------|----------------|
| `event.claims.rule(id)` | restriction with `id` and **no** `claim` | required id | Registers a named lock rule. Shared by JSON/Kube binds and by the command bind. Does **not** pick a volume. Does **not** create a Library claim. |
| `.logicAnd()` / `.logicOr()` | `stages_logic` | `AND` | How interact `stages` combine. `AND`: lock only if every condition matches `is`. `OR`: lock if any matches. Does **not** change explosion logic. |
| `.stages([...])` | `stages` | `[]` | Interact lock conditions (`player` / `team` / `world`). Empty list = always locked while the rule is bound. Does **not** unlock explosions. |
| `.explosionLogicAnd()` / `.explosionLogicOr()` | `explosion_stages_logic` | `AND` | How `explosion_stages` combine. World-only. Does **not** change interact lock. |
| `.explosionStages([...])` / `.explosion_stages([...])` | `explosion_stages` | `[]` | World stages that unlock explosions when the conditions **stop** applying. Empty = explosions stay blocked in a bound claim. Non-world entries are ignored. Does **not** override Library `protect*Explosions` flags. |
| `.message('…')` | `message` | `message.another_stages.claim_locked` | Action-bar text. A value with `.` and no space is a lang key; otherwise a literal. Empty = silent cancel. Does **not** change JEI. |
| `.visible(true\|false)` | `visible` | `true` | Map overlay visibility of claims that use this rule or bind. `false` hides the claim from JourneyMap / Xaero / FTB / Atlas for everyone except an admin who ran `claim show`. On a named rule, every claim bound to that rule inherits it. On a bind, an explicit value overrides the rule for that claim only. Command bind uses the named rule's `visible`. Library omits hidden claims from the client map sync; reload / Kube commit resyncs. Does **not** unlock or lock interact. Does **not** hide a Library claim that has no stage bind. Does **not** change `list` / `info` chat. |
| `event.claims.restrict()` | restriction with `claim` | — | Starts a volume bind. Must call `.claim(id)`. Does **not** create the Library claim. |
| `.id('…')` | `id` | auto `another_stages:kjs/claim/…` | Silent bind id. Used as the implicit lock-rule id when `.rule` is omitted. Does **not** have to equal the Library claim id. |
| `.claim('spawn_mine')` | `claim` | required | Library admin claim id. Geometry is read live from Library SavedData. Missing claim = bind does not match. Does **not** accept box/sphere/chunk coordinates. |
| `.rule('pack:mine_gate')` | `rule` | omitted = inline stages on this restrict | Points the bind at a named lock rule. Missing rule fail-closes (locked). When set, inline `.stages` / `.message` on the restrict are ignored for evaluation. Bind `.visible` still overrides map visibility. |
| `.logicAnd()` / `.stages` / `.message` / explosion verbs on `restrict()` | same JSON fields on the bind object | same defaults | Used only when `.rule` is omitted: they become an implicit lock rule keyed by the bind `id`. |

`.logicDefAnd` / `.logicDefOr` / `.when` are **not** claim verbs.

Reload: world start, `/reload`, `/another_stages reload`, `/iska_lib_stage reload`, `/kubejs reload server-scripts`.

---

## 2. Datapack JSON

Loader: any `data/<namespace>/load/**/*.json` whose root `"type"` is `another_stages:stage_claim`. Subfolders such as `another_stages_claims` are a convention only. Prefer one file with a long `restrictions` array. Library `bootstrap.datapack_paths` (KubeJS / Open Loader / Global Packs / `datapacks`, including `.zip`) are scanned.

A restriction **without** `claim` is a named lock rule (`id` required). A restriction **with** `claim` is a volume bind.

| Field | Default | Accepted | What it does | Combines with | Side effects | Does not |
|-------|---------|----------|--------------|---------------|--------------|----------|
| `id` | bind: file key + index; rule: required | string | Rule id or bind id. | Same rule id from several files accumulates. | Catalog / command Tab use loaded rule ids. | Does not have to equal `claim`. |
| `claim` | omitted on a rule-only object | Library claim id word | Volume bind. | Command bind on that claim wins if set. | Live geometry from Library. | Does not create the claim. Does not take coordinates. |
| `rule` | omitted | named rule id | Bind uses that lock rule. | Overrides inline `stages` on the same object. | Missing rule fail-closes. | Does not register the rule by itself. |
| `stages_logic` | `AND` | `AND` / `OR` | Interact combination. | Per rule / inline bind. | Re-evaluated on each interact. | Does not apply to explosions. |
| `stages` | `[]` | array of `{stage_type, stage, is}` | Interact conditions. | `AND`/`OR`. | Player/team/world checks; client cache on client. | Empty = always locked while bound. |
| `stages[].stage_type` | `player` | `player`, `team`, `team_player`, `world` | Whose stage is read. | — | `team` / `team_player` need a ServerPlayer. | Does not grant stages. |
| `stages[].stage` | `""` | stage id | Stage to test. | — | — | Blank entries are skipped when collecting known stages. |
| `stages[].is` | `false` | boolean | Expected presence. Lock when `hasStage == is`. | — | — | — |
| `explosion_stages_logic` | `AND` | `AND` / `OR` | Explosion combination. | World stages only. | Evaluated with no player. | Does not change interact. |
| `explosion_stages` | `[]` | world stage objects | Unlock explosions when these conditions stop applying. | After Library explosion flags. | Strips detonation lists. | Empty = explosions stay blocked in a bound claim. Non-world ignored. |
| `message` | `message.another_stages.claim_locked` | lang key or literal | Action-bar text. | Taken from the resolved lock rule. | Server action bar. | Does not cancel the event by itself. |
| `visible` | `true` | boolean | Map overlay visibility. | Rule value is inherited by binds. Bind `visible` overrides that rule for this claim. Command bind uses the rule. Several JSON/Kube binds: any bind that resolves to hidden hides the claim. Command bind wins and ignores JSON/Kube binds. | Hidden claims are left out of the Library map sync. Operators can still see them after `claim show`. | Does not change stage locks, explosions, or Library flags. Unbound claims stay visible. Missing rule does not hide the claim unless the bind itself sets `visible: false`. |
| `mods` / load gates | include all | Library `LoadModGate` fields | Skip the restriction when required mods are absent. | Same as other stage JSON. | Load-time only. | Does not hot-swap mid-world without reload. |

`another_stages:stage_zone` is **not** loaded.

Reload: same commands as Kube. `/iska_lib_claim` itself does not reload JSON.

---

## 3. Commands

Both trees are the same. OP level 2. Tab-complete suggests existing **claim ids** on `remove` / `info` / `flag` / `rule` / `modify`, **rule ids** on `rule` / `create … rule` / `modify … rule`, and **color** names/hex on `color`. Color, `modify`, and `get` are Library volume tools; full docs: [Claims](#/iskandert-utilities/Claims).

| Command | What it does |
|---------|----------------|
| `/iska_lib_claim …` | Library volume CRUD, flags, rule bind. Full coordinate / flag docs: [Claims](#/iskandert-utilities/Claims). |
| `/another_stages claim …` | Mirror of `/iska_lib_claim`. Same subcommands. Requires Library. |

| Subcommand | Default | What it does | Combines with | Side effects | Does not |
|------------|---------|--------------|---------------|--------------|----------|
| `create <id> chunk\|box\|cubic …` | new claim, empty `stageRule` | Creates the Library volume. Create does **not** suggest existing ids. | Can be followed by `rule`. | Saved immediately. | Does not attach a stage rule unless `rule` is used. |
| `create <id> rule <ruleId> chunk\|box\|cubic …` | — | Creates the claim and binds `ruleId`. | Rule must already be loaded from JSON/Kube. | Fails without AS or unknown rule; claim is not created. | Does not define the lock rule. |
| `rule <claimId> <ruleId>` | — | Command bind. Wins over JSON/Kube binds on that claim. | Rule ids may contain `:`. | Realtime; persisted on the claim. | Fails without AS. Does not create the rule. |
| `rule <claimId> clear` | — | Clears the command bind. JSON/Kube binds apply again. | — | Realtime. | Does not delete the claim. Fails without AS. |
| `list` / `info` | — | Prints claims, including `stageRule`, `color`, and `mapVisible`. | — | Chat only. Operators still see hidden claims here. | Does not evaluate stages. |
| `show` / `show <true\|false>` | show-hidden off | Toggles whether **this admin** sees `visible: false` claims on maps. Omitted boolean flips the current value. | OP 2, player only. Persisted on the player. | Resyncs that player's overlays. | Does not change rules. Non-operators never receive hidden claims. |
| `get` | — | Prints Library claim ids that contain the command source position. | Uses source dimension. | Chat only. | Does not evaluate stages. Does not list external claims. |
| `modify <claimId> color <value>` | hash color | Sets the Library overlay color (hex or vanilla name). | Maps read the synced color. | Realtime client sync. | Does not change stage locks. |
| `modify <claimId> <flag> <true\|false>` | previous flag | Same as `flag`. | See Claims flag table. | Same as `flag`. | Unknown flags fail. |
| `modify <claimId> rule <ruleId>` / `rule clear` | no bind | Same as `rule` / `rule clear`. | Command bind still wins over JSON/Kube. | Persisted on the claim. | Fails without AS. |
| `create … [color <value>]` | hash color | Optional trailing color on create, including create-with-rule. | Same parser as `modify color`. | Stored on the claim. | Does not recolor other claims. |

Without Another Stages, `rule` fails with a clear message. Create / list / flag still work.

---

## Stage Generator

HOME tab **Claims**. Draft = required lock rule id + optional Library claim id + stages / message / visible. Empty claim id exports a named rule (`id` / `event.claims.rule`); a filled claim id exports a bind (`claim` + `rule`). Visible defaults to true; false writes `visible: false`. Save the named rule and the bind as two drafts. Export `stage_generator_claims.json` / `stage_generator_claims.js`. The generator does **not** draw or create the Library volume; create it with the claim command when you bind. Field-by-field generator rules: [Stage-Generator](Stage-Generator).

---

## Reload

| Command | What it reloads |
|---------|-----------------|
| `/iska_lib_stage reload` / `/another_stages reload` | AS stage JSON including `stage_claim` + Kube soft-reload |
| `/reload` | Full datapack reload |
| `/kubejs reload server-scripts` | Kube claim rules |
| `/iska_lib_claim` / `/another_stages claim` | Does not reload JSON; bind writes SavedData immediately |

---

## What it does not do

- Does not create Library geometry from JSON/Kube.
- Does not chunkload; Library `chunkloaded` owns force-load.
- Does not replace Library explosion flags.
- Does not lock a claim that has neither a command bind nor a JSON/Kube bind.
- Does not load `another_stages:stage_zone` or `event.zones`.
- Does not hide map overlays for Library claims that have no stage bind. `visible: false` only affects claims that belong to a rule.
