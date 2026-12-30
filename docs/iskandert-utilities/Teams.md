# Teams (Iskandert's Library)

[← Home](Home)

Shop teams and **team stages** live in the Library (introduced with the Shop in **Utilities `1.23.0.0.0`**, moved to **Library `1.0.0.0.0`** on split, FTB Teams sync in **`1.1.0.0.0`**, external provider priority updated in **`1.16.0.0.0`**). External team mods are optional providers.

## What this system does

Resolves the player's team from an ordered list of external providers, then maps that team onto the Library shop-team / team-stage key. Internal `/iska_lib_team` teams stay available when no external provider has a team for that player.

This page does **not** document claim protection. See [Claims](Claims).

## Config (`iska_lib-common.toml`)

| Key | Default | What it does |
|-----|---------|----------------|
| `teamProviderPriority` | `["ftbteams", "openpartiesandclaims", "embersteamsandclaims"]` | Walks top to bottom. Uses **only the first loaded provider that has a team for that player**. If that provider is loaded but the player has no team there, the next id is tried. Never syncs two external providers at once. Unknown ids are ignored. |
| `ftbTeamsSyncEnabled` | `true` | When `false`, the `ftbteams` provider is skipped even if it is first in the list. Other providers still follow the list. |

Internal Library teams are always **subordinate** to the chosen external provider: if a provider snapshot exists, that key wins over a previously stored internal mapping.

## Provider ids

| Id | Mod id | Notes |
|----|--------|--------|
| `ftbteams` | `ftbteams` | Existing FTB Teams sync. FTB Library alone is not enough. |
| `openpartiesandclaims` | `openpartiesandclaims` | OPAC party membership (`getPartyByMember`). A personal / missing party counts as “no team” and the next provider is tried. |
| `embersteamsandclaims` | `embersteamsandclaims` | Ember party membership. Personal teams are ignored. Requires Ember's Restriction Lib (`embersrestrictionslib`) at runtime. |

## What it does not do

- Does not merge two parties from two mods into one Library team.
- Does not create player-facing claim tools.
- Does not replace `/iska_lib_team` commands for packs that run without any external team mod.

## Commands

`/iska_lib_team` is unchanged. See [Home](Home#iska_lib_team).
