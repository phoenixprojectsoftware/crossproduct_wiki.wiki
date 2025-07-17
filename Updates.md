Since its release, *Half-Life: Cross Product Multiplayer* has been updated and expanded numerous times. As of 2025 the game has received 13 major updates, each bringing new maps, player models, and enhancements. In August 2021, when 2.6 released, it marked the start of the **Season Scheme** release model which The Phoenix Project Software now uses to develop updates for the game. 

Throughout its history, *Cross Product Multiplayer* has used two codebases. In 2019-2020, the game used the *creaTive Deathmatch Player,* a fork of Adrenaline Gamer by Martin Webrant. In 2021, The Phoenix Project Software switched the game over to the *Aura* codebase, which is still in use to this day. 

# creaTive Deathmatch Player (2019-2021)
## 1.1 (2020)
**1.1** was released just one day after the launch of the game (then known as *"Shooter Tourneys"*), on April 16, 2020. This update server as a hotfix and a minor quality-of-life (QoL) update. It focused on resolving early compatibility issues and enhancing script functionality..
### Fixes
- Fixed incorrect creaTive Deathmatch Player version identifier.
- Fixed custom fonts not rendering correctly on the main menu.
### Additions
- Added script binds to the Keyboard Options menu for the Gauss Boost.
### Changes
- Adjusted the Gauss Boost Script to prevent it from locking the FPS to 111.

## 1.2 (2020)
**1.2** was released the same day as **1.1,** exclusively on GitHub. It introduced backend improvements and addressed scripting issues.
### Changes
- Fixed the Usespam script not working.
- Removed the broken Quickuse script.

## 1.3 (2020)
Version **1.3** was released on November 30, 2020 and was a content and polish update that introduced a new map, improved audio quality, and made visual enhancements to weapon models. It also reverted an experimental weapon change.

### **Additions**
- Added new multiplayer map: **BoomBox**.

### **Changes**
- Updated all weapon **viewmodels** to use **HEV Suit hands**, providing visual consistency with Half-Life's main protagonist.
- Improved the quality of **footstep sound effects**.

### **Removals**
- Removed the **ZAMN-Uzi**. The **Python** revolver was restored as its replacement.

# Rebrand (2021)
## Season 1 - 2.0 (2021)
Version **2.0** marked the beginning of a new chapter for the game, coinciding with its transition to the **Aura** codebase and the official adoption of its new name. It was released on February 10, 2021. This version also introduced the first wave of visual redesigns to the interface.

### **Major Changes**
- Renamed the game to ***Half-Life: Zombies Ate My Neighbours Multiplayer***.
- Updated the **main menu** with new **colours** and a **background** image to reflect the rebranding.

## Season 2 - 2.1 (2021)
Version **2.1, **also known as **Season 2,** was a minor update focused on improving the game’s presentation. Though light on content, it marked a continued evolution of the game's branding and audiovisual identity. It was released in March 2021 (exact date unknown).

### **Changes**
- Updated the **main menu music** to a new track, replacing the default theme.

## Season 4 - 2.4 (2021)
Version **2.4,** also known as **Season 4,** released on May 1, 2021 and introduced several quality-of-life improvements, audio enhancements, and performance fixes. It also marked the official transition to the **Aura** codebase, laying the groundwork for future seasonal updates.

### **Additions**
- Implemented **Discord Rich Presence** integration.
- Introduced **new sound effects** across multiple systems.
- Added **cl_bobtilt** command to allow players to toggle weapon tilt when moving.
- Replaced the old menu with a **new main menu** design.

### **Changes**
- Menu dialogs and option windows are now **clearer** and easier to read.
- Upgraded to the **Aura codebase**, improving stability and feature support.

### **Fixes**
- Fixed a performance issue that caused framerate drops when firing the **9mmAR**.
- Fixed a bug where **Aquafresh** incorrectly appeared in the playermodel selection list.

## Season 5 - 2.5 (2021)
Version **2.5**, also known as **Season 5**, and released on June 9, 2021, introduced a major overhaul to the game’s interface, content pool, and overall polish. This update included new maps, redesigned menus, a refined control scheme, and numerous bug fixes and additions. It also bundled **OpenAG Hotfix 1**, integrating various enhancements and fixes contributed by community developers.

### **Additions**
- New **main menu background** and **font**.
- New **sound effects** on *Crossfire*.
- New **music** tracks added globally and specifically for *Kasino*.
- New multiplayer maps:
  - **Cove**
  - **Dyce**
  - **Guardian**
