# Extended Drawers Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `extendeddrawers` (`MarrowMC/extendeddrawers`)
- **Resource namespace:** `extended_drawers` (exact upstream namespace)
- **Upstream:** `https://github.com/MattiDragon/ExtendedDrawers` (Modrinth `AhtxbnpG`, CurseForge `616602`)
- **Pinned branch / tag:** `26.4` / `5.3.0-mc.26.4.1` (Minecraft `26.4.1`)
- **Pinned commit SHA:** `316753d54dc355dbdef772f4a2bf92e65ee842ef`
- **License:** `Apache-2.0` (`LICENSE` blob `cdf9183f7d002f221e81730d126d81a35b491283`, no upstream `NOTICE`)
- **Target:** Standalone unmodified vanilla Minecraft `26.4.1` on Marrow `^0.3.8` (verified on post-`v0.3.8` `main` snapshot `30d416ce`, `SDK_SCHEMA_HASH = 0x001D17BC454B0E6D`; requires Marrow `v0.3.9+` / `30d416ce+`)
- **Parity status:** `100%` (`SHIPPED` in `v0.0.1`; `0` `todo`, `0` `blocked`, `0` stubs; `GAP-ED-01` and `GAP-ED-02` resolved via `MarrowMC/marrow#724`).

## Summary Counts

| Surface | Upstream `5.3.0-mc.26.4.1` | Implemented | Blocked |
|---|---:|---:|---:|
| Blocks | 7 | 7 (`MBSP`, `MBLX`, `BlockSound`, `MapColor`) | 0 |
| Block items | 7 | 7 (5 `DrawerItem` + 2 `BlockItem`) | 0 |
| Standalone items | 9 | 9 | 0 |
| Creative tab (`extended_drawers:main`) | 1 (16 items, icon `shadow_drawer`) | 1 (16 items, icon `shadow_drawer`) | 0 |
| Data components (`MCP1`) | 3 | 3 (`limiter_limit`, `drawer_contents`, `compacting_drawer_contents`) | 0 |
| Recipes (shaped) | 14 | 14 (incl. `t4_upgrade` `#c:shulker_boxes`) | 0 |
| Recipes (custom stateful) | 1 (`copy_limiter`) | 1 (`marrow:custom_crafting` + `.CraftEval` remainder) | 0 |
| Recipe advancements | 14 | 14 | 0 |
| Loot tables | 7 | 7 (+ `MCP1` drop on break) | 0 |
| Tags (`extended_drawers:*` / `minecraft:*`) | 10 (8 / 2) | 10 (8 / 2, plus `c:*` via `marrow fuse`) | 0 |
| Compression overrides (data-driven) | 2 (`clay`, `glowstone`) | 2 (+ arbitrary datapack `/reload`) | 0 |
| Built-in optional resource packs | 2 (`alt`, `dev`) | 2 (`ED: Alternative Textures`, `ED: Programmer Art`) | 0 |
| GUIs / screens | 2 (`EditLimiterScreen`, `ConfigScreen`) | 2 (native `marrow.Ui`) | 0 |
| Commands | 2 roots (`/extended_drawers`, `/drawercache`) | 2 roots (Brigadier-registered) | 0 |
| Config options | 31 (8 Storage, 8 Misc, 15 Client) | 31 (all 31 live and persistent) | 0 |
| Localizations (`lang/*.json`) | 6 (589 keys) | 6 (589 keys, 0 em dashes) | 0 |
| Custom sounds / entities / fluids / effects / particles / worldgen / keybinds | 0 | 0 | 0 |

## 1. Blocks (7 total)

