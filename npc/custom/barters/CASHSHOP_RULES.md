# Custom Cash Shop Rules & Curation Guide

Applies to `npc/custom/barters/cashshop.yml` (EspantaviejasRO).

## 1. MUST Rule — No Regular Gameplay Items
- **No item obtainable through regular gameplay** may be added to `cashshop.yml`.
- **Strictly excluded:**
  - Mob drops (`db/re/mob_db.yml`)
  - NPC quests, merchants, barters, and Lapine crafting (`npc/`, `db/re/barter*`, `db/re/lapine*`)
  - Instances, dungeons, WoE / Battlegrounds, Eden / Paradise, Monster Racing, Biolabs / EDDA, Illusion, and Booster gear
  - **All story and episode gear — even for episodes/chapters not yet released on the server** (e.g., Episode 16–21, Gray Wolf, Snow Flower, Glacier / Dim Glacier, Poenitentia, Adulter / Vivatus Fides, Muqaddas, Herosria, Time Dimension / Time Gap, Frontier, Furious, Heroic Tokens)

## 2. Allowed Sources
- Strictly **cash shop**, **gacha / loot boxes**, **kRO Kachua / Shadow Cubes & 4th Job Shadow sets**, and **regional server exclusives** (iRO OCP, jRO, twRO, thRO, idRO) specific to the target jobline.
- Prefer slotted (`_`) versions over unslotted duplicates when both exist.

## 3. Server & Client Verification
Before adding any item:
1. Confirm the `AegisName` exists in `db/re/item_db_*.yml` (or `db/import/item_db.yml`) and is not already present in `cashshop.yml`.
2. Confirm the item ID exists in the client's `SystemEN` itemInfo (`itemInfo.lua` / `iteminfo_iro.lua` / `itemInfo_C.lua`) with an uncorrupted `identifiedResourceName` that resolves to a `.bmp` inside the client GRFs (`evro.grf`, `en.grf`, `official_data.grf`, `data.grf`).

## 4. Pricing & Maintenance Conventions
- **Standard equipment shops** (`cash_shop_headgear`, `cash_shop_garment`, `cash_shop_armor`, `cash_shop_weapon`, `cash_shop_shield`, `cash_shop_shoes`, `cash_shop_accessory`) and individual **4th Job Shadow pieces**: `10 Espantaviejas_ticket`.
- **3rd Job Skill Shadow Cubes**: `30 Espantaviejas_ticket`; full **Class Shadow Cubes**: `40–80 Espantaviejas_ticket`.
- Always insert via `/home/tsuna/Tools/barter_manager.py insert`, re-sort modified shops via `barter_manager.py sort-tier --shop <SHOP>`, and verify with `barter_manager.py validate`.
- Hot-reload changes in-game on the server with `@reloadbarterdb`.
