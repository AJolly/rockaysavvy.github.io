# Rockay Savvy Update Plan

## Overview

This document outlines what's needed to update rockay.fans to reflect the latest Crime Boss: Rockay City patches and DLCs.

**Key Architecture Insight**: This repo contains only the **generated output** (static HTML/CSS/JS). The **site generator** is a separate private tool not in this repo. Updates require:
1. Extracting data from game files
2. Transforming data into the required formats
3. Running the generator to produce HTML pages
4. Committing the output to this repo

---

## Phase 1: Game Data Extraction

### 1.1 Required Tools Setup

| Tool | Purpose | Setup |
|------|---------|-------|
| **FModel** | Extract game assets (textures, data tables, blueprints) | Download from fmodel.app, configure for CBRC |
| **UnrealPakTool** | Unpack .pak files from game installation | Ships with UE4/5 at `Engine/Binaries/Win64/UnrealPak.exe` |
| **UE4SS-RE** | Lua scripting for runtime data extraction | Clone from github.com/UE4SS-RE/RE-UE4SS |
| **CrimeBoss .sav Viewer** | Analyze save files for progression/unlock data | Request repo access from maintainer |

### 1.2 Locate Game Files

```
# Typical Steam installation path
C:\Program Files (x86)\Steam\steamapps\common\Crime Boss Rockay City\

# Key directories:
/CrimeBoss/Content/Paks/          # Main .pak files
/CrimeBoss/Config/                # .ini configuration (may need decryption key)
```

### 1.3 Extract Data Tables

Using FModel, extract these key data sources:

| Data Table Location | Contains | Site Section |
|---------------------|----------|--------------|
| `Game/00_Main/Gameplay/DataTables/DT_WeaponDefinitions` | All weapon stats | /wdefs/ |
| `Game/00_Main/Gameplay/DataTables/DT_Characters` | Character definitions | /people/, /chars/ |
| `Game/00_Main/Gameplay/DataTables/DT_Perks` | Perk tree | /perks/ |
| `Game/00_Main/Gameplay/DataTables/DT_Missions` | Mission definitions | /missions/, /jobs/ |
| `Game/00_Main/Gameplay/DataTables/DT_EnemyFamilies` | Enemy unit specs | /families/ |
| `Game/00_Main/Gameplay/DataTables/DT_CoopStories` | Urban Legends | /chains/ |
| `Game/00_Main/Gameplay/DataTables/DT_StoryFlows` | Character stories | /flows/ |

### 1.4 Extract Assets

| Asset Type | FModel Path | Site Location |
|------------|-------------|---------------|
| Weapon Icons | `UI/Textures/Weapon_Icons/Generated/Icons/` | /textures/.../Weapon_Icons/ |
| Character Portraits | `Characters/_Mutable/MutableGeneratorImages/` | /textures/.../MutableGeneratorImages/ |
| Story Images | `UI/Textures/COOP_Stories/` | /textures/.../COOP_Stories/ |
| Map Icons | `UI/Textures/CityMap/MapIcons/` | /textures/.../MapIcons/ |
| Quality Tier Icons | `UI/Textures/Common/` | /textures/.../Common/ |

---

## Phase 2: Data Transformation

### 2.1 Weapon Data (wdefs.csv)

The master weapon file requires 60+ columns. Transform extracted data to match:

```csv
id,name,quality,is_unlockable,is_generated,type,class,firemodes,is_silent,rpm,
delay_semi,delay_burst,ammo_magazine,ammo_reserve,ammo_cost_per_shot,
projectiles_per_shot,damage_per_projectile,range_effective,range_max,
mul_damage_min,bash1_damage,bash1_radius,bash1_range,bash1_times,
bash2_damage,bash2_radius,bash2_range,bash2_times,has_shotgun_reloader,
delay_pre_reload,reload_time,reload_time_silent,reload_time_empty,
reload_time_empty_silent,check_magazine_time,holster_time,
spread_hip_min,spread_hip_max,spread_ads_min,spread_ads_max,
spread_per_shot,spread_fall_time,recoil_x_min,recoil_x_max,
recoil_y_min,recoil_y_max,recoil_pitch_return_ratio,recoil_decay_y,
sway_ads,mul_movement_speed,mul_movement_speed_ads,
price_campaign_min,price_campaign_max,price_unlock_min,price_unlock_max,
projectiles_per_shot_ai,damage_per_projectile_ai_enemy,
damage_per_projectile_ai_heister,bash_ai_damage,bash_ai_radius,
bash_ai_range,range_effective_ai,range_max_ai,reload_time_ai
```

