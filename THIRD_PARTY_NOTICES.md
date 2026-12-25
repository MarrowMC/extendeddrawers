# Third-Party Notices

This repository (`MarrowMC/extendeddrawers`) is an **unofficial Marrow port** of
**Extended Drawers** for standalone vanilla Minecraft `26.4.1`, written from
scratch in Blood. It is not made by, endorsed by, or affiliated with
MattiDragon, the upstream contributors, or Mojang Studios.

## Upstream Project

- **Name:** Extended Drawers
- **Repository:** https://github.com/MattiDragon/ExtendedDrawers
- **Modrinth:** https://modrinth.com/mod/extended-drawers (`AhtxbnpG`)
- **CurseForge:** https://www.curseforge.com/minecraft/mc-mods/extended-drawers (`616602`)
- **Pinned branch / tag:** `26.4` / `5.3.0-mc.26.4.1`
- **Pinned commit SHA:** `316753d54dc355dbdef772f4a2bf92e65ee842ef`
- **License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Upstream `LICENSE` blob SHA:** `cdf9183f7d002f221e81730d126d81a35b491283` (preserved verbatim in `LICENSE-UPSTREAM`; full Apache-2.0 license text in `LICENSE`)
- **Copyright:** Copyright 2022 MattiDragon
- **Upstream `NOTICE` file:** None present in the upstream repository at commit `316753d54dc355dbdef772f4a2bf92e65ee842ef`.

## Credits

- **MattiDragon** - original author and maintainer of Extended Drawers.
- **Sea_Kerman** - upstream contributor, including `assets/extended_drawers/models/block/compacting_drawer.json`.
- **LordDeatHunter** - alternative textures bundled under `resourcepacks/alt/`.
- **Upstream translators** - `de_de`, `en_us`, `ko_kr`, `ru_ru`, `tr_tr`, and `zh_tw` localization files under `assets/extended_drawers/lang/`.

## Apache-2.0 Modification Notice (Section 4(b))

In accordance with Section 4(b) of the Apache License, Version 2.0, the following
changes were made relative to upstream commit `316753d54dc355dbdef772f4a2bf92e65ee842ef`:

- All runtime, storage, networking, compacting, rendering, tooltip, command, and UI code is a clean-room implementation written in Blood for the standalone Marrow mod loader (no upstream Java code, Gradle scripts, or Fabric/Mixin/GraphLib/YACL/ConfigToolkit dependencies are included).
- `data/extended_drawers/recipe/copy_limiter.json` was changed from `extended_drawers:copy_limiter` to Marrow's `marrow:custom_crafting` serializer with `"id": "extended_drawers:copy_limiter"`.
- `data/extended_drawers/loot_table/blocks/{single,double,quad,compacting}_drawer.json` omit the `minecraft:copy_components` modifier referencing Fabric-registered `DataComponentType` IDs; contents and modifiers are preserved via Marrow `MCP1` components on block break.
- `data/extended_drawers/tags/{block,item}/drawers.json` deduplicate the repeated `extended_drawers:compacting_drawer` entry.
- `assets/extended_drawers/models/block/compacting_drawer.json` qualifies `"parent"` as `"minecraft:block/cube"`.
- `assets/extended_drawers/lang/*.json` replace any literal `${version}` placeholder in `book.extended_drawers.guide.subtitle` with `5.3.0`.
- `src/main/resources/icon.png` was copied to `assets/extended_drawers/icon.png`.
- `resourcepacks/alt/` and `resourcepacks/dev/` keep all upstream models and textures verbatim; their `pack.mcmeta` files are updated to Minecraft `26.4.1` `min_format`/`max_format` `104` with Marrow optional built-in pack titles (`ED: Alternative Textures` and `ED: Programmer Art`).

## Excluded Upstream Files

- `src/main/resources/assets/extended_drawers/textures/gui/limiter.png` - plain 128x64 light stone panel; replaced by Marrow's native `theme.SPR_PANEL_LIGHT` 9-slice bevel.
- `src/main/resources/assets/extended_drawers/textures/item/{downgrade,lock_old,guide_book}.png` and `models/item/guide_book.json` - unused in upstream `5.3.0-mc.26.4.1` (no `downgrade` or `guide_book` item is registered).
- `src/main/resources/assets/extended_drawers/patchouli_books/`, `data/extended_drawers/patchouli_books/`, and `data/extended_drawers/recipes/guide_book.json` - optional Patchouli guide book, disabled upstream (`recommends(disabled)`) and in the legacy `recipes/` folder.
- `src/main/resources/icon.xcf` - GIMP source file for `icon.png`.
- `extensions/` - separate upstream addon mod (`extended_drawers_extensions`, Modrinth `gDfTLxwP`), not part of the main Extended Drawers mod (`AhtxbnpG`).
- `buildSrc/`, `gradle/`, `gradlew*`, `*.gradle.kts`, `fabric.mod.json`, `*.mixins.json`, `src/datagen/` - upstream build and Fabric loader metadata.