- Added a **Credits** viewer accessible from the main menu.
- Added new options under:
  - **Game tab** in *Custom Games*
  - **Multiplayer > Advanced** settings

### **Changes**
- Rebranded controls menu from "**Shooter Tourneys Controls**" to "**ZAMNHLMP Controls**".
- Overhauled **content library** (maps, UI, sounds).
- Updated menu layout to remove previously unfilled gaps.
- Fixed **botched lighting** on *Crossfire*.
- Fixed low-quality playback of **Saplight music** on *Kasino2*.
- Fixed **Discord Rich Presence** icon not appearing when idle.
- Removed **unused or unneeded playermodels**.
- Removed **nude models** from the *KitKat* map set.
- Removed deprecated **usespam** script/command.

### **Mapping & Modding Support**
- Added **missing AG files**, including the **CTF FGD**, for custom map development.

---

### **OpenAG Hotfix 1**

Thanks to **@chinese-soup**, **@tmp64**, and **@czarsonszef**, the following enhancements and fixes were included in this version:

#### **New CVars and Commands**
- `cl_old_scoreboard` – Enables the classic scoreboard.
- `hud_rainbow 1` – Activates the **Rainbow HUD**.
- `customtimer` – Custom timer utility.
- `writemap` – Saves the current map name into `saved_maps.txt`.
- `cl_viewmodel_fov` – Adjusts weapon viewmodel FOV.
- `cl_viewmodel_ofs_*` – Controls viewmodel position offsets.

#### **Fixes & Improvements**
- Fixed **incorrect crosshair** while spectating.
- Fixed `cl_forceteammatemodel` behavior in spectator mode.
- Disabled **third-person view** in multiplayer.
- Fixed **ammo display misalignment** below 10 on the HUD.
- Made `hud_saytext_time` and `default_fov` save to `config.cfg`.
- Fixed HLTV ignoring `default_fov`.
- Improved **spectator VGUI controls**.
- Console chat messages now appear **instantly**.
- Additional spectator and config bugfixes.

## Season 5, Patch I - 2.5.1 (2021)
Released on June 15, 2021, this patch focused on adding new maps, improving multiplayer options, fixing critical bugs, and polishing gameplay mechanics and lighting.

### **Additions**
- New **menu background**.
- Added new **CTF maps**.
- New map: **City**.
- Added additional locations for players to find **Wesley**.
- Added controls to **vote and change teams**.
- Added more options to **Multiplayer > Advanced** settings.
- Sliders (e.g., volume, mouse sensitivity) now display **digits** for precise control.

### **Fixes & Improvements**
- Fixed lighting issues on the **Bounce** map.
- Further lighting improvements on **Crossfire**.
- Fixed low-quality playback of some **footstep sounds**.
- Removed **FOV setting** from Multiplayer Advanced.
- Added a **tau-proof kill trigger** on Crossfire to prevent players from avoiding the nuke event.
- Restored the original **Crowbar** sound.
- Fixed missing files on the **Blimpboom** map.

---

### **Aura Hotfix 1 – Aura 1.1**

#### Game Changes
- Fixed a **critical bug** where `sv_aura_give` commands were non-functional, restoring proper operation of game modes such as **CTF2**, **TDMX**, **Arcade**, and **Arena**.
- Players now **start in spectator mode** upon joining a server and must click to begin playing.
- Added server-side CVar `mp_chattime` to control how long to stay at the leaderboard when a match ends (default: 16 seconds).
- Added server-side CVar `mp_intermission_time` to set the duration of intermission (default: 15 seconds).
- Fixed flood protection from activating immediately after joining.

#### SDK Changes for Developers
- Fixed compilation issues on **Linux**.
- Implemented improvements to various **spawn systems**.

# Aura and the Seasonal Scheme (2021-present)

