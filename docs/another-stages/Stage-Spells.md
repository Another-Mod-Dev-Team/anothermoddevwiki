# Stage Spells

> **Since Another Stages `1.1.0.0.0`.** Requires Iskandert's Library `1.16.0.0.0+` for the advanced `message` object form.

Stage Spells block **casting** of stage-locked spells and spell parts, plus their **inscribe / compose / learn** operations (`block_encoding` axis). Feedback messages reuse the shared Library `MessageSpec` system — the same `message` field accepted by every other `stage_*` system.

**What this system gates** (per-mod):

| Mod | What is gated | Since | Tree |
|---|---|---|---|
| **Iron's Spells 'n Spellbooks** | whole spells (cast), Inscription Table (server + client overlay), Alchemist Cauldron, Arcane Anvil, Scroll Forge | `1.1.0.0.0` | **1.21.1 only** (the mod is not present on 26.1.2) |
| **Ars Nouveau** | spell parts (glyphs) inside a cast, Scribes Table scribing, spellbook save (server) + spellbook GUI (client overlay) | `1.1.0.0.0` | **1.21.1 only** |
| **Ars Magica: Legacy** | spell parts (grammar / shapes / components / modifiers) inside a cast, Occulus learn (server + client tint), Inscription Table creation (survival take + creative give) | `1.1.0.0.0` | **26.1.2 only** |

Vanilla has no spell system, so there is no vanilla coverage here. For machine *recipes* (e.g. Ars Nouveau glyph crafting at the Scribes Table) use **[Stage-Recipes](Stage-Recipes)** instead; Stage Spells covers the cast / inscribe axis.

**Reload:** rules load with the standard stage reload chain (`/reload`, `/iska_lib_stage reload`, `/iska_lib_dev reload` → Library bootstrap) together with all other `stage_*` types. KubeJS script rules refresh via the same soft reload.

---

## Quick example (JSON)

`data/another_stages/load/another_stages_spells/spell_locks.json` (any folder under `data/<ns>/load/` works if `"type"` matches; bundle many rules in one file):

```json
{
  "type": "another_stages:stage_spell",
  "restrictions": [
    {
      "id": "lock_irons_fire",
      "mods": ["irons_spellbooks"],
      "priority": 0,
      "stages_logic": "AND",
      "stages": [{"stage_type": "player", "stage": "magic_1"}],
      "spells": ["fireball", "regex:.*fire.*"],
      "schools": ["irons_spellbooks:fire"],
      "exclude_spells": [],
      "action": "block_cast",
      "block_encoding": true,
      "message": {
        "target": "@s",
        "distance": 0,
        "color": "#FFD700",
        "in": "action_bar",
        "text": "message.another_stages.spell_locked"
      }
    },
    {
      "id": "lock_an_flare",
      "mods": ["ars_nouveau"],
      "stages": [{"type": "player", "stage": "magic_1"}],
      "spells": ["ars_nouveau:flare"],
      "action": "strip_cast"
    }
  ]
}
```

> **Field note:** the stage condition key inside `stages` entries is **`stage_type`** (`player` / `team` / `world`), the same parser as `stage_recipe` — not `"type"`.

## Quick example (KubeJS)

```js
AnotherStagesEvents.restrictions(e => {
  // Iron's Spells: whole spells, scoped so it can never touch AN/AML ids
  e.spells.restrict()
    .id('lock_fire')
    .mods(['irons_spellbooks'])
    .spells(['fireball'])
    .stages([{ stage_type: 'player', stage: 'magic_1' }])
    .actionBlockCast()
    .message(IskaLib.message()
      .text(Component.translatable('message.another_stages.spell_locked'))
      .color('#FFD700')
      .display('action_bar')
      .target('@s'))     // full advanced form; or plain String/Component for the simple form

  // Ars Nouveau: glyph parts, strip semantics
  e.spells.restrict()
    .id('an_strip_flare')
    .mods(['ars_nouveau'])
    .spells(['ars_nouveau:flare'])
    .stages([{ stage_type: 'player', stage: 'magic_1' }])
    .actionStripCast()

  // AML: all parts of a mod via @mod, team scope
  e.spells.restrict()
    .id('aml_strip_blink')
    .mods(['arsmagicalegacy'])
    .spells(['@arsmagicalegacy'])
    .stages([{ stage_type: 'team', stage: 'magic_2' }])
    .actionStripCast()

  // Turret / automata (non-player caster): world scope
  e.spells.restrict()
    .id('turret_world_gate')
    .mods(['ars_nouveau'])
    .spells(['ars_nouveau:flare'])
    .stages([{ stage_type: 'world', stage: 'magic_allowed' }])
    .actionBlockCast()
})
```