| ID | BlockState properties | Hardness / Blast | Sound / MapColor / Tool | Flags / Extras | Status |
|---|---|---|---|---|---|
| `extended_drawers:single_drawer` | `face` (`floor,wall,ceiling`, default `wall`), `facing` (N/S/E/W, default `north`) | `2.0` / `3.0` | `Wood`, `PODZOL` (`0x815631`), axe (no tool required) | `BLK_OPAQUE`, `BLK_ATTACK_INTERACT`, `BLK_HAS_COMPARATOR`, `MBLX_IGNITED_BY_LAVA`, `PUSH_IMMOVEABLE` | `done` |
| `extended_drawers:double_drawer` | `face`, `facing` (12 states) | `2.0` / `3.0` | `Wood`, `PODZOL`, axe | Same as `single_drawer` (2 side-by-side slots) | `done` |
| `extended_drawers:quad_drawer` | `face`, `facing` (12 states) | `2.0` / `3.0` | `Wood`, `PODZOL`, axe | Same as `single_drawer` (2x2 slots) | `done` |
| `extended_drawers:connector` | none | `2.0` / `3.0` | `Wood`, `PODZOL`, axe | `BLK_OPAQUE`, `BLK_TICKLESS`, `MBLX_IGNITED_BY_LAVA` | `done` |
| `extended_drawers:shadow_drawer` | `face`, `facing` (12 states) | `3.0` / `9.0` | `Stone`, `SAND` (`0xF7E9A3`), pickaxe | `BLK_OPAQUE`, `BLK_ATTACK_INTERACT`, `PUSH_IMMOVEABLE` | `done` |
| `extended_drawers:compacting_drawer` | `face`, `facing` (12 states) | `3.0` / `9.0` | `Stone`, `STONE` (`0x707070`), pickaxe | `BLK_OPAQUE`, `BLK_ATTACK_INTERACT`, `BLK_HAS_COMPARATOR`, `PUSH_IMMOVEABLE` | `done` |
| `extended_drawers:access_point` | none | `3.0` / `9.0` | `Stone`, `STONE`, pickaxe | `BLK_OPAQUE`, `BLK_HAS_COMPARATOR` | `done` |

## 2. Items (16 total: 7 block items + 9 standalone)

Note: upstream `5.3.0-mc.26.4.1` does **not** register a `downgrade` item or separate void/hide modifier items (voiding uses `#extended_drawers:toggle/voiding` = `minecraft:lava_bucket`; hiding uses `#extended_drawers:toggle/hidden` = `minecraft:ink_sac`, `minecraft:black_dye`; `limiter` replaced `downgrade` in earlier versions).

| ID | Max stack | Behavior | Status |
|---|---:|---|---|
| 5 `DrawerItem`s (`single`, `double`, `quad`, `shadow`, `compacting`) | 64 | 12-way look-based placement, `MCP1` contents restore, runtime `ITEM_RT_{ALLOW,DENY,RESET}_CONTAINER_NEST` synced from `allowRecursion` | `done` |
| 2 `BlockItem`s (`connector`, `access_point`) | 64 | Standard placement, joins network graph | `done` |
| `extended_drawers:t1_upgrade` .. `t4_upgrade` | 64 | Sneak-RMB front slot to install/swap (default `2x`, `4x`, `8x`, `16x`); consumes 1 in Survival, 0 in Creative | `done` |
| `extended_drawers:creative_upgrade` | 64 | Sneak-RMB front slot to set capacity to `Long.MAX_VALUE` (saturating on compacting drawers) | `done` |
| `extended_drawers:upgrade_frame` | 64 | Crafting ingredient | `done` |
| `extended_drawers:lock` | 64 | `#extended_drawers:toggle/lock`; sneak-RMB drawer front or access point (not consumed) | `done` |
| `extended_drawers:limiter` | 64 | In-air RMB opens `EditLimiterScreen` (main hand or offhand); sneak-RMB drawer front installs/swaps; `Unset` / `Limit: <n>` tooltip | `done` |
| `extended_drawers:dupe_wand` | 64 | `#extended_drawers:toggle/duping` (handheld model); sneak-RMB drawer front or access point (not consumed) | `done` |

## 3. Storage, Network, Compacting & Interactions

