# Changelog

## 2026-12-26 v0.0.3

### Highlights

- Removed `WorldWrite` calls from `on_shutdown` so closing a world or quitting Minecraft no longer logs `SVC_ERR_DENIED` warnings (verified on Marrow `v0.3.9`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`).

### Lifecycle & Reliability

#### Bug fixes

- Stopped calling `WorldWrite.set_block_mining`, `WorldWrite.item_set_runtime_props`, and `WorldWrite.port_unregister` inside `on_shutdown` (`HOOK_SHUTDOWN` runs outside the server-hook domain, where `set_block_mining` and `item_set_runtime_props` are rejected with `SVC_ERR_DENIED`). The host clears runtime overrides and `PortBus` state automatically on unload and shutdown; `on_shutdown` now drops `marrow.WorldWrite` from its `needs` clause, clears local tracked ports and session UI state, marks runtime overrides dirty for the next load, flushes pending config saves, and releases GPU resources.

## 2026-12-26 v0.0.2

### Highlights

- Fixed item-conservation failures found by `marrow fuzz` when breaking drawers under full command rings or rejected host drop and metadata-intern calls (verified on Marrow `v0.3.9`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`).
- Declared `include_c_tags: true` in `marrow.blood` so `#c:shulker_boxes` is always bundled for `t4_upgrade` and recursion checks.

### Storage & Conservation

#### Bug fixes

- Switched drawer and refund drops to lossless `WorldWrite.drop_item_ex` (full 64-bit item hash and `meta_id`, no 28-bit folding) and checked every drop and `component_intern` return value.
- Cancelled cancellable drawer breaks (`single_drawer`, `double_drawer`, `quad_drawer`, `compacting_drawer`) before removing the block, unregistering `PortBus`, or suppressing vanilla drops when `drop_item_ex` or `component_intern` fails.
- Added a persisted `pending_drops` retry queue (`EDW1` v2 when non-empty; backward-compatible with `EDW1` v1) drained on `on_server_tick` so partial `drawersDropContentsOnBreak` spills, overflow past the per-call chunk limit, and non-cancellable (`EV_FLAG_COMMITTED`) removals of non-empty drawers never void items, upgrades, or limiters.
- Committed left-click extractions (standard, compacting, and shadow drawers) only for the exact count actually delivered to the player's inventory or dropped, preventing item loss when both `set_player_slot` and `drop_item_ex` fail.
- Guarded `set_player_slot`, `hk_give_or_drop`, empty-hand sneak-right-click, and `copy_limiter` crafting against opaque `META_ID_INVALID` stacks so they are never overwritten or treated as empty.
- Mirrored Blood-range `meta_id`s before committing `.PortIo` extractions, refunded any shortfall on `shadow_drawer` and `access_point` inserts, cleared per-player echo guards and rate counters on disconnect, and re-marked saves dirty if `Save.save_blob` fails.

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial Marrow port of Extended Drawers `5.3.0-mc.26.4.1` (`316753d5`) for standalone vanilla Minecraft `26.4.1`, written from scratch in Blood (requires Marrow `v0.3.9+` / post-`v0.3.8` `main` `30d416ce+`).
- Full functional parity across all 7 blocks, 16 items, 15 recipes, compacting ladders, drawer networks, shadow drawers, Creative breaking modes, runtime `allowRecursion`, both native GUIs, both built-in optional resource packs, and 6 localizations.

### Storage & Networks

#### Improvements

- Added all 7 blocks (`single_drawer`, `double_drawer`, `quad_drawer`, `compacting_drawer`, `shadow_drawer`, `access_point`, `connector`) with 12-way `face` and `facing` placement and all 9 standalone items.
- Added automatic bidirectional 3x3/2x2/1x1 compacting ladders plus reloadable `compression_overrides` (`clay`, `glowstone`).
- Added cycle-safe connected-component drawer networks with `none`, `simple`, and `smart` caching modes, `access_point` majority-vote toggles, and `shadow_drawer` filtered views without double-counting.
- Added dynamic `PortBus` (`.PortIo`) support for hoppers, droppers, and cross-mod storage (verified with Tom's Simple Storage) plus analog comparator signals.
- Added `MCP1` contents preservation on break (including embedded external `MCP1` patches for enchanted and renamed items), `drawersDropContentsOnBreak`, and `dropDrawersInCreative`.
- Added per-face Creative breaking overrides (`Break`, survival-speed hold-to-mine `Mine`, and `No break`) via `WorldWrite.set_block_mining` (`MINING_FLAG_CREATIVE_*` and `MINING_FLAG_KEEP_HARDNESS`).
- Added runtime `allowRecursion` toggling for vanilla shulker boxes and bundles via `WorldWrite.item_set_runtime_props` (`ITEM_RT_*_CONTAINER_NEST`) and third-party non-nestable item blocking via `ITEM_FLAG_NO_CONTAINER_NEST` (while keeping empty Extended Drawers storable inside drawers).
- Added all 14 shaped recipes (including `t4_upgrade` using `#c:shulker_boxes`) and the `copy_limiter` custom crafting recipe preserving the original set limiter as remainder.

#### Bug fixes

- Used saturating 64-bit arithmetic for drawer and compacting capacities so `creative_upgrade` on a compacting drawer cannot overflow.
- Checked item equality before `duping` when recalculating `shadow_drawer` counts so unrelated duping drawers do not display infinity.
- Included installed limiters and duping mode in `compacting_drawer` emptiness checks and checked `isFront` for `shadow_drawer` hide toggles on floor and ceiling placements.

### Rendering, UI & Commands

#### Improvements

- Added world-lit 3D front-face rendering for all 12 orientations: items, counts (yellow when full, `∞` when duping), configurable modifier/upgrade/limiter icons, and `drawer_hidden_overlay`.
- Added native `EditLimiterScreen` and 31-option `ConfigScreen` (with live 3-drawer layout and icon previews), plus `OPEN_CONFIG` integration and normal/`Shift` item tooltips.
- Added Brigadier-registered `/extended_drawers {reload,config}` and `/drawercache <pos> {print,check,update [force]}` commands.
- Bundled optional built-in resource packs `ED: Alternative Textures` and `ED: Programmer Art` and all 6 upstream localizations.

### Credits

- Thanks to MattiDragon (original author), Sea_Kerman, LordDeatHunter (alternative textures), and the upstream Extended Drawers translators. This is an unofficial Marrow port and is not affiliated with or endorsed by the upstream authors.