**Transformation Script Needed**: Convert UE4 DataTable JSON → wdefs.csv format

### 2.2 Character/NPC Data

For each character, extract:
- Internal ID (e.g., `Char_Tuna`, `Char_Chase`)
- Display name
- Role/type (heister, gangster, VIP, civilian)
- Default loadout (weapon IDs)
- Story associations
- Portrait texture path

### 2.3 Mission Data

For each mission:
- Internal ID
- Display name
- Type (heist, story, turf attack/defense)
- Difficulty rating
- Associated characters
- Reward structure
- Prerequisites

### 2.4 Enemy Family Data

For each enemy type:
- Family name and tier variants
- Health/damage values
- Weapon loadout probabilities
- Spawn conditions
- AI behavior parameters

---

## Phase 3: Content Categories to Update

### 3.1 Balance Patches (Most Common)

When a patch changes weapon stats:

1. **Extract** updated `DT_WeaponDefinitions` from new .pak files
2. **Diff** against current wdefs.csv to identify changes
3. **Update** wdefs.csv with new values
4. **Regenerate** all affected weapon pages via site generator
5. **Regenerate** search index (d.js)

**Files Affected**:
- `/wdefs.csv`
- `/wdefs/[weapon]/index.html` (for each changed weapon)
- `/wdefs/table/index.html`
- `/wdefs/grid/index.html`
- `/wdefs/list/index.html`
- `/d.js`

### 3.2 New Weapons

1. Add row to wdefs.csv with full specs
2. Extract weapon icon texture
3. Generate weapon page with:
   - Stats table
   - Appearances (which enemies/characters use it)
   - Variations (if part of a family)
   - Trivia
4. Update weapon class index pages
5. Update search index

**New Files**:
- `/wdefs/[new_weapon]/index.html`
- `/textures/.../T_GUI_WeaponIcon_[weapon].webp`

### 3.3 New Characters

1. Extract character data from DT_Characters
2. Extract portrait/photo texture
3. Create character page with:
   - Synopsis
   - Role in campaign
   - Default loadout with weapon links
   - Story relationships
4. Link from relevant family/faction pages
5. Update search index

**New Files**:
- `/people/[character]/index.html` (or /gangsters/, /vips/, etc.)
- `/textures/.../T_[character]_UniqueCharPhoto_0.webp`

### 3.4 New DLC Story Content (Urban Legends)

1. Extract from DT_CoopStories
2. Create chain page with:
   - Description
   - Crew roster with loadouts
   - Mission sequence
   - Cutscene descriptions
   - Rewards/achievements
3. Create individual mission pages if new
4. Add hero image for chain selector
5. Update goals index

**New Files**:
- `/chains/[NewChain]/index.html`
- `/jobs/[new_job]/index.html` (for each new mission)
- `/textures/.../T_GUI_CH##.webp` (chain image)

### 3.5 New Character Stories (Flows)

1. Extract from DT_StoryFlows
2. Create flow page with:
   - Character focus
   - Mission sequence
   - Story progression
3. Link to character page
4. Update flows index

**New Files**:
- `/flows/[NewFlow]/index.html`

### 3.6 Perk/Skill Changes

1. Extract from DT_Perks
2. Update/create perk pages with:
   - Effect descriptions
   - Tier requirements
   - Synergies
3. Update perk tree visualization if exists

**Files Affected**:
- `/perks/[perk]/index.html`

### 3.7 Enemy Changes

1. Extract from DT_EnemyFamilies
2. Update family pages with:
   - Unit specifications (health, damage, speed)
   - Loadout probabilities
   - Tier variants
3. Update spawn/behavior data

**Files Affected**:
- `/families/[family]/index.html`

---

## Phase 4: Site Generation

### 4.1 Site Generator Requirements

The generator (private, not in this repo) needs to:
1. Read wdefs.csv and other data sources
2. Generate templated HTML for each entity
3. Build relationship links between entities
4. Generate search index (d.js)
5. Optimize and compress assets

**To Request**: Access to the site generator tool, or documentation on its expected input format

### 4.2 Manual Page Updates