| Feature | Upstream source | Status | Notes |
|---|---|---|---|
| Standard 1/2/4-slot storage & `CombinedDrawerStorage` priority sort | `DrawerSlot`, `CombinedDrawerStorage`, `DrawerStorage` | `done` | Non-blank > blank, locked > unlocked, non-voiding > voiding; deterministic tie-break |
| Saturating 64-bit capacity & overflow safety | `DrawerSlot`, `CompactingDrawerStorage` | `done` | Fixes upstream `Long.MAX_VALUE * totalCompression` overflow with `creative_upgrade` |
| Compacting drawer (1/2/3 tiers, `chooseLadderPositions`, single pooled count) | `CompactingDrawerStorage`, `CompactingDrawerBlock` | `done` | Exact `dumpExcess` decomposition; blank drawer rolls back if 0 accepted |
| Automatic bidirectional 3x3/2x2/1x1 recipe discovery (no remainders, cycle-safe) | `ServerCompressionRecipeManager` | `done` | Backed by live `WorldRead.match_crafting` (verified on iron and gold) |
| Data-driven `compression_overrides/*.json` + `/reload` | `CompressionOverrideLoader`, `CompressionLadder` | `done` | `Data.list_data_resources` / `read_data_resource` (topmost layer) + `EV_FLAG_DATAPACK_RELOAD` / `data_revision()` |
| `ShadowDrawer` virtual filtered view (no double-counting, no duping) | `ShadowDrawerBlock`, `ShadowDrawerBlockEntity` | `done` | Checks item equality before `duping` for `∞`; `toggleHide` honors `isFront` for floor/ceiling |
| `AccessPoint` + `Connector` 6-neighbor graph (cycles, multi-AP, split/merge, no radius cap) | `NetworkRegistry`, `UpdateHandler`, `node/*` | `done` | Exact merge on place and BFS split on break; chunk unload/reload |
| `CachingMode` (`NONE`, `SIMPLE`, `SMART`) | `network/cache/*` | `done` | All 3 modes implemented and tested for equivalence + 2,000-step fuzz |
| `AccessPoint` majority-vote toggles (`Lock`, `Void`, `Duping`, `Hide` incl. `ShadowDrawer`) | `AccessPointBlock` | `done` | `sum <= 0 -> true`; verified live with `black_dye` (`28_access_point_hide_all.png`) |
| Single-RMB & double-RMB (`insertAllTime`) on drawer, shadow, access point | `DrawerInteractionStatusManager`, `StorageDrawerBlock` | `done` | Sweeps slots `0..35` + offhand `40`; manual insert overrides empty-slot lock |
| Sneak-RMB vanilla toggle items (`lava_bucket`, `ink_sac`, `black_dye`) | `ItemStackMixin` | `done` | Data-driven via `Data.tag_has`; cancels event so `lava_bucket` never spills lava |
| Empty-hand sneak-RMB removal (limiter first, then upgrade) & overflow guard | `ModifierDrawerStorage` | `done` | Preserves `limiter_limit` and `meta_id`; sends `extended_drawer.drawer.{upgrade,limiter}_fail` actionbar |
| Survival LMB (1) / Shift+LMB (stack) + hold-to-mine | `StorageDrawerBlock.attack`, `ShadowDrawerBlock.attack` | `done` | `HOOK_BLOCK_ATTACK` + `Core.event_hit` sub-quadrant UV across all 12 orientations |
| Creative `BREAK` and `NO_BREAK` + tap-LMB extraction on `MINE` | `ServerPlayerGameModeMixin`, `MultiPlayerGameModeMixin` | `done` | Zero client flicker-break via `BLK_ATTACK_INTERACT` |
| Creative hold-LMB survival-speed mining (`CreativeBreakingBehaviour.MINE`) | `ServerPlayerGameModeMixin`, `MultiPlayerGameModeMixin` | `done` | `WorldWrite.set_block_mining` with `MINING_FLAG_KEEP_HARDNESS` + `MINING_FLAG_CREATIVE_{MINE,NO_BREAK}_{FRONT,SIDE}` (`MarrowMC/marrow#724`); tap extracts once, hold mines at survival speed with cracks and no 5-tick repeat (`29_creative_mine_cracks.png`), `NO_BREAK` refuses break, `BREAK` clears override |
| Break/drop keep-contents (`MCP1`), `drawersDropContentsOnBreak`, `dropDrawersInCreative` | `DrawerBlockEntity`, `CompactingDrawerBlockEntity`, `StorageDrawerBlock` | `done` | Embeds external `MCP1` patches (enchantments/custom names survive break -> replace -> restart); zero dupe on drop-contents mode |
| Recursion guard (`allowRecursion=false` default + `true` for drawers-in-drawers) | `ItemUtils.canStoreInDrawer`, `DrawerItem`, `ShulkerBoxBlockEntityMixin` | `done` | Blocks all 17 vanilla shulker boxes, `#minecraft:shulker_boxes`, `#c:shulker_boxes`, and filled drawers |
| Runtime `allowRecursion=true` into vanilla shulker boxes/bundles + 3rd-party `canFitInsideContainerItems()` query | `DrawerItem`, `ShulkerBoxBlockEntityMixin`, `ItemUtils` | `done` | `WorldWrite.item_set_runtime_props` (`ITEM_RT_{ALLOW,DENY,RESET}_CONTAINER_NEST`) for all 5 `DrawerItem`s plus `ITEM_FLAG_NO_CONTAINER_NEST` via `WorldRead.item_details_for` in manual insert and `.PortIo` (`30_allow_recursion_shulker.png`, `30b_allow_recursion_bundle.png`); empty own `DrawerItem`s remain storable in drawers |
| `PortBus`, hoppers, droppers, comparators, `tomsstorage` co-load | `ItemStorage.SIDED`, `StorageUtil.getRedstoneSignal` | `done` | `.PortIo` (`PORT_FLAG_DYNAMIC`) + `comparator_set`; verified live with hoppers and `tomsstorage` (no double-counting) |