## Season 6: HECU - 2.6 (2021)
Released on August 28, 2021, version **2.6,** also known as **Season 6: HECU,** marked the "start of something new" for the game with dedicated seasonal content, each with a unique theme and signature colour, which is replicated in menus and the HUD. Season 6's signature colour was green.
### **Additions & Changes**
- Added **GNU/Linux support**.
- Updated manual and documentation.
- Ported **viewbobbing**, **viewmodel lag/sway**, and **smooth viewpunch angles** from Source 2013 (HL2).
- Removed **viewroll** effect.
- Added **footstep sounds for wooden surfaces**.
- Added command to toggle MP5 fire-rate: `sv_aura_mp5_old_rate` (1 uses old rate, 0 uses AG rate).
- Bounce map lighting further improved; now set to **night-time**.
- Increased 9mmAR max ammo carry to **240**.
- Fixed listen server configs overriding user options.
- Added new ambience sounds to **City**.
- Fixed muffled gamemode and map names in server browser.
- Added **viewpunch toggles** for Crowbar, Displacer, Gauss, Hivehand, MP5, and M249.
- Fixed tau cannon laser brightness scaling with charge time.
- Fixed Gluon Gun laser appearing too bright.
- Added **dynamic lighting for weapons**.
- Fixed Crowbar Arena spawning players with all weapons.
- Backported **Command Menu** from TFC, accessible mid-game via the "/" key.
- Added new Glock sounds.
- Egon now consumes **5 uranium cells at once**.
- Fixed spectator menu labels not displaying.
- Fixed multiple issues on **Crossfire** regarding shooting through red railings and clipping.
- Added new explosion sounds.
- Added material types to **Kasino2**.
- Added **night/day variants** for Crossfire and Bounce maps (`Crossfire_Day`, `Bounce_Day`).
- New map: **Flashback**.
- New menu background.
- Added **Opposing Force HUD**.
- Added **Opposing Force weapons**.
- Added **Opposing Force maps**.

## Season 7: Black Ops - 2.7 (2022)
Released on September 19, 2022, **Season 7: Black Ops (2.7)** added a variety of changes. Its **signature colour** was red.
### Additions
- Added **'Theatre'** option to the main menu.
- Added **FOV settings** to Advanced Options.
- Added **monster_wesley NPC**.
- Added music to **Cove**.
- Added options to adjust the height of **jumpspeed** and **speedometer** HUD counts. [OpenAG Hotfix 3]
- New menu music.
- Added more ambience to **Crossfire**.
- Added missing maps for **Discord Rich Presence**.
- Added developer tools (located in the `bin` folder).
- New menu background.
- Added **'Player List'** to menu for muting other players easily.
- Added `hud_speedometer` and `hud_jumpspeed` to the Command Menu.
- Added option to play a sound on killing a player.
- Added descriptions for all built-in maps.
- Added map descriptions and RPC images for the **Further Data** maps.
- Added **HUD sway**.
- Added **Infinite Ammo** command (`sv_aura_infinite_ammo`).
- Added ambience for **Bounce_Day**.
- Added voting options in the Command Menu.
- Added missing **ALLSTAR** map (by Xendance).
- Added a music playback system.

---

### Changes / Fixes
- Fixed playermodel previews not matching user colours.
- Fixed loud DSP issue on **Dyce**.
- Changed ambience on **Dyce**.
- Fixed minor audio issues.
- Changed HUD colour.
- Updated music on **Kasino** and **Kasino2**.
- Overhauled lighting on **Datacore**.
- Fixed broken invisible barriers and kill plains on **Crossfire**.
- Overhauled lighting on **Boot Camp** (excluding CTF Boot Camp).
- Fixed DSP issue on **Subtransit**.
- Blue Opposing Force weapon crosshairs.
- Blue spectator mode crosshairs.
- Fixed performance issues on **Kasino2**.
- Fixed missing skyboxes on **CTF_Outland** and **CTF_Gauntlet**.
- Fixed missing sound file on **Doublecross**.
- Revamped lighting on **Subtransit** (now night-time setting).
- Updated outdated Discord RPC images.
- Fixed robo model naming issue in TDM.
- **Penguin Wars** frag limit set to 7.
- Fixed **NoOP4** gamemodes not working.

---

### Removals
- Removed **gauss.cfg**.
- Removed hardcoded admin (Aura hotfix 2).
- Removed `agosinfo` command to prevent security exploits.
- Added command to auto-skip intermission at match end: `mp_intermission_skip_auto` (can be set in listen server settings).
- Removed unused `allow_spectators` command.
- Game now announces min/max timelimit when failing to vote.
- Players can vote to extend timelimit.

---

### Seasonal Content Additions
- Added **Rust** map (from *Call of Duty: Modern Warfare 2*).
- Added **Cove Night** variant.
- Added **Shipment** map (from *Call of Duty 4: Modern Warfare*).
- Added all maps from the **PS2 version of Half-Life**.
- Added **Further Data** maps: *rustmill*, *team9*, and *thehill*.
- Added Further Data models: *cannibal*, *ken*, *skeleton*, and *tmcm*.
- Added **Displacement** gamemode (Displacers only).
- Added 3 maps by Mr.Slavik: *Base*, *Compound*, & *Overpass*.

