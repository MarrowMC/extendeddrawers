# Extended Drawers (Unofficial Marrow Port)

![Extended Drawers showcase wall on standalone Marrow](docs/cover.webp)

An **unofficial Marrow port** of [Extended Drawers](https://github.com/MattiDragon/ExtendedDrawers) (`5.3.0-mc.26.4.1`, commit `316753d54dc355dbdef772f4a2bf92e65ee842ef`) for standalone unmodified vanilla Minecraft `26.4.1`, written from scratch in Blood.

> Not made by, endorsed by, or affiliated with MattiDragon, the upstream contributors, or Mojang Studios.

## Status

All blocks, items, recipes, compacting ladders, network graphs, GUIs, tooltips, commands, rendering, built-in resource packs, and `PortBus` / `tomsstorage` interop are implemented and verified live on Minecraft `26.4.1` (`12/12` `marrow test`, `1,416/1,416` live E2E checks).

The `v0.0.1` release tag is held pending two small additive Marrow core flags tracked in `PARITY.md`:
- `GAP-ED-01`: survival-speed hold-to-mine in Creative mode for `CreativeBreakingBehaviour.MINE` (tap-to-extract, `BREAK`, and `NO_BREAK` already work).
- `GAP-ED-02`: runtime `allowRecursion = true` override for placing drawers inside vanilla shulker boxes/bundles, plus `ITEM_FLAG_NO_CONTAINER_NEST` for third-party container items.

## Features

- **7 blocks** (`extended_drawers` namespace): `single_drawer`, `double_drawer`, `quad_drawer`, `compacting_drawer`, `shadow_drawer`, `access_point`, and `connector`. All 5 drawers support 12-way placement (`face=floor|wall|ceiling`, `facing=north|south|east|west`).
- **9 items**: `t1_upgrade` (2x), `t2_upgrade` (4x), `t3_upgrade` (8x), `t4_upgrade` (16x), `creative_upgrade`, `upgrade_frame`, `lock`, `limiter`, and `dupe_wand`.
- **Compacting drawers**: automatic bidirectional 3x3, 2x2, and 1x1 crafting-recipe ladders (zero remainders, cycle-safe, saturating 64-bit capacity) plus data-driven `data/<ns>/extended_drawers/compression_overrides/*.json` (`clay`, `glowstone`, and `/reload`).
- **Drawer networks**: 6-neighbor connected components via `access_point` and `connector` (cycles, multiple access points, split/merge, chunk unload/reload, `none`/`simple`/`smart` caching modes).
- **Shadow drawers**: virtual filtered view into the connected network with zero double-counting or duping.
- **Capacity limiter**: right-click in air to open the native `128x64` limiter editor; copy a set limiter onto an unset limiter in a crafting table while keeping the original.
- **Automation & interop**: dynamic multi-slot `PortBus` (`.PortIo`) for vanilla hoppers, droppers, and storage mods such as Tom's Simple Storage, plus analog comparator output.
- **Keep contents on break**: stores contents, modifiers, upgrades, limiters, and embedded `MCP1` item metadata (enchantments, custom names) with normal and `Shift` tooltips.
- **Config screen**: all 31 options across `Storage`, `Misc`, and `Client` tabs, including live 3-drawer layout and icon previews (`OPEN_CONFIG` and `/extended_drawers config`).
- **Built-in optional resource packs**: `ED: Alternative Textures` (by LordDeatHunter) and `ED: Programmer Art` under Options -> Resource Packs.
- **6 localizations**: `en_us`, `de_de`, `ko_kr`, `ru_ru`, `tr_tr`, and `zh_tw`.

## Controls

- **Right-click front slot**: insert held stack. Double right-click to insert all matching stacks from your inventory (including offhand).
- **Left-click front slot**: extract 1 item. **Shift + left-click**: extract 1 full stack.
- **Shift + right-click with modifier**: toggle lock (`lock`), voiding (`lava_bucket`), hidden (`black_dye` / `ink_sac`), or duping (`dupe_wand`). Works on an `access_point` to toggle the whole network by majority vote.
- **Shift + right-click with upgrade or limiter**: install or swap on the clicked slot.
- **Shift + right-click with empty hand**: remove the limiter first, then the upgrade (or clear a `shadow_drawer` filter).
- **Right-click `access_point`**: insert held stack into the network; double right-click to deposit all items already present in the network.

## Commands

- `/extended_drawers config` (permission level 0): open the in-game config screen.
- `/extended_drawers reload` (permission level 3): reload configuration from disk.
- `/drawercache <x> <y> <z> print|check|update [force]` (permission level 2): inspect or refresh the network storage cache at a block position.

## License & Credits

Licensed under the [Apache License, Version 2.0](LICENSE). Original Extended Drawers is Copyright 2022 MattiDragon ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for full credits (`MattiDragon`, `Sea_Kerman`, `LordDeatHunter`, and upstream translators) and the Apache-2.0 Section 4(b) modification notice.