## 4. GUIs, Tooltips, Rendering, Commands & Config

| Surface | Status | Notes |
|---|---|---|
| `EditLimiterScreen` (`128x64`, `Done`/`Clear`/`Cancel`, red invalid text, `Enter`, 2-step `Escape`) | `done` | Native `theme.SPR_PANEL_LIGHT` 9-slice, `Ui.text_edit_set_spans`, server-validated `SetLimiterLimitPayload` C2S |
| `ConfigScreen` (31 options, `Storage`/`Misc`/`Client`, collapsible groups, live layout & icon previews) | `done` | Opened via `HOOK_SCREEN_LIFECYCLE` (`OPEN_CONFIG`, `has_config_screen: true`) and `/extended_drawers config` |
| Item tooltips (`limiter`, `drawer_contents`, `compacting_drawer_contents`, `Shift` `VLHD` + `[Upgrade]`) | `done` | `HOOK_ITEM_TOOLTIP` with custom hover names via `WorldRead.item_text_for` |
| 3D front-face rendering (12 orientations, items, counts, yellow full, `∞`, 6 mini-icons, `drawer_hidden_overlay`, distances, occlusion) | `done` | `Gpu.world_item_draw`, `Gpu.world_text_draw`, `Gpu.mesh_draw_instanced` with `marrow.pack_mesh_light` and `DATA_DOMAIN_CLIENT` sprite loading |
| `/extended_drawers reload` (perm 3) and `/extended_drawers config` (perm 0) | `done` | Brigadier-registered in `marrow.blood`; `config` is an additive convenience opener alongside `OPEN_CONFIG` |
| `/drawercache <pos> print\|check\|update [force]` (perm 2) | `done` | Supports integer and `~` relative `BlockPos` coordinates |
| Built-in optional resource packs (`alt`, `dev`) | `done` | Registered in Options -> Resource Packs via Marrow `#665` (`21c_resourcepacks.png`) |
| Networking (`SetLimiterLimitPayload` C2S, `CompressionRecipeSyncPayload` S2C, open-screen S2C) | `done` | Bounded, fail-closed, dead-player check, 32 pkt/tick per-player rate limit |
| Persistence (`EDW1` CRC-32 save blob, external `MCP1` remap, zero ghost screen) | `done` | Verified across live save -> quit -> relaunch with `ConfigScreen` open at quit |

