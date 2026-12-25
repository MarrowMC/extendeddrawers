# Changelog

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