Some pages contain hand-written content that supplements extracted data:
- **Appearances**: Where weapons/characters appear in game
- **Trivia**: Real-world weapon inspirations, Easter eggs
- **Strategy guides**: Gameplay tips in /strategy/

These require manual research and writing.

---

## Phase 5: Verification

### 5.1 Data Accuracy Checks

1. Compare extracted values against in-game display
2. Test weapon stats in-game vs. documented values
3. Verify unlock requirements match
4. Check that all links resolve correctly

### 5.2 Completeness Checks

1. Verify all weapons from patch notes are present
2. Confirm all new characters have pages
3. Ensure all DLC missions are documented
4. Check search index includes new content

### 5.3 Visual QA

1. All weapon icons display correctly
2. Character portraits load
3. Page layouts render properly on mobile/desktop
4. No broken image links

---

## Appendix A: Patch Analysis Workflow

For each new patch:

```
1. Download/update game
2. Compare pak files to identify changed assets:
   - Use UnrealPak to list contents
   - Diff against previous version
3. Extract changed DataTables with FModel
4. Parse and compare against existing wdefs.csv
5. Document changes (for patch notes page if desired)
6. Update data files
7. Run site generator
8. Review generated pages
9. Commit and push to GitHub Pages
```

---

## Appendix B: DLC Analysis Workflow

For new DLC:

```
1. Purchase/download DLC
2. Identify new pak files specific to DLC
3. Extract all new DataTables:
   - Weapons
   - Characters
   - Missions
   - Story chains
   - Enemy families
4. Extract all new assets:
   - Weapon icons
   - Character portraits
   - Story images
5. Create data entries for all new content
6. Run site generator
7. Write manual content (appearances, trivia)
8. Verify completeness against DLC marketing/patch notes
9. Commit and push
```

---

## Appendix C: Current Content Inventory

| Category | Current Count | Location |
|----------|---------------|----------|
| Weapons | 145 | /wdefs/ |
| People | 153 | /people/ |
| Missions | 350 | /missions/ |
| Gangsters | 58 | /gangsters/ |
| Enemy Families | 81 | /families/ |
| VIPs | 80 | /vips/ |
| Perks | 53 | /perks/ |
| Jobs | 49 | /jobs/ |
| Urban Legends | 9 | /chains/ |
| Character Stories | 4 | /flows/ |
| Goals | 3 | /goals/ |
| Weapon Classes | 9 | /wdefs/ |
| Civilians | 37 | /civilians/ |
| SWAT Units | 22 | /swats/ |
| Strategies | 15 | /strategy/ |
| Culture Refs | 68 | /culture/ |

---

## Appendix D: Tools Quick Reference

### FModel Setup for CBRC

1. Download from fmodel.app
2. Add game: `Crime Boss Rockay City`
3. Set game directory to Steam/EGS installation path
4. Set AES key (if encrypted; request from maintainer)
5. Load main .pak file
6. Navigate to `Game/00_Main/Gameplay/DataTables/`
7. Export as JSON

### UE4SS Setup

1. Clone github.com/UE4SS-RE/RE-UE4SS
2. Build or download release
3. Copy to game's Binaries/Win64 folder
4. Create Lua scripts for runtime data extraction
5. Run game with UE4SS loaded

### UnrealPak Commands

```bash
# List pak contents
UnrealPak.exe Game.pak -List

# Extract specific file
UnrealPak.exe Game.pak -Extract path/to/file.uasset

# Extract all
UnrealPak.exe Game.pak -Extract OutputDir/
```

---

## Summary: Minimum Viable Update Process

For a typical balance patch update:

1. **Extract**: Use FModel to get updated DT_WeaponDefinitions
2. **Transform**: Convert to wdefs.csv format (need transformation script)
3. **Generate**: Run site generator (need access to generator tool)
4. **Verify**: Spot-check generated pages against game
5. **Deploy**: Commit and push to GitHub Pages

**Blockers to Resolve**:
- [ ] Access to site generator tool OR documentation on building pages manually
- [ ] Transformation scripts for DataTable JSON → site data formats
- [ ] AES encryption key for any encrypted config files (if needed)
- [ ] Access to CrimeBoss .sav viewer repo (for save-dependent data)

---

*Document created: 2026-01-30*
*For: rockay.fans (Rockay Savvy)*