## 5. Optional / Out-of-Scope Upstream Integrations

| Item | Status | Reason |
|---|---|---|
| `extensions/` (`extended_drawers_extensions`, Modrinth `gDfTLxwP`) | `n/a` | Separate upstream addon mod (Drawer Barrel, Ender Connector), not part of `extended_drawers` (`AhtxbnpG`) |
| Patchouli guide book (`patchouli_books/`, `recipes/guide_book.json`) | `n/a` | Disabled upstream (`recommends(disabled)`), requires external Fabric/NeoForge Patchouli mod |
| `ModMenuIntegration` | `done` | Replaced natively by Marrow `has_config_screen: true` + `SCREEN_EVENT_OPEN_CONFIG` |
| `REI` / `EMI` / `WTHIT` / `Jade` | `n/a` | None present in upstream `5.3.0-mc.26.4.1`; Marrow `PortBus` and JEI HUD exclusion rects (`Ui.r#region(..., true)`) are supported |

## 6. Verification Receipts (`snap-30d416ce`)

- `marrow check . --strict-wiring --json`: `ok: true`, `0` cycles, `0` upward deps, `0` warnings, `0` violations.
- `marrow test .`: `13/13` passed (incl. 12-way quaternion/UV checks, 64-bit overflow, `@budget(max_heap_allocs: 0)`, 2,000-step randomized conservation fuzz, corrupt-blob/spoofed-C2S/rate-limit/dead-player tests, full `SimHost` hook tests, and Creative mining / runtime `allowRecursion` / `ITEM_FLAG_NO_CONTAINER_NEST` override tests).
- `marrow fuse --compile --release --include-c-tags`: `ok: true` (`mcnt=25`, `mrcp2=15`, `mmdl=24`, `mloc2=589`, `mtag=510`, `c_tags=320`, `assets=477`, `1,269,952` B, `blake3=2cc3aae73f0ef3cec003fab76bdf7ba6f552c2872d1ac9e0b07587566e821742`, `marrow_packs/extendeddrawers/{alt,dev}`).
- `marrow check extendeddrawers-0.0.1.marrow --sandbox --json`: `ok: true`, `0` violations.
- Live headless Minecraft `26.4.1` E2E on `snap-30d416ce` (`--headless --strict-input --strict-logs --require-runtime`, all exit `0`):
  - `tests/e2e/01_interactions_and_persistence_720p.json`: `512/512` passed (`1280x720`, `guiScale: 2`, `relaunch=true`).
  - `tests/e2e/02_crafting_automation_config_720p.json`: `214/214` passed (`1280x720`, `guiScale: 2`).
  - `tests/e2e/03_ultrawide_3440x1440.json`: `128/128` passed (`3440x1440`, `guiScale: 3`).
  - `tests/e2e/04_creative_mining_and_recursion_720p.json`: `282/282` passed (`1280x720`, `guiScale: 2`; Creative `MINE` tap + hold-to-mine cracks + drop, `NO_BREAK` with netherite axe, `BREAK` instant break, and live `allowRecursion` `false -> true -> false` across vanilla `ShulkerBox` hopper + GUI, `Bundle`, empty/filled drawers, and shulker-in-drawer).
  - Cross-mod `PortBus` co-load with `tomsstorage`: `78/78` passed (`1280x720`, `guiScale: 2`; `16` diamonds, `24` apples, `81` nuggets, `9` ingots, `1` block, zero double-counting from `shadow_drawer`).
  - **Total on `snap-30d416ce`:** `1,214/1,214` live checks passed.
