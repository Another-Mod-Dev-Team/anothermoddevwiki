# Configuration

Common config file: `another_dynamics-common.toml`; client config file: `another_dynamics-client.toml` (NeoForge configs).

Leave **`dev`** options off for players and production servers.

## `dev` — developer diagnostics

| Key | Default | Description |
|-----|---------|-------------|
| `000_filterSyncDebug` | `false` | Heavy filter mirror sync/push tracing (`[FILTER-DBG]`) |
| `001_ductTransitDebug` | `false` | Item transit cancel tracing on dedicated server (`[DUCT-TRN]`) |
| `002_ductRoutingDebug` | `false` | Routing cache / BFS diagnostics (`[DUCT-RTG]`) |
| `003_ductCacheDebug` | `false` | Network cache invalidation tracing (`[DUCT-CCH]`) |
| `004A_cableFacadesConfigSeed` | `true` | One-shot Cable Facades whitelist repair (`duct` + `project_duct`, strips legacy `another_dynamics:*`); then set false automatically |

## `logistics`

| Key | Default | Description |
|-----|---------|-------------|
| `100_ductGlobalStallDrainGuard` | `true` | When a duct’s item stall drain makes no progress, skip that duct for a few ticks (TPS-friendly). `false` keeps only the finer per-face throttle. |

## `rays` — client config

Beam visuals are built-in: energy/heat/Unknown Flux rays always render as translucent square-section beams (tint comes from the duct JSON `ray_color`; thickness 0.20 blocks). The legacy particle render styles have been removed.

| Key | Default | Description |
|-----|---------|-------------|
| `010_rayTtlTicks` | `30` | Client ray lifetime in ticks (`another_dynamics-client.toml`). While a flow keeps re-sending paths the beam stays at full alpha; when the flow stops it fades out over the last 5 ticks. `0` disables ray rendering entirely (no beams). |

## `energy_conversion`

Fallback rates for auto-surge energy forms (see [Declare Duct](Declare-Duct#auto-surge-auto_surge)). Only consulted for ducts whose JSON declares the form in `auto_surge`, and only when the source mod exposes no rate of its own.

| Key | Default | Description |
|-----|---------|-------------|
| `500_zapsFeRateFallback` | `4` | FE per Zaps when FTB IC does not expose `ZapFEConversion.rate()`. |

## Balance

Rates, quantities, Sequential Stacks, filter banks, module effects, and feature locks are **not** in this config — use datapacks:

- [Declare Duct](Declare-Duct)
- [Declare Module](Declare-Module)

Restart is not required for datapack balance after `/reload`. Config changes that affect `dev` / `logistics` follow NeoForge common-config reload rules (typically restart or config reload if your environment supports it).