`e.spells` is the preferred surface; the retrocompat top-level binding `AnotherStages.spells` also works.

---

## Field reference (maniacal explicitness)

### `mods` — spell-system scoping

- **What it does:** restricts which spell systems the rule can ever match. Each integration (Iron's / Ars Nouveau / AML) evaluates **only** rules scoped to its mod id — an Iron's-scoped rule can never fire on an Ars Nouveau part and vice versa, even when two mods ship colliding spell ids/paths. This is the collision guard for addons reusing ids across mods.
- **Default:** empty = the rule matches **every** spell system (explicit opt-out of scoping).
- **Accepted values:** list of mod ids, e.g. `["irons_spellbooks"]`, `["ars_nouveau"]`, `["arsmagicalegacy"]`.
- **Combines:** AND with everything (a rule must be scoped to the evaluating system to be considered at all).
- **Side effects:** bare ids (no namespace, e.g. `"fireball"`) are resolved **only** inside the scoped mods; with no scope, bare ids match any system carrying that bare/path id.
- **Does NOT:** change stage evaluation, message delivery, or action semantics.

### `stages` + `stages_logic`

- **What it does:** decides when the rule is *active*: a rule matches a cast only when its stage conditions pass (AND: all must pass; OR: at least one). While inactive, the rule never blocks / strips.
- **Default:** `stages_logic = "AND"`; `stages = []` = rule is always active.
- **Accepted values:** list of objects `{ "stage_type": "player" | "team" | "world", "stage": "<id>", "is": false }`; `stages_logic` = `"AND"` / `"OR"`. `is: true` locks while the stage is **present**; default (`false`) locks while **missing**.
- **Combines:** conditions within the list per `stages_logic`; all stage types reuse the recipe-system semantics.
- **Side effects:** `player` (default) checks the **caster**; `team` checks the caster's Library team; `world` checks world stages — `world` covers non-player casters (Ars Nouveau turrets / automatons, armor echoes) and fail-closes offline / unknown subjects.
- **Does NOT:** touch JEI presentation (spell systems have no recipe-viewer integration here); no GUI lock.

### `spells` — content matchers

- **What it does:** positive matchers against the cast content: the cast **spell id** (Iron's whole spells) or the **part registry ids present in the cast** (AN glyphs; AML grammar parts, shapes, components, and modifiers). A rule matches when any matcher hits any id.
- **Default:** empty = the rule matches nothing (and the rule is effectively inert unless `schools` hits — see below).
- **Accepted values:** fully-qualified ids (`irons_spellbooks:fireball`, `ars_nouveau:flare`) — matched **exactly** (namespace + path); bare ids (`fireball`) — matched against the id path inside the rule's `mods` scope; `@modid` — namespace equality; `regex:<javaPattern>` — `find()` on the full id string.
- **Combines:** OR within the list; `exclude_spells` always wins (AND exclusion).
- **Side effects:** on part-based systems a match inside a cast triggers the rule `action` for the whole cast.
- **Does NOT:** match recipe outputs, items, or machine inventories (use Stage-Recipes / Stage-Items for those).

### `schools` — Iron's school matchers (optional)

- **What it does:** additional matchers against the Iron's `SchoolType` id of the cast (e.g. `irons_spellbooks:fire`). Lets a pack gate an entire school without listing spells.
- **Default:** empty = no school condition.
- **Accepted values:** school ids (`modid:path`). Bare ids resolve inside the `mods` scope like `spells`.
- **Combines:** OR with `spells` (either hitting activates the rule); `exclude_spells` still wins.
- **Side effects:** only meaningful for Iron's (`SchoolType` exists only there); ignored by AN/AML.
- **Does NOT:** match AN affinities or AML affinities (those are not spells).

### `exclude_spells`

- **What it does:** negative matchers — ids matched here are **removed** from the positive match, so the rule cannot fire on them.
- **Default:** empty = no exclusions.
- **Accepted values:** same forms as `spells` (full ids, bare ids, `@mod`, `regex:`).
- **Combines:** AND — exclusion always wins over `spells` / `schools`.
- **Side effects:** evaluated before the positive match per id.
- **Does NOT:** unlock content gated by another rule.

### `action` — cast handling

- **What it does:** what happens to a cast that contains locked content.
- **Default:** `"block_cast"`.
- **Accepted values:** only `block_cast` and `strip_cast` exist. No other actions are planned; hiding from UIs is the `block_encoding` axis, not an action.

| `action` | Ars Nouveau (parts) | Ars Magica: Legacy (parts) | Iron's (whole spells) |
|---|---|---|---|
| `block_cast` (default) | **Whole cast canceled** when even one locked glyph is in the spell; action-bar message | Whole cast canceled inside `SpellHelperImpl.cast`; AML shows the cancellation message to the caster via `SpellCastResult` | Cast canceled when the spell id matches; message |
| `strip_cast` | Locked glyphs removed from the cast, the remainder fires (silent per-part; message only when something was removed; empty remainder = whole cast canceled) | **Degrades to `block_cast`** — the installed AML API fires per-part events *after* execution and they are not cancellable (verified on the 1.7.0 pin); failing closed is the only safe behavior | **Degrades to `block_cast`** — a whole spell has no removable parts |

- **Combines:** independent of `block_encoding`. Multiple matching rules: the lock applies if ANY active rule matches; when `block_cast` and `strip_cast` rules both match, the action of the **highest-priority** matching rule wins; on a tie, `block_cast` wins (fail-closed).
- **Side effects:** `strip_cast` on AN rewrites the running `SpellContext` spell (locked parts dropped); the caster sees the shortened spell fire. **Iron's:** a blocked player cast cancels `SpellPreCastEvent` on the server inside `attemptInitiateCast`, so `onServerPreCast` does not run (no mana spend, no cooldown, no cast-start packets). Spellbook / scroll / armor / curio player casts all funnel through that same event. **AML:** the 26.1.2 pin constructs `SpellCastEvent.Pre` in `SpellHelperImpl.cast` and aborts when that instance is canceled, but it never posts Pre on the NeoForge bus (only `SpellCastEvent.Post` is posted, after the spell has already run). Another Stages wraps that `isCanceled()` check, cancels Pre, and sets the cancellation message. Player spell items, continuous casts, spell runes, and mob AI all go through `SpellHelper.cast`, so the same lock applies. No mana is spent when the cast is refused this way.
- **Does NOT:** delete learned spells from spellbooks or inventory; it only gates the live cast / encode operations. Iron's `SpellPreCastEvent` is player-only: mob / summon casts that never post the event are not gated by the Iron's listener (AML non-player casters **are** gated, because they still call `SpellHelper.cast`).

### `block_encoding` — inscribe / learn axis (independent of `action`)

- **What it does:** when `true` (default), locked parts/spells also cannot be **inscribed** (composed into a spell formula in book/table GUIs) and cannot be **learned / researched** (AML Occulus learn, AN glyph scribing, Iron's inscription into spellbooks). Works for both `block_cast` and `strip_cast` rules. GUI presentation: locked entries render grayed with a lock overlay where the UI exposes a hook, and clicks are swallowed; **server-side handlers still reject the packets (authoritative, fail-closed)**.
- **Default:** `true`.
- **Accepted values:** boolean.
- **Combines:** AND with `action` — a cast-only pack uses `block_encoding: false` to keep casting gated but inscription open.
- **Side effects (per mod):**
  - **Iron's:** Inscription Table `InscribeSpellEvent` canceled for locked spells (server, via the menu's `clickMenuButton` path — the client cannot bypass it); Inscription Table screen draws a gray wash + lock mark over locked spell slots (client overlay). **Alchemist Cauldron** refuses to brew into a locked spell container; **Arcane Anvil** refuses taking upgrades that involve locked spells; **Scroll Forge** never materializes a scroll for a locked spell (result slot stays empty; shift-click refused).
  - **Ars Nouveau:** two layers, both authoritative on the server and mirrored in the GUI:
    - **Spellbook save (server):** the `PacketUpdateCaster` payload sent by the book GUI is intercepted; locked glyphs are **stripped** from the spell before the book stores it, and if nothing castable remains the save is refused (the book keeps its previous spell). A client with an edited/pasted spell cannot smuggle locked glyphs into the saved book.
    - **Spellbook GUI (client):** the AS validator is added to the book's own validation chain — locked glyphs get a native red validation tooltip (`%s is locked by a stage` / `%s cannot be added: locked by a stage`), `onGlyphClick` refuses them, and `saveSpell` refuses to send while errors exist. Paste validation is covered too.
    - **Scribes Table:** `ScribesTableInteractEvent` canceled when scribing a locked glyph into a spellbook (message only — no lock overlay on this UI). Glyph *crafting* at the Scribes Table is a vanilla `RecipeManager` recipe (`GlyphRecipe`) and is covered by **[Stage-Recipes](Stage-Recipes)** (`recipes: ["ars_nouveau:<glyph_output>"]` or `outputs` matcher).
  - **AML:** two server-authoritative gates, plus client presentation:
    - **Occulus learn (server):** `LearnSkillPacket` is refused when the skill unlocks a stage-locked spell part (skill ids and spell-part registry ids share the same path, e.g. `arsmagicalegacy:dig` is both).
    - **Occulus tree (client):** locked skills render tinted toward gray in the skill tree (the same color path AML uses for learnable/unlearnable states).
    - **Inscription Table (server):** two creation paths, both rebuilt from the table's `MenuData` so a modified client cannot bypass the GUI.
      - **Survival:** taking the book out of the inscription slot writes the composition onto a `spell_recipe` stack (`InscriptionTableSlot.tryRemove`). A locked composition is refused: the take returns empty and the book stays in the table. The altar craft of that recipe is a later **[Stage-Recipes](Stage-Recipes)** step, not this encode gate.
      - **Creative:** the give-spell button sends `InscriptionTableCreateSpellPacket`, which grants a finished `spell` item. That packet is refused the same way. On this AML pin the packet handler itself only materializes the spell for creative players.
- **Does NOT:** hide recipes in JEI (use Stage-Recipes) or remove already-learned knowledge.

### `priority`

- **What it does:** tie-breaker when several rules match the same cast: higher `priority` wins for **feedback message + action resolution**. The lock itself applies if any stage-active rule matches.
- **Default:** `0`. Ties keep load order; on an action tie `block_cast` wins.
- **Accepted values:** integer (negative allowed).
- **Combines:** per-system evaluation — priority is compared only among rules matching the same cast.
- **Side effects:** also decides which rule's `message` is delivered.
- **Does NOT:** stack locks; one winner, one message.

### `message` — feedback (Library MessageSpec, single source of truth)

- **What it does:** feedback delivered when the rule blocks/strips a cast for a **player** subject. Accepts the legacy string **or** the full `MessageSpec` object; all forms converge on the same field and delivery path.
- **Default (omitted):** `message.another_stages.spell_locked` on the **action bar** (the existing AS convention).
- **Accepted values:**
  1. **Plain string** (legacy): dotted-no-spaces → lang key, else literal; delivered on the action bar.
  2. **Object form** (Library `MessageSpec`): `{ "target": "@s", "distance": 0, "color": "#FFD700", "in": "action_bar", "text": "message.another_stages.spell_locked" }` — `text` is always a lang key; `in` = `chat` | `action_bar`/`actionbar` | `title` (real title packets); `target` = player selector (default for stage_spell: **the caster**; the `@a` default of iska_utils broadcast systems does **not** apply here); `distance` filters by radius from the caster (`0` = no filter); invalid color → white + load warning; unknown channel → chat + warning.
- **KubeJS:** `.message(...)` accepts `String` (legacy), `Component` (rich text), or `IskaLib.message()` builder (full spec — preferred advanced form). `.color('#FFD700')` / `.display('chat'|'action_bar'|'title')` / `.target('@s')` are convenience mutators on the same spec; a **natively colored Component** (`.color('#FFD700')` on the Component) always wins over the builder's `color`.
- **Combines:** only the winning rule's message is delivered (highest `priority`).
- **Side effects:** delivered via Library `MessageSpec.send(...)` — chat, action bar, or real title packets; world-stage-only contexts (non-player casters) stay **silent**, matching machine no-owner behavior.
- **Does NOT:** have its own schema here — full syntax lives on the Library **[Message-Spec](#/iskandert-utilities/Message-Spec)** page; do not duplicate it.

### `tooltips`

- **What it does:** reserved for future client UI (lock overlays). Currently unused; accepting the key keeps JSON forward-compatible.
- **Default:** empty. **Accepted values:** list of strings (lang keys or literals). **Does NOT:** display anywhere today.

---

## Matcher / stage logic summary

- Bare id (`fireball`): resolved against the id **path** inside the rule's `mods` scope. A rule without `mods` matches bare/path ids on any system (use explicit full ids for cross-mod packs).
- Full id (`irons_spellbooks:fireball`): exact match on namespace + path, valid in any rule.
- `@modid`: namespace equality. `regex:<pattern>`: Java regex `find()` on the full id.
- Stage types: `player` (default, the caster), `team`, `world` — same parser as recipes (`stage_type` inside each condition entry).

## Non-player casters (machines / turrets)

Process casters (Ars Nouveau turret / automatons, armor echoes) have **no player subject**: the gate falls back to **world stages** (`stage_type: "world"` conditions evaluate; `player`/`team` conditions resolve as missing → locked with `is:false`, same fail-closed contract as recipe machines). **No owner still applies stage locks.** Feedback messages fire only when a player subject exists; world-stage-only contexts stay silent.

## Supported mods (summary)

| Mod id | Display name | Coverage | How |
|---|---|---|---|
| `irons_spellbooks` | Iron's Spells 'n Spellbooks | whole-spell player cast (cancel `SpellPreCastEvent`) + Inscription Table (server + client overlay) + Alchemist Cauldron + Arcane Anvil + Scroll Forge | event listeners (`SpellPreCastEvent` canceled when the stage lock matches, `InscribeSpellEvent`) + machine/menu mixins + screen overlay mixin — **1.21.1 only** |
| `ars_nouveau` | Ars Nouveau | glyph parts in a cast (block/strip) + Scribes Table scribing + spellbook save (server strip/refuse) + spellbook GUI validation (client) | event listeners (`SpellCastEvent`, `ScribesTableInteractEvent`) + `SpellContext.withSpell` strip + `PacketUpdateCaster` mixin + `GuiSpellBook` validator mixin — **1.21.1 only** |
| `arsmagicalegacy` | Ars Magica: Legacy | spell parts in a cast (whole-cast cancel; strip degrades) + Occulus learn (server) + Occulus tint (client) + Inscription Table survival take and creative give (server) | `SpellHelperImpl.cast` mixin wrapping the unposted `SpellCastEvent.Pre.isCanceled` check + fallback bus listener + `LearnSkillPacket` / `InscriptionTableCreateSpellPacket` / `InscriptionTableSlot.tryRemove` mixins + `SkillTreeTabRenderer` tint — **26.1.2 only** |

Vanilla (`minecraft`) has no spell system — no vanilla row here; recipe-level gating for spell *crafting* stays on [Stage-Recipes](Stage-Recipes).

## Reload commands

Same chain as every other stage type (no dedicated spell command): `/reload` (datapack listener), `/iska_lib_stage reload` and `/iska_lib_dev reload` (Library bootstrap chain), world start, and KubeJS soft reload (`server_scripts`) all refresh `stage_spell` rules.