- Prior gameplay showcase + `AccessPoint` `toggleHide` + `Clear` + `PackSelectionScreen` (demo video capture on `snap-bb690a97`, 3D/UI rendering unchanged): `482/482` passed (`1280x720`, `guiScale: 2`).
- Non-blocking upstream Marrow issues filed during dogfooding: `MarrowMC/marrow#752` (`Ui.item_ex` `EXACT_SIZE` inside `on_hud_2d` / `MarrowScreen`) and `MarrowMC/marrow#768` (`mc-driver` per-step `tasklist.exe` latency on Windows).

## 7. `v0.0.2` Conservation Receipts (`snap-40b25370`, Marrow `v0.3.9`)

- **SDK schema hash:** `0x4300B5E946B6B30F` (`marrow.blood`: `version: "0.0.2"`, `sdk: "^0.3.8"`, `include_c_tags: true`).
- `marrow check . --strict-wiring --json`: `ok: true`, `0` warnings, `0` violations.
- `marrow test .`: `14/14` passed (added `ed_simhost_conservation_faults_and_pending_drops`).
- `marrow fuse --compile --release`: `ok: true`, `0` warnings (`mcnt=25`, `mrcp2=15`, `mmdl=24`, `mloc2=589`, `mtag=510`, `c_tags=320`, `1,280,192` B, `blake3=311017a35611a7e7827a394f43d1772a98ae02cc97327503de18a79433125a86`).
- `marrow fuzz` (`7/7` blocks fuzzed, `200x100 = 20,000` steps per run):
  - CI seed `0x6D6172726F77`, `fault_rate=0.05`, `auto`: `pass` (`0` violations, `0` traps; down from `6` `self_drop_mismatch` in `v0.0.1`).
  - CI seed `0x6D6172726F77`, `fault_rate=0.05`, `strict`: `pass` (`0` violations, `0` traps).
  - Stress seed `0xC0FFEE1234567890`, `fault_rate=0.25`, `auto` and `strict`: both `pass` (`0` violations, `0` traps).
  - CI Linux `repro-1.json`..`repro-4.json` replays (run `51804908298`): `4/4` `pass`.
- Live headless Minecraft `26.4.1` E2E (`tests/e2e/05_conservation_sanity_720p.json`, `--headless --strict-input --strict-logs --require-runtime`): `196/196` passed (`relaunch=true`).

## 8. `v0.0.3` Shutdown Hygiene Receipts (`snap-40b25370`, Marrow `v0.3.9`)

- **SDK schema hash:** `0x4300B5E946B6B30F` (`marrow.blood`: `version: "0.0.3"`, `sdk: "^0.3.8"`, `include_c_tags: true`).
- `marrow check . --strict-wiring --json`: `ok: true`, `0` warnings, `0` violations.
- `marrow test .`: `14/14` passed (`on_shutdown` no longer requires `marrow.WorldWrite`).
- `marrow fuse --compile --release`: `ok: true`, `0` warnings (`1,279,168` B, `c_tags=320`, `blake3=21badfa5c33d7ec99283e6f5034ba5dfb89b627b33752504cabcc31bd249ac57`).
- `marrow fuzz` (`7/7` blocks, `200x100 = 20,000` steps each): CI seed `0x6D6172726F77` (`0.05`, `auto`) `pass` (`0` violations, `0` traps); stress seed `0xC0FFEE1234567890` (`0.25`, `auto`) `pass` (`0` violations, `0` traps).
- Live headless Minecraft `26.4.1` E2E (`tests/e2e/05_conservation_sanity_720p.json`, `--headless --strict-input --strict-logs --require-runtime`): `196/196` passed (`relaunch=true`), `0` `SVC_ERR_DENIED` / `svc call failed` lines across both clean shutdowns (`2026-12-26-1.log.gz` and `latest.log`).