## Season 7, Patch I - 2.7.1 (2022)
This patch, released the same day as Season 7 itself, focused on correcting minor issues following the release of **Season 7: Black Ops**.
### **Fixes**
- Fixed incorrect **game title** displaying in the **Steam Library**.
- Fixed **missing localization files**.

## Season 7, Patch II - 2.7.2 (2022)
A small follow-up patch released on October 13, 2022 and focused on file cleanup and minor visual fixes.
### **Fixes & Changes**
- Restored **Blimpboom** to the game files.
- Removed broken **Kasino2 WAD** files.
- Fixed **texture mapping issues** on the rail in **Subtransit**.

## Season 8: Black Mesa Inbound - 2.8 (2023)
> _Working title during development: **Season 8: Legends of New Roma** (used until October 2023)_

Season 8 arrived on December 22, 2023 as a significant content update tied closely with the **Half-Life 25th Anniversary**, introducing new maps, gamemodes, VGUI overhauls, playermodels, and quality-of-life features, along with major fixes and polish across existing content.

---

### **Additions**
- New gamemodes:
  - **Barnacles Only**
  - **Domination**
  - **SWAT**
  - **Teamplay** variants of **Arcade**, **Barnacles**, and **Crowbar Arena**
- New maps:
  - **Mall**
  - **Contamination**
  - **Disposal** (labelled *Radiated*)
  - **Pool Party**
  - **Rocket Frenzy**
- Added **Hex** from *Deathmatch Classic*.
- Overhauled **HUD assets**.
- Overhauled **VGUI** interface (_25th Anniversary style_).
- **New intro video** on game launch.
- New shotgun sound.
- Set **Gasworks** time-of-day to dusk.
- Unique game icon for **window title and Steam library**.
- Added **Proto-Barney**, **Ivan the Space Biker**, **Too Much Coffee Man**, and **Skeleton** playermodels (_25th Anniversary content_).
- Added **suit power regeneration** mechanic.
- Option to enable/disable suit regeneration in **Create Server** settings.
- Added **binds for swapping to specific weapons** quickly.
- Added **control bind** for calling out player location.
- Added **drop flag keybind** to Controls page and Command Menu.
- Added **mini scoreboard** display options in Advanced User Options.
- Command Menu additions:
  - Demo recording toggle (start/stop automatically)
  - `hud_jumpspeed` and `hud_speedometer`
- Added **Multiplayer tab** in Settings menu (now moved to far left).
- Added new **flag textures** and team-based **playermodel textures**.
- Added **ambience updates** to maps:
  - Subtransit (sound adjustments)
  - City (lighting improvements)
- Added new **lighting to Base** map.
- Added **experimental content** (not recommended for recreational use yet):
  - **Hide & Seek** gametype
  - **Lowered crosshair**

---

### **Fixes & Improvements**
- Corpses now function as intended.
- Fixed broken player animations.
- Fixed reversed conveyor belts on **Subtransit**.
- Fixed broken lighting on **Subtransit**, **Crossfire**, and **Kasino2**.
- Fixed performance issues on **Kasino2**.
- **Kasino2** no longer strips weapons on spawn.
- Minor audio tweaks on **Kasino2**.
- Replaced broken **DMC WAD**.
- Fixed issue in **Arcade**-style gamemodes where the **Barnacle** was the default weapon. Now properly defaults to the **9mmAR**.
- Fixed banned items dropping in **Penguin Wars**.
- Overhauled **Kasino** lighting and removed provocative textures.
- Revamped **Guardian** map.
- Adjustments to viewbob.
- HUD now scales properly on **4K+ displays**.

---

### **Removals**
- Removed unnecessary entities from **Subtransit**.
- Removed unused models.
- Removed obsolete `cbcup.cfg` gamemode config.
- Removed test maps.

---

### **Special Thanks**
- Huge thanks to **@SamVanheer** and **@SlaveMaster** on GitHub for their contributions to this release.

## Season 8, Patch I - 2.8.1 (2023)

## Season 8, Patch II - 2.8.2 (2023)

## Season 8, Patch III - 2.8.3 (2024)

## Season 9: White Sands - 2.9 (2024)

## Season 9, Patch I - 2.9.1 (2024)

# Steam Release (2025-present)
## Season 9, Patch II - 2.9.2 (2025)