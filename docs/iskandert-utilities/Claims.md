# Claims (Iskandert's Library)

[← Home](Home)

**Since Library `1.16.0.0.0`.**

## What this system does

Library systems query claims through one API (`ClaimQueries`): a position is protected if **any** integrated source covers it (OR). Admin claims never replace external claims.

Two families:

1. **External claims** — FTB Chunks, Open Parties and Claims, Ember's Teams and Claims, YAWP. The Library **respects** them. It does not copy them and does not draw them on other maps.
2. **Admin internal claims** — created only by operators. There are **no player claims**. Enforcement is off until `internalClaimsEnabled` is true.

Maps, when integrated, show **only Library admin claims**. They are not a bridge that paints FTB / OPAC / Ember claims onto JourneyMap, Xaero, or Atlas.

## Config (`iska_lib-common.toml`, section `claims`)

| Key | Default | What it does |
|-----|---------|----------------|
| `internalClaimsEnabled` | `false` | When false, stored admin claims are not enforced. |
| `adminChunkloadEnabled` | `false` | When false, admin claims never force-load chunks. |
| `maxAdminChunkloads` | `0` | Cap on force-loaded chunks across admin claims when chunkload is enabled. |
| `mapOverlaysEnabled` | `true` | When true, clients draw **Library admin claims** on JourneyMap, Xaero World Map / Minimap, FTB Chunks large map / minimap, and Ember's Atlas. External claims are never copied onto those maps. |

| `explosionGriefExternalClaims` | `false` | When false, Library progressive explosions do not break blocks or damage entities in **external** claims (FTB Chunks, OPAC, Ember, YAWP local regions). When true, those explosions may grief external claims. Admin claims still follow their own flags. |
| `explosionGriefFtbClaims` | `false` | Legacy alias of the key above. Grief is allowed when **either** key is true, so old configs keep working. Prefer `explosionGriefExternalClaims`. |

## Explosions and claims

| Case | Default | Bypass |
|------|---------|--------|
| Library explosion vs **external** claim | Blocks skipped **and** entity damage skipped while the entity stands in the claim. | Config `explosionGriefExternalClaims` / legacy `explosionGriefFtbClaims` true, **or** per-explosion `bypass_claims=true`. |
| Library explosion vs **admin** claim | Uses `protectLibraryExplosions` (default true). Requires `internalClaimsEnabled`. | Per-explosion bypass, or set the claim flag to false. External grief config does **not** disable admin flags. |
| Vanilla explosion vs **admin** claim | Uses `protectVanillaExplosions` (default true): affected blocks and entities inside the claim are removed from the detonation list. | Set the claim flag to false. |
| Vanilla explosion vs **external** claim | Left to the other mod's own protection. | — |

`/iska_lib_explosion start … <break_unbreakable> [x y z] [bypass_claims]` — `bypass_claims` default **false**. `createExplosion(..., bypassClaims)` matches the command.

## External claims

The Library **respects** these mods. It does not copy their claims, edit them, or redraw them on other maps. A position is claimed if **any** integrated source covers it (OR), including an admin claim.

| Mod id | Display name | Query | What is treated as claimed |
|--------|--------------|-------|----------------------------|
| `ftbchunks` | FTB Chunks | chunk owner / claimed-chunk manager | The whole chunk column when FTB reports a claim. |
| `openpartiesandclaims` | Open Parties and Claims | `getServerClaimsManager().get(dimension, pos)` | The chunk when OPAC returns a claim (owner = player UUID). |
| `embersteamsandclaims` | Ember's Teams and Claims | `ClaimStore.get(dimension, chunk)` | The chunk when Ember has a claim (owner = team UUID). Requires `embersrestrictionslib` at runtime. |
| `yawp` | Yet Another World Protector | `RegionManager` → dimension API `hasRegionAt` | The block when it sits in a **local** YAWP region. Dimensional / global regions alone do **not** count. Owner key = region name. |

### What external respect does not do

- Does not grant or revoke claims in those mods.
- Does not evaluate YAWP flags, OPAC player configs, or Ember exemptions. Presence of the claim / local region is enough for Library queries.
- Does not show those claims on JourneyMap / Xaero / FTB map / Atlas. Each claim mod keeps its own map overlay.

## Admin command

`/iska_lib_claim` requires OP level 2. Another Stages mirrors the same tree as `/another_stages claim`. There is no player claim command. Coordinates use the **dimension of the command source**. Tab completion suggests existing **claim ids** on `remove` / `info` / `flag` / `rule` / `modify`, **stage rule ids** on `rule` / `create … rule` / `modify … rule` when Another Stages is installed, and **color names / hex examples** on `color`. Create does **not** suggest ids that already exist.

Each create coordinate is an **integer** or **relative** `~` / `~N` (same idea as vanilla `~`). Tab completion fills **one axis at a time**:

| Look | `box` block axes | `chunk` axes | `cubic` axes |
|------|-------------------------------|--------------|--------------|
| Looking at a block | That block's X / Y / Z | Chunk X / Z of **that looked-at block** (`block >> 4`). You still have to look at a block; the player's current chunk is not used for the suggestion. | 16×16×16 cube X / Y / Z of that block (`block >> 4`). |
| Not looking at a block | `~` | `~` | `~` |

`~` resolves against the **command source** position: block coord for `box`, chunk index for `chunk`, cube index for `cubic`. `~2` adds 2 in that same space. Completion does **not** fall back to the player's feet or current chunk when nothing is targeted.

| Subcommand | Arguments / types | Default | What it does | Combines with | Side effects | Does not |
|------------|-------------------|---------|----------------|---------------|--------------|----------|
| `create <id> chunk <x1> <z1> <x2> <z2> [color <value>]` | `id` word; four **chunk** coords (int or `~`/`~N`); optional color | new claim flags below; color = id-hash | Full-height columns from chunk `(x1,z1)` to `(x2,z2)`, inclusive. Order of corners does not matter. Optional trailing `color` stores the overlay color. | Stored even if `internalClaimsEnabled` is false. | Saved immediately on the overworld SavedData; queries see it on the next lookup. Clients receive the color on the next claim sync. | Does not claim in other mods. Does not span dimensions. Does not take block Y. |
| `create <id> box <x1> <y1> <z1> <x2> <y2> <z2> [color <value>]` | six **block** coords (int or `~`/`~N`); optional color | same flags; hash color | Inclusive block AABB. | Same store as chunk claims. Overlap with another admin claim is allowed (OR). | Same as chunk create. | Does not convert to chunks internally for containment (chunkload still covers every touched column). |
| `create <id> cubic <x1> <y1> <z1> <x2> <y2> <z2> [color <value>]` | six **16×16×16 cube** coords (int or `~`/`~N`); optional color | same flags; hash color | Inclusive cube range. Map overlays use the XZ chunk footprint of those cubes. | Only accepted if `bettercubicchunks` or `chunks3` is loaded. | Same as chunk create. | On vanilla worlds without a cubic engine the command fails with a cubic-unavailable message. |
| `remove <id>` | existing id | — | Deletes the claim immediately. | Chunkload is refreshed. | Force-loads from that claim are dropped. | Does not delete overlapping external claims. |
| `list` | none | — | Prints every stored claim, including `color=#RRGGBB` and `mapVisible`. | Works with enforcement off. | Chat only. Operators still see claims whose maps are hidden. | Does not list FTB / OPAC / Ember / YAWP claims. |
| `info <id>` | existing id | — | Prints one claim, including color and `mapVisible`. | — | Chat only. | Fails if the id is unknown. |
| `get` | none | — | Prints the ids of Library admin claims that contain the **command source** block position. Overlaps list every matching id. | Uses the source dimension. Works with enforcement off. | Chat only. | Does not print FTB / OPAC / Ember / YAWP claims. Fails when no admin claim covers the position. |
| `show` / `show <true\|false>` | optional boolean; omitted = toggle | show-hidden **off** | OP player toggle: when on, that admin's maps also receive claims that Another Stages marked `visible: false`. | Requires a player source. Stored on the player (`iskautils.claimShowHidden`) and survives relog. | Resyncs that player's claim overlay immediately. | Does not change the rule. Does not reveal hidden claims to non-operators. Console / command blocks fail. `show false` turns the extra view off. |
| `flag <id> <flag> <true\|false>` | flag name + boolean | flags keep previous value | Sets one flag. Effect is realtime. | See flag table. | Chunkload refresh after `chunkloaded` / `chunkloadable`. Tab suggests existing claim ids. | Unknown flag names fail. |
| `modify <id> color <value>` | existing id + hex or name | hash color until set | Stores the overlay color used by JourneyMap, Xaero, and the FTB minimap. | Same parser as create `color`. | Syncs clients immediately. | Does not change flags, geometry, or stage rules. |
| `modify <id> <flag> <true\|false>` | same as `flag` | flags keep previous value | Same effect as `flag`. `flag` remains valid. | See flag table. | Same as `flag`. | Unknown flag names fail. |
| `modify <id> rule <ruleId>` / `modify <id> rule clear` | same as `rule` | no bind | Same command bind as `rule`. `rule` remains valid. | Wins over JSON/Kube binds. | Persisted as `stageRule`. | Fails without Another Stages. |
| `create <id> rule <ruleId> chunk\|box\|cubic … [color <value>]` | claim id + rule id + shape coords; optional color | empty `stageRule` on plain create | Creates the volume and binds an Another Stages lock rule. Optional trailing `color`. | Rule must already be loaded from AS JSON/Kube. | Saved immediately. | Fails without Another Stages or if the rule id is unknown. Does not define the rule. |
| `rule <claimId> <ruleId>` | existing claim id + rule id (`:` allowed) | no bind | Command bind. Wins over JSON/Kube binds on that claim. | Stage lock docs: Another Stages Stage-Claims. | Persisted as `stageRule` on the claim. | Fails without Another Stages. Does not create the rule. |
| `rule <claimId> clear` | existing claim id | — | Clears the command bind. JSON/Kube binds apply again. | — | Realtime. | Does not delete the claim. |

