# Stage Generator

[← Home](Home)

In-game GUI that **builds stage restrictions** (items / recipes / blocks / GUIs / claims / dimensions) and **writes them to fixed files** on the server game directory (JSON under Library datapack roots, or KubeJS scripts). Ready drafts **autosave** silently; closing shows a reload hint (Shop-style).

| Feature | Since |
|---------|--------|
| Stage Generator GUI + `/edit` | Another Stages 1.0.0.0.0 |
| HOME hub (format switch + area buttons) | Another Stages 1.0.0.0.0 |
| Nested matcher / stage / string entries (Shop-like) | Another Stages 1.0.0.0.0 |
| Matcher entry Shop calibrator `← [slot] →` (id / #tag / @mod from ghost) | Another Stages 1.0.0.0.0 |
| Inventory UI on matcher-entry (player inv + calibrator ghost) | Another Stages 1.0.0.0.0 |
| Off-screen active inv slots so JEI/EMI/REI stay open | Another Stages 1.0.0.0.0 |
| Stage id EditBox + Tab autocomplete | Another Stages 1.0.0.0.0 |
| Bottom action bar; full-width content | Another Stages 1.0.0.0.0 |
| Autosave when Ready (no Save/Copy); silent write | Another Stages 1.0.0.0.0 |
| Close reload hint (`/reload`, `/iska_lib_dev reload`) | Another Stages 1.0.0.0.0 |
| List search bars; ESC/inventory blocked while EditBox focused | Another Stages 1.0.0.0.0 |
| Centered **300×240** (no leftPos shift for recipe viewers) | Another Stages 1.0.0.0.0 |
| Incomplete reason in red above Done; no restriction-id field in editor | Another Stages 1.0.0.0.0 |
| KubeJS Entry-N round-trip (load + rewrite whole category file) | Another Stages 1.0.0.0.0 |
| Known stages catalog (Tab autocomplete; JSON / Kube export) | Another Stages 1.0.0.0.0 |
| ITEM: `bundle_pickup` 3-state, `case_armor` / `case_curio`, curio runtime rows | Another Stages 1.1.0.0.0 |
| Claims tab (`stage_claim`, named rules + binds) | Another Stages 1.1.0.0.0 |
| Dimensions tab (`stage_dimension`, `fallback`) | Another Stages 1.1.0.0.0 |

---

## Open command

Permission level **2+**, player only.

| Command | When |
|---------|------|
| `/another_stages edit` | Always (AS). |
| `/iska_lib_stage edit` | Only if Another Stages registered `StageEditHooks`. |

Single Menu `another_stages:stage_generator` (**300×240**, centered). SubViews of one screen — no nested menus. ACM styling; not shop textures.

---

## UX model

- Form / list use **full panel width** (`LIST_X` … `LIST_RIGHT` ≈ `GUI_WIDTH - 8`). There is **no** empty side column reserved for actions.
- **New / Delete / Done** sit on a **bottom action bar** (no Save/Copy/Edit — rows open on click).
- Ready drafts autosave to disk silently; Incomplete drafts stay session-only until Ready.
- Nested flow: **list → single entry + Done**.
- Dry UI: no “how to click” banners. Labels only when they add info (Incomplete reason above Done, Tab autocomplete on stage ids).
- Restriction **id is never shown or edited** for ITEM / RECIPE / BLOCK / GUI (Kube `.id()` is optional and omitted; JSON keeps a silent merge id under the hood).

---

## Layout and recipe viewers

| Rule | Behavior |
|------|----------|
| Centering | GUI is centered at 300×240. **Do not** shift `leftPos` to make room for JEI. |
| Full width | Content (form / scroll list) uses the full inner width. Actions are **not** a right column. |
| Bottom bar | When inventory UI is hidden, list/form end above `BOTTOM_BAR_Y`; New/Done/… are a bottom row. |
| Inventory UI | Drawn **only** on matcher-entry: player inventory at the bottom + Shop-style calibrator ghost in the form row (`← [slot] →`). **Done** sits beside the inventory (`SIDE_BTN_*`). |
| JEI / EMI / REI | Stay fully open beside the GUI. Container slots are **always active** and permanently parked off-screen (`-10000`; `Slot.x/y` are final in 26.x). On matcher-entry the screen **draws and clicks** calibrator ghost + player inv at the visual coordinates. No `leftPos` shift, no JEI exclusion that compresses the panel. |
| Ghost drop | JEI/EMI/REI drag into the calibrator slot works only on matcher-entry. |

---

## Navigation

```
Prefer (optional)
  → HOME (format + area buttons + Known stages)
    → Known stages (list) → entry (type + id) → autosave catalog file
    → Browse (search + list; bottom New/Delete/Done; click row to edit)
      → ENTRY_EDIT (full-width form + bottom Done; autosave when Ready)
        … nested …
  → HOME Done/ESC → Close reload hint → Close
        → Matchers / Exclude / Inputs / Blocked items (list)
          → Matcher entry (← [slot] → calibrator + inv; Done beside inv)
        → Stages list
          → Stage entry (EditBox + Tab suggest)
        → Tooltips / Recipes / Menus /Slots / … (list)
          → String entry (EditBox + Done)
        → Cases (fixed toggles + bottom Done)
        → Curio runtime (equip / unequip stage rows)
```

### Done (single exit control)

Each nested view has **Done** on the bottom bar (or beside inv on matcher-entry) to go up. No spare `Back` buttons in scroll content.

### HOME

Format switch JSON ↔ KubeJS + buttons Items / Recipes / Blocks / Guis / Claims / Dimensions. Path warning for the active export root. No inventory UI.

### Browse

Restrictions of the chosen category; **search** bar filters by summary (first matcher / recipe target / menu / stage). Bottom **New / Delete / Done** (no Edit — open a row by clicking it). Rows: icon + summary + Ready/Incomplete. Open loads the on-disk file for the active format (JSON or Kube) so entries are editable, not append-only.

### Search

Browse, matcher lists, stages list, and string lists (tooltips / recipes / menus / slots / …) have a search box above the list (`contains`, case-insensitive). Query clears when changing view.

### EditBox / ESC / inventory key

While any form EditBox (including search) is focused: **inventory key** does not close the GUI; **ESC** only unfocuses the box (does not navigate/close). Same idea as Shop `MachineGuiInput`, implemented locally in AS.

### ENTRY_EDIT

Fixed form (columns) + nav buttons with counts, **full width**. **Never** shows inventory UI. **No restriction-id field** on ITEM / RECIPE / BLOCK / GUI.

When Incomplete: a **red** reason line sits **immediately above** the bottom **Done** bar (what is still missing: stage, matchers, cases, mimic, …). When Ready: no red line; the draft **autosaves** silently (no Save/Copy, no chat spam). Leaving the editor (Done / ESC) also autosaves when Ready.

### Close / reload hint

Leaving HOME (Done or ESC) shows an **Apply changes** screen (Shop-style) explaining `/reload` and `/iska_lib_dev reload` (and KubeJS script reload when that export mode is used). **Close** exits the GUI.

### Matchers (and Exclude / Inputs / Blocked items)

List of `item` / `#tag` / `@mod` strings with search. Bottom New / Delete / Done. Open a row → matcher entry.

**Matcher entry:** Shop-style calibrator row `← [slot] → [EditBox]` (same pattern as ShopEdit resource selector / Deep Drawer filter variants):

1. Drop an item into the **slot** (from player inv or JEI/EMI/REI) — that stack is the calibrator.
2. Variants are built from the stack: plain **item id**, every **`#tag`** that contains it, then **`@mod`** when the namespace is not `minecraft`.
3. **← / →** cycle those variants into the EditBox (and the matcher string). Typing in the box still works for hand-written values.
4. Player inventory is always shown on this view; **Done** sits beside it.

Booleans use a **true/false** chip (green / **red**). Multi-mode fields (consequence, recipe viewer, stage type) cycle with left/right click.

**Priority** (ITEM / RECIPE / BLOCK / GUI / DIMENSION): integer EditBox on the entry editor (default `0`). Higher wins when several rules overlap — see [Overlapping-Restrictions](Overlapping-Restrictions). Exported as JSON `priority` / Kube `.priority(n)` when non-zero. CLAIM drafts have no priority field: overlapping claim binds lock when **any** matching bind is locked.

### CLAIM: lock rule, optional Library claim id, message, visible

These fields live on the **CLAIM** form only. The lock rule id is required. The Library claim id is optional so a draft can define a named rule that is not bound to any volume.

| Control | Default | Accepted | What it does | Combines with | Side effects | Does not |
|---------|---------|----------|--------------|---------------|--------------|----------|
| Lock rule id | empty | string | Required. Named AS lock rule id. | With an empty claim id this draft **is** the rule. With a claim id this draft **binds** that claim to the rule. | JSON rule-only objects use this value as `id`. Kube rule-only entries call `event.claims.rule(id)`. | Does not create a Library volume. Missing id = draft Incomplete. |
| Stages | empty | stage rows | Interact conditions of a **rule-only** draft. | Required when claim id is empty. Ignored on a bind draft: the named rule owns the stages. | Exported on rule-only JSON/Kube. | Does not apply to a bind that already points at a rule. |
| Library claim id | empty | Library claim id word | Optional volume bind. | Empty = rule-only export. Filled = bind of that claim to the lock rule id. | JSON `claim` + `rule`, or Kube `restrict().claim().rule()`. | Does not create the claim. Does not take coordinates. A missing runtime claim means the bind does not match. |
| Lock message (optional) | empty | lang key or literal | JSON `message` / Kube `.message('…')`. | Written on the rule-only object. A bind draft may still write `message`, but evaluation uses the named rule's message because the generator always exports `rule`. | Empty omits the field so a rule uses `message.another_stages.claim_locked`. | Does not unlock the claim. Does not apply explosion rules (the generator has no explosion-stage fields). |
| Visible on maps | `true` | boolean chip | JSON `visible` / Kube `.visible(...)`. | Rule-only draft: applies to every claim bound to that rule. Bind draft: `false` hides that claim even if the rule is visible; `true` omits the field so the bind inherits the rule. | `false` writes `visible: false`. `true` omits the field (runtime default visible). | Does not change stage locks. Does not hide unbound Library claims. Admins reveal hidden claims with `/iska_lib_claim show`. |

JSON writes `stage_generator_claims.json` (`type: another_stages:stage_claim`). A rule-only object has `id` = lock rule id and **no** `claim`. A bind object has `claim` + `rule` and a silent merge `id`. Keep the named rule and the volume bind as **two drafts**. Filling a claim id on a saved rule draft writes a new bind and leaves the rule object in the file. Clearing the claim id on a bind draft rewrites that draft as the named rule and removes the old bind `id`. Kube writes `stage_generator_claims.js`: rule-only uses `event.claims.rule(id)`, binds use `event.claims.restrict().claim().rule()`. A Kube Entry is one or the other; converting an Entry replaces that Entry, so keep the named rule as its own Entry before you bind. Create the Library volume with `/iska_lib_claim` or `/another_stages claim` only when you bind. Full claim lock semantics: [Stage-Claims](Stage-Claims).

### ITEM: `bundle_pickup`, armor/curio cases, curio runtime

These fields live on the **ITEM** form only. They do not appear on recipe / block / GUI drafts.

| Control | Default | What it does |
|---------|---------|--------------|
| `bundle_pickup` chip (3-state) | `auto` (dynamic) | Cycles `auto` → `true` → `false`. `auto` omits the field so runtime uses the dynamic default (`true` when `can_pickup` is false, else `false`). `true`/`false` export JSON `bundle_pickup` and Kube `.bundlePickup(...)`. |
| Cases → Armor slots sweep | off | Adds `case_armor`. Export JSON `cases` + Kube `.caseArmor()`. `all` does not turn this on. |
| Cases → Curios slots sweep | off | Adds `case_curio`. Export JSON `cases` + Kube `.caseCurio()`. `all` does not turn this on. |
| Curio runtime table | empty | Equip/unequip rows (`stage`, `add`, `log`) for the draft’s **first matcher** item id. |

**JSON export:** ITEM rules stay in the usual `stage_item` file. When runtime rows exist, the generator also writes/merges a sidecar `stage_generator_curio_runtime.json` (`type: another_stages:curio_runtime`, `rules` array keyed by `target`). Removing every runtime row deletes that target from the sidecar.

**Kube export:** ITEM category file still uses `//Entry N` restrict chains. After the entries, each draft with runtime rows emits its own `event.curioRuntime(curio => { curio.target('<first matcher>')... })` block. `log: true` is written only when the row is not silent; `add` is written only when it differs from the method default (`true` on equip, `false` on unequip).

Reopening the generator reloads sidecar / Kube runtime rows onto the matching ITEM draft (first matcher = `target`). Runtime field semantics: [Stage-Curios](Stage-Curios). `bundle_pickup` / cases: [Stage-Items](Stage-Items).

### DIMENSION: stages, dimension ids, fallback, message

These fields live on the **DIMENSION** form only.

| Control | Default | Accepted | What it does | Combines with | Side effects | Does not |
|---------|---------|----------|--------------|---------------|--------------|----------|
| Stages | empty row | stage rows | Lock conditions. | Required for Ready. | Exported as JSON `stages` / Kube `.stages`. | Does not grant stages. |
| Dimensions | empty | registry ids (`minecraft:the_nether`) | Dimensions this draft locks. | Need ≥1 non-empty id. | JSON `dimensions` / Kube `.dimensions([...])`. | Does not accept tags. Stay timer / max visits are **not** generator fields — write them in Kube using [Stage-Dimensions](Stage-Dimensions#1-kubejs-preferred). |
| Fallback dimension | blank | one registry id EditBox | Optional return dim when origin is missing / locked / loop. | Independent of the message chip. | Non-blank: JSON `fallback` / Kube `.fallback('…')`. Blank: field omitted. | Not required for Ready. Not a list. Does not export timer / visits. Runtime semantics: [Stage-Dimensions](Stage-Dimensions). |
| Default dimension message | on | boolean chip | On: JSON writes `message.another_stages.dimension_locked` and Kube `.message(true)`. Off: custom lang key or literal. | Same message standard as GUI. | Action-bar on cancel / eject. | Blank custom text still resolves to the default at runtime. |

JSON writes `stage_generator_dimensions.json` (`type: another_stages:stage_dimension`). Kube writes `stage_generator_dimensions.js` with `event.dimensions.restrict()`. Full lock semantics: [Stage-Dimensions](Stage-Dimensions).

### String lists (Tooltips / Recipes / Recipe types / Exclude recipes / Menus / Menu types / Blocked slots)

Same nesting: list → **string entry** (EditBox + bottom Done). Blocked slots accept an integer string.

### Stages

List of `type | id | is`. Bottom New / Delete / Done. Open row → stage entry:

- cycle type player/world/team (left/right click)
- toggle `is` (true/false; red when false)
- **EditBox** for stage id with **Tab / Shift+Tab** autocomplete from `ClientStageCache` ∪ session ids
- No inventory UI; bottom Done

### Cases

Fixed toggle form + bottom Done. Full width, no inventory UI.

---

## Completion (Save gating)

| Category | Ready when |
|----------|------------|
| ITEM | ≥1 named stage; ≥1 matcher; ≥1 case (or cases all) |
| RECIPE | ≥1 named stage; ≥1 of outputs / recipes / types / inputs |
| BLOCK | ≥1 named stage; ≥1 block matcher; non-empty mimic |
| GUI | ≥1 named stage; ≥1 menu_type or menu |
| CLAIM | Lock rule id. If Library claim id is empty, also ≥1 named stage (rule-only draft). If claim id is set, the draft is a bind and stages are not required. |
| DIMENSION | ≥1 named stage; ≥1 dimension id. `fallback` optional. |

---

## Fixed write paths / load

Open GUI loads by export preference:

| Prefer | Load | Save / delete |
|--------|------|----------------|
| JSON | `stage_generator_*.json` under first `bootstrap.datapack_paths` | Merge/replace by silent `id`; delete by `id` |
| KubeJS | `kubejs/server_scripts/another_stages/stage_generator_*.js` | **Rewrite whole category file** in Entry-N format; delete by `//Entry` index |

### KubeJS file format (canonical)

```js
// # Warning! Don't Remove comments with # or this file can't be open by generator.
// # Dont' Remove This Line:
AnotherStagesEvents.restrictions(event => {

  //Entry 0
  event.items.restrict()
    .logicAnd()
    .stages([ ... ])
    .items([ ... ])
    ...

  //Entry 1
  ...

// # Dont' Remove This Line:
})
```

- One wrapper per file; many `//Entry N` bodies.
- ITEM / RECIPE / BLOCK / GUI / DIMENSION: **no** `.id(...)` (optional at runtime; generator never emits it).
- Save of one Ready draft: parse file → replace/append that entry → rewrite the whole file.
- Delete: remove that Entry index, renumber, rewrite.

JSON path: first `iska_lib` `bootstrap.datapack_paths` → `…/another_stages/load/stage_generator_*.json`.

---

## Known stages (Tab catalog)

HOME → **Known stages**: list of `{ stage_type, stage }` rows for command Tab autocomplete.

| Export preference | File |
|-------------------|------|
| JSON | `…/another_stages/load/stage_generator_known_stages.json` with `"type": "iska_lib:known_stages"` |
| KubeJS | `kubejs/server_scripts/another_stages/stage_generator_known_stages.js` calling `AnotherStages.registerStage(...)` |

| | |
|--|--|
| **What it does** | Registers ids in Library `StageCatalog` (typed) so `/iska_lib_stage add player …` Tab is not empty for script-only stages |
| **Does *not* do** | Does not grant stages; no `/register_stage` command |

See [Stage-Runtime — registerStage](Stage-Runtime#binding--registerstage-tab-catalog).

---

## What it does *not* do

- Does not apply restrictions live without reload.
- Does not write inside `.zip` packs.
- Does not expose a restriction `id` on ITEM / RECIPE / BLOCK / GUI / DIMENSION (Kube omits `.id()`; JSON id is silent merge-only). CLAIM rule-only drafts use the lock rule id as JSON `id` because runtime requires that id. Bind drafts keep a silent merge id.
- Does not export stay-timer or max-visit fields on DIMENSION. Those stay Kube scripts on [Stage-Dimensions](Stage-Dimensions#1-kubejs-preferred).
- Does not create Library claim volumes. The Claims tab can save a named lock rule with no claim id, or bind an existing Library claim id to that rule. Create the volume with `/iska_lib_claim` or `/another_stages claim` — see [Claims](#/iskandert-utilities/Claims) and [Stage-Claims](Stage-Claims).
- Does not hide, shrink, or leftPos-shift for JEI/EMI/REI.
- Does not show inventory UI outside matcher-entry.
- Does not use a separate Item/#Tag/@Mod type button — the calibrator slot + ← → provide those forms.
- Does not reserve an empty right column for actions (actions are bottom / beside inv).
- `DEF_*` / complex `when` — hand-write; see [Stage-Items](Stage-Items) (branch combination) and [Stage-Actions](Stage-Actions) / [Command Items](#/iskandert-utilities/Command-Items) / [Command Macros](#/iskandert-utilities/Command-Macros) (per-`if` indices).
