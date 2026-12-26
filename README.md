![Arcane Triad key art](assets/arcane-triad-splash.jpg)

# Arcane Triad — Player Client & Game Guide

**Three factions · Five mages · One arena**

This repository hosts the official **Arcane Triad** player builds and the player guide. It contains **no source code**.

Playtest **v0.1.0**. The key art above is free to save for wallpapers or fan art.

## Download the player client

Get the latest player clients from the [v0.1.0 release](https://github.com/Tevishtszaat/ArcaneTriad-Releases/releases/tag/v0.1.0), or browse every release on the [Releases](https://github.com/Tevishtszaat/ArcaneTriad-Releases/releases) page.

| Platform | Download | Archive |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ArcaneTriad_Win64.zip](https://github.com/Tevishtszaat/ArcaneTriad-Releases/releases/download/v0.1.0/ArcaneTriad_Win64.zip) | About 363 MB |
| Linux (64-bit) | [ArcaneTriad_Linux64.zip on the v0.1.0 release](https://github.com/Tevishtszaat/ArcaneTriad-Releases/releases/tag/v0.1.0) | About 373 MB |

The Linux client is listed on the [v0.1.0 release page](https://github.com/Tevishtszaat/ArcaneTriad-Releases/releases/tag/v0.1.0) as `ArcaneTriad_Linux64.zip`. If that file is not attached yet, check back on the release page.

The Windows and Linux clients check this repository on startup and show an **Update available** notice in the lobby when a newer build is published. No Unity install is required.

### Windows quick start

1. Download `ArcaneTriad_Win64.zip`.
2. Unzip it into its own folder. Do not run the game from inside the zip.
3. Double-click `2_StartClient.bat` to open the lobby, or run `ArcaneTriad.exe` directly.
4. Build your mage in the lobby **Character** menu, then join a match. Builds lock once a match starts.

### Linux quick start

1. Download `ArcaneTriad_Linux64.zip`.
2. Unzip it into a dedicated folder.
3. Open a terminal in that folder and run `./start_client.sh`. The script marks `ArcaneTriad.x86_64` executable and opens the lobby.
4. Set up your class, skills, talents, pet, and gear in the lobby **Character** menu, then pick a server or host a local match with fill bots.

```bash
unzip ArcaneTriad_Linux64.zip -d ArcaneTriad
cd ArcaneTriad
chmod +x start_client.sh
./start_client.sh
```

## About the game

Arcane Triad is a three-team spellcaster arena game. Three factions — **Emberwake**, **Tidecall**, and **Thornveil** — battle across four large arenas to capture mana pools, hold shrines, and top the 45-second post-match leaderboard before rotating to the next map.

| | |
| --- | --- |
| Factions | 3 — Emberwake, Tidecall, Thornveil |
| Mage classes | 5 — 48 skills each, 9 on the hotbar |
| Arena maps | 4 — all scaled up to 240–280 m |
| Progression cap | Level 100 — persistent profiles and pets |

## Classes, skills & pets

| Class | Role | HP / Mana | Speed | Companion (Q) |
| --- | --- | --- | --- | --- |
| Cinderwright | Frontline pyromancer | 130 / 90 | 6.3 | Ashhound — fast melee ember hound |
| Galecaller | Mobile frost & storm mage | 106 / 110 | 6.8 | Stormwisp — floating ranged orb |
| Dawnmender | Healer, reviver & wall builder | 112 / 120 | 6.5 | Glimmermoth — heals nearby allies |
| Wellcaller | Pool control mage | 118 / 100 | 6.4 | Brineshell — heavy siege companion |
| Marrowbinder | Death mage & summoner | 110 / 100 | 6.3 | Cryptling — latching ghoul (damage over time) |

**Cinderwright.** Highest base health of the five classes. Built to push gates and brawl over shrines with heavy fire bursts and a fast melee hound. Signature spells include Magma Lance and Flare Burst.

**Galecaller.** Fastest runner on the field. Excels at flanking, kiting, and ranged pressure, backed by a hovering Stormwisp. Signature spells include Glacier Spike and Squall Pulse.

**Dawnmender.** Largest mana pool, and the dedicated healer. Single-target and group heals, ghost summoning, and resurrection, plus defensive walls that unlock as you level: Air Wall at level 1, then Water, Wood, and Stone Walls, up to **Bastion of Granite** at level 80. Signature spells include Sunthread, Mending Chorus, Beckon Spirit, and Rekindle.

**Wellcaller.** Anchors fights around capturable mana pools with beam siphoning, area bursts, and a heavy siege companion. Signature spells include Siphon Stream and Wellburst.

**Marrowbinder.** Turns fallen players' skeleton piles into up to four Bonewarden warriors, one raised per cast, with perks at levels 5, 10, and 15, while locking enemies down with Grave Grasp. Signature spells include Bone Shard and Grave Grasp.

- **Lobby Character menu.** Configure your class, gender (+1 STR / +1 STA for Male, +1 INT / +1 DEX for Female), stats, talents, pet, and gear before joining. Mid-match build changes are locked.
- **48 skills per class.** Equip any 9 onto hotbar keys `1`–`9`. Filter the Skills screen by All, DPS, Tank, Rogue, or Healer, and choose optional stronger skill tiers as you level.
- **Passive talent trees.** 3 trees per class (DPS, Tank, Rogue) with 171 ranks and one role capstone, paired with persistent profiles and level-bracket matchmaking.
- **Pets.** Level your companion up to level 100 across 3 pet talent trees and give it a custom name. Pet, Bonewarden, and bot speeds are tuned down slightly (0.85×) for cleaner combat pacing.

## Crystal gear & Crystal Merge

Collect and upgrade crystal equipment across 7 gear slots to customize your build between matches, then fuse spare crystals in the lobby's **Crystal Merge** tab.

- **Gear slots:** 7 slots, upgradeable from +1 to +9
- **Rarities:** Common, Rare, Epic, and Mythic
- **Inventory:** 40-slot bag with grouped and filtered views
- **Ring & amulet procs:** Venomkiss, Marrowfrost, Thornblood, Emberlash, Soulsiphon, Wraithstep, Stormtether

**Crystal Merge (3-to-1 fusion)**

- Lives in its own Crystal Merge tab inside the lobby Character menu.
- Drop 3 crystals into the merge slots to see a live fusion preview before combining.
- Grouped and filtered bag sorting helps you find matching crystals quickly.

## Arena maps, pools & shrines

**Hollow Hall (240 × 160 m).** Doubled in scale. Three walled team bases (Emberwake west, Tidecall north-east, Thornveil south-east), each with a raised keep and three gates. A ridge divides the east bases around the Gapwell choke pool, with Crownrise shrine on the central dais and Northfold and Southfold pools on side plateaus.

**Skyreach Keep (280 m diameter).** Doubled three-fold symmetric arena. Roads run from each outer base through its home pool (Emberfont, Tidefont, Thornfont) and up onto the central hub, with bridges crossing over neutral shrines to contested Highwell plateaus.

**Duskvault Catacombs (262 m diameter).** Sprawling underground cavern arena with vaulted chambers, sightline choke points, and multi-route shrine rotations.

**Obsidian Chasm (250 m diameter).** Deep cavern arena featuring 7 shrines and 6 capturable mana pools across elevated ledges and chasm crossings.

- **Faction-capturable mana pools.** Pools capture in 15% increments every 3 seconds toward the faction with the most players inside, shifting water color and beacons to match the owner. Raised stone rims and murky water slow wading speed to 70%.
- **Cast lock during pool capture.** Nobody can shoot or cast from inside a pool while it is transitioning, until it reaches 100%.
- **Stacking pool bonuses.** Each owned pool grants your faction +15% mana regen, +10% spell range, and +8% spell power (stacks up to 3). Track ownership with the `SHRN` and `POOL` HUD strips and floating world badges.
- **Destructible shrines & final 3-minute lockdown.** Shrines have 600 HP, slowly self-repair, restore in about 8 seconds with uncontested friendlies, and stop scoring while down. In the final 3 minutes, shrines lock down permanently and fallen players become wall-passing ghosts until revived by a Dawnmender.

## Lobby, leaderboard & updates

- Customize your mage in the lobby before a match: class, gender, hotbar skills, talent trees, pet, and crystal gear.
- After a match, a 45-second post-match leaderboard shows final standings and kill counts, then the game rotates to the next map.
- On startup, the client checks for a newer build and tells you in the lobby when one is available.

## Controls & Settings

| Action | Default key |
| --- | --- |
| Equipped skills hotbar | `1`–`9` (9 of 48 class skills) |
| Summon companion | `Q` |
| Companion stance (Defend / Attack) | `E` |
| Toggle first / third person | `V` |
| Open talents | `C` |
| Sprint | `Left Shift` |
| Crouch (60% height, 50% speed, lower hitbox) | Hold Left or Right `Ctrl` |
| Respawn at base (after 4 s) | `Space` |
| Pause menu & Settings | `Esc` |

**Settings menu (lobby and Esc)**

- **Video:** resolution, fullscreen or windowed, VSync, FPS cap, quality level, FOV, and mouse sensitivity.
- **Controls:** QWERTY, AZERTY, and Arrow presets, plus 21 rebindable keys that update live across gameplay and HUD prompts.

## Playtest notes

- The Linux client builds cleanly, but it has not yet been runtime-tested on a live Linux machine.
- In local bot matches, `Bot 1` occasionally drops around 30 seconds into a match.
- A few character models still use placeholder visuals while art swaps continue.