Duplicate `create` with the same `id` is rejected.

Flags (defaults at create):

| Flag | Default | What it does | Combines with | Does not |
|------|---------|----------------|---------------|----------|
| `protectVanillaExplosions` | `true` | Vanilla explosions skip blocks in this claim when `internalClaimsEnabled` is true. | OR with other overlapping admin claims. | Does not change external-mod explosion rules. |
| `protectLibraryExplosions` | `true` | Library progressive explosions skip this claim when enforcement is on. | OR with `ClaimQueries.protectsExplosions`. | Does not by itself skip entity damage (see explosion config / bypass). |
| `chunkloaded` | `false` | Force-load covered chunks when `adminChunkloadEnabled` is true, up to `maxAdminChunkloads` (`0` = load nothing). | `chunkloaded=true` bypasses `chunkloadable`. | Does nothing while chunkload config is off. |
| `chunkloadable` | `true` | Stored on the claim. `/iska_lib_claim flag` can set it. Library admin force-load uses `chunkloaded`, not this flag. | Ignored when `chunkloaded` is true. | Library does **not** deny other force-load sources with this flag. |

Library admin claims are the world-area system: create/list/flag volumes with `/iska_lib_claim` or `/another_stages claim`, draw them on maps, chunkload them, and apply explosion flags. The Library itself does **not** deny break / place / use inside a claim. Stage interact / explosion locks are Another Stages [Stage-Claims](#/another-stages/Stage-Claims) bound to the claim id. Without those rules (or without Another Stages) the claim keeps Library defaults.

`internalClaimsEnabled` default `false`: claims can be created and listed, but `ClaimQueries` ignores them until the flag is true.

## Color

| Input | Default | What it does | Combines with | Side effects | Does not |
|-------|---------|--------------|---------------|--------------|----------|
| omitted on create / missing NBT `color` | id-hash RGB (`80 + hash bits`) | Old worlds keep the previous automatic overlay color. | Hash is derived from the claim id only. | Maps use the hash until a color is stored. | Does not persist a hash until you set a color. |
| `#RRGGBB` / `RRGGBB` / `0xRRGGBB` | — | Sets RGB. Optional alpha `#AARRGGBB` / 8 hex digits is stored; map fill still applies its own overlay alpha. | Replaces any previous stored color. | JourneyMap stroke/fill, Xaero chunk highlight, FTB minimap rectangle. | Does not accept CSS names outside vanilla formatting / dye names. |
| name (`red`, `blue`, `dark_red`, `light_blue`, …) | — | Resolves `ChatFormatting` first, then `DyeColor`. Case-insensitive. `_` and `-` are equivalent. Alias `dar_red` = `dark_red`. | Same stored ARGB as hex. | Tab suggests names and two hex examples. | Does not change containment or stage locks. |

`list` / `info` print `color=#RRGGBB` of the resolved color (custom or hash) and `mapVisible=true|false`. `mapVisible=false` means Another Stages hid that claim from map overlays. Chat list still shows the claim to operators.

## Maps (admin claims only)

The server syncs stored admin claims to clients (id, shape, dimension, bounds, color). Maps draw **only** those Library claims.

Default: every stored admin claim is visible on maps. A claim that belongs to an Another Stages lock rule stays visible unless that rule or bind sets `visible: false`. Hidden claims are omitted from the client sync for everyone except an operator who ran `/iska_lib_claim show` (or `/another_stages claim show`). See [Stage-Claims](#/another-stages/Stage-Claims) for the `visible` field.

| Mod id | Display name | How | Coverage |
|--------|--------------|-----|----------|
| `journeymap` | JourneyMap | API v2 `PolygonOverlay` | Fullscreen map and minimap polygons for chunk / box / cubic admin claims. Chunk and cubic claims use exclusive far edges (`blockMax + 1`) so a one-chunk claim covers the whole 16×16 column. Cubic overlays draw the XZ footprint; containment still uses the Y cube slice. Optional client dep. JourneyMap 6 versions as `{minecraft}-{journeymap}` (`1.21.1-6.0.10`, `26.1.2-6.0.12`); Library accepts `[1.21.1-6.0.0,)` on 1.21.1 and `[26.1.2-6.0.0,)` on 26.1.2. A bare `[6.0.0,)` rejects the 1.21.1 build. |
| `xaeroworldmap` | Xaero's World Map | Native chunk highlighter (mixin into the highlighter registry, skipped if the mod is absent) | Chunk-column highlight + claim id tooltip. Chunk and cubic claims highlight every covered chunk in full. Box claims appear as the chunks they touch. Fill uses the claim color packed for Xaero (alpha in the low byte). After every claim sync the Library clears Xaero region highlight hashes so overlays appear even if a region was hashed before the packet arrived. Region hash includes bounds and color so `modify` can change the overlay. |
| `xaerominimap` | Xaero's Minimap | Same highlighter path | Same as world map. After claim sync the minimap highlight handler is asked to redraw. |
| `ftbchunks` | FTB Chunks | **26.1.2:** minimap layer API plus a mixin on the large-map panel. **1.21.1:** mixins on the large-map panel and the HUD minimap renderer (skipped if FTB Chunks is absent). | Exact XZ rectangles for chunk / box / cubic admin claims on the **large map** and the **minimap**, same exclusive far edges as JourneyMap (`blockMax + 1`). Cubic overlays draw the XZ footprint. Fill uses the claim color. Hover on the large map shows the claim id when the hovered chunk overlaps the claim. The FTB client API has no large-map polygon draw, so the Library paints after the region panel. On 1.21.1 there is no minimap layer API, so the HUD mixin redraws the same rectangles. Honours Library `mapOverlaysEnabled`. Optional client dep. |
| `embersatlas` | Ember's Atlas | Mixin into Atlas 1.2.1 world-map and minimap renderers (skipped if the mod is absent) | Exact XZ rectangles for chunk / box / cubic admin claims, same exclusive far edges as JourneyMap (`blockMax + 1`). Cubic overlays draw the XZ footprint. Fill uses the claim color; hover shows the claim id when the hovered chunk overlaps the claim. Works **without** Ember's Teams and Claims: Atlas claim drawing otherwise stays inactive. If Teams and Claims is present, Ember claims stay on Atlas's own overlay and Library claims are added on top. Honours Library `mapOverlaysEnabled` and Atlas `claimsOnWorldMap` / `claimsOnMinimap`. Optional client dep. |

### What maps do not do

- Do not draw FTB / OPAC / Ember claims on JourneyMap, Xaero, Atlas, or FTB Chunks.
- Do not replace each claim mod's own map overlay.
- Xaero highlights whole chunks; JourneyMap, Ember's Atlas, and FTB Chunks follow the exact box. Chunk and cubic JourneyMap / Atlas / FTB overlays cover the full chunk column on XZ.

## What it does not do

- Players cannot claim land through the Library.
- The Library does not display another mod's claims on a third-party map.
- Cubic claims are refused when no cubic engine is present.
