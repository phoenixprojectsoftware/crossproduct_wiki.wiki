> [!WARNING]  
> **THIS WIKI IS OUT OF DATE!** The new wiki for updates is located at: https://developer.valvesoftware.com/wiki/Half-Life:_Cross_Product/Updates

***

Since its release, *Half-Life: Cross Product Multiplayer* has been updated and expanded numerous times. As of 2025 the game has received 13 major updates, each bringing new maps, player models, and enhancements. In August 2021, when 2.6 released, it marked the start of the **Season Scheme** release model which The Phoenix Project Software now uses to develop updates for the game. 

Throughout its history, *Cross Product Multiplayer* has used two codebases. In 2019-2020, the game used the *creaTive Deathmatch Player,* a fork of Adrenaline Gamer by Martin Webrant. In 2021, The Phoenix Project Software switched the game over to the *Aura* codebase, which is still in use to this day. 

# creaTive Deathmatch Player (2019-2021)
## 1.1 (2020)
**1.1** was released just one day after the launch of the game (then known as *"Shooter Tourneys"*), on April 16, 2020. This update serves as a hotfix and a minor quality-of-life (QoL) update. It focused on resolving early compatibility issues and enhancing script functionality.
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
Version **2.1,** also known as **Season 2,** was a minor update focused on improving the game’s presentation. Though light on content, it marked a continued evolution of the game's branding and audio-visual identity. It was released on February 23, 2021.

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
  - **Multiplayer** > *Advanced settings*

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
- Fixed missing files for the **Blimpboom** map.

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
- Added missing **ALLSTAR** map (Xendance).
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
- Revamped lighting on **Subtransit** (now set at night-time).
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

Season 8 arrived on December 22, 2023 as a significant content update tied closely with the **Half-Life 25th Anniversary**, introducing new maps, gamemodes, VGUI overhauls, playermodels, and quality-of-life features, along with major fixes and polish across existing content. **Its signature colour was blue.**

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
- **Multiplayer tab** in Settings has been moved to the far left.
- Added new **flag textures** and team-based **playermodel textures**.
- Added **ambience updates** to maps:
  - Subtransit (sound adjustments)
  - City (lighting improvements)
- Added new lighting to the **Base** map.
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
A small post-release patch released on December 28, 2023 addressing Linux compatibility and map polish following the Season 8 update.

### **Fixes & Changes**
- Updated the **User Manual**.
- Fixed the **Displacer** not existing on the **Linux version**.
- Fixed **incorrect textures** and **missing lighting** on **Boot Camp**.

## Season 8, Patch II - 2.8.2 (2024)
A minor fix released on August 30, 2024 addressing map issues introduced during Season 8.

### **Fixes**
- Fixed the **Disposal** map being incorrect.

## Season 8, Patch III - 2.8.3 (2024)
A compatibility update released the day after the official *Half-Life* patch on October 2, 2024.

### **Fixes**
- Fixed the **in-game watermark** and **timer** appearing too small after the recent *Half-Life* update.

## Season 9: White Sands - 2.9 (2024)
**Season 9: White Sands (2.9),** named as a nod to *Mac OS Snow Leopard,* focused heavily on polish, performance, and quality-of-life improvements. While packed with features, its core intent was to refine and stabilise the game following previous major content updates. It was released on November 15, 2024. **Its signature colours were yellow & white.**

---

### **Additions**
- **New maps:**
  - *Doublefort* (originally by Underground)
  - *Bounfire* (by TheSpacePirate) [© CC-BY-NC 2022]
  - *Deathmatch Classic Map Pack*: *Ascension*, *Hierarchy*, *Labyrinth*
  - *Team Fortress Classic Map Pack*: *2fort*, *CZ2*, *Dustbowl*

- **New gamemodes:**
  - *One in the Chamber*
  - *Snipers* (plus team variant)
  - *Rockets*
  - *Team SWAT*
  - *Wild West* (357s only)
  - *Chill*
  - *Capture the Flag Rounds*
  - *Super Barnacle*
  - [EXPERIMENTAL] *Firefight* (Crossfire & Subtransit support)

- **New features:**
  - Animated main menu logo
  - Name tags over players
  - Shield low/depleted sound effects
  - New Displacer vent-slide and blue tunnel ammo area in Crossfire
  - Auto gamemode option: `sv_aura_gamemode_auto`. If on, detects if the current map supports CTF or DOM and auto-switches to those gamemodes.
  - *Adrian* and *Santa* (by Valve’s Steve Theodore) playermodels
  - Airstrike music in Crossfire
  - Adaptive music: `cl_music_enabled`
  - Controls for Theatre Mode and demo recording in the pause menu
  - Controller vibration support
  - HUD inventory plays sounds regardless of input method
  - HUD watermarks can be disabled (`hud_watermark`)
  - Viewmodel now retracts near walls and includes a falling effect
  - Viewmodel lag improved
  - Crowbar idle animations restored
  - Primary shotgun player animation added
  - Commands for banning Opposing Force ammo entities
  - AI nodes added to Crossfire

- **New supported gamemodes on existing maps:**
  - **Capture the Flag:** Crossfire (+ variants), Doublecross, Doublefort, Kasino
  - **Domination:** Base, Boot Camp, Bounfire, Doublecross, Doublefort, Dyce, Kasino, Kasino2, Outpost, Park, Snark Pit, StalkX, Subtransit, Walk

- **Alternate map versions without gimmicks:** Corssfire, Subtarnsit, Walk, Works

- **Team Fortress Classic content:**
  - **Maps:** 2fort, CZ2, Dustbowl
  - **Playermodels:** Civilian, Demoman, Engineer, HWGuy, Medic, Pyro, Scout, Sniper, Soldier, Spy

---

### **Changes & Fixes**
- Overhauled Guardian
- Optimised train track and tunnel height in Subtransit to prevent unfair deaths
- Revamped lighting on Bounce, Datacore, and Subtransit (now supports grate shots and accurate ambience)
- Overhauled gamemode list in the Command Menu
- Enhanced HUD: centered health/armor, resized properly, unified sprite style (thanks @SamVanheer)
- Crowbar now misses with randomized pitch
- New spawn loadout for CTF & Domination: MP5, Shotgun, Crossbow, Sniper Rifle
- Fixed Outpost enforcing wrong teamlist
- Rebalanced Gluon Gun (ammo: 5 → 2 uranium cells; new pitch)
- Improved grenade physics and crowbar net prediction
- Restored autoaim toggle (`sv_allow_autoaim`)
- Fixed rocket behaviour in `CONTENTS_SKY`
- Suit flatline disabled in Instagib-based modes
- New colour scheme and extended music in Kasino
- Updated Discord Rich Presence thumbnails
- Fixed upside-down logo in taskbar/window
- Location callout now includes health/suit status
- Mapcycle input simplified (no need for full path)
- Accurate menu “panel closed” sound
- Enhanced spawn sound effect
- HUD kill icons now scale with resolution
- Fixed shotgun ban command (`sv_aura_ban_shotgun`) not working properly
- Fixed Mall crash bug
- Fixed weapon reload bugs (e.g. M249)
- Cleaned up invalid maps in the default mapcycle files

#### **Half-Life 25th Anniversary Hotfixes**
- .357 damage: 40 → 50
- Hivehand reload speed increased (0.5s → 0.3s)
- All HUD elements correctly sized
- Integrated updated resources from Half-Life Unified SDK (special thanks: @SamVanheer, @JoelTroch)

---

### **Removals**
- Removed:
  - `cl_viewmodel_fov` command
  - Viewpunch toggles for: MP5, Hivehand, Displacer, Shock Rifle, M249, Gauss
  - CTF_Crossfire map (regular Crossfire now supports CTF)
  - Outdated Boot_Camp CTF file
  - Snark_Pit2 map
  - `cl_hud_lag_enabled` (now tied to `cl_viewmodel_lag_enabled`)
  - Reverb from Datacore

---

### **Special Thanks**
This update wouldn't have been possible without contributions from:

- **@SamVanheer** (Half-Life Unified SDK)
- **@JoelTroch** (Half-Life Updated SDK commits)
- …and various members of the **TWHL Discord**

## Season 9, Patch I - 2.9.1 (2024)
A festive patch bringing holiday-themed content, balance tweaks, polish, and several quality-of-life improvements, alongside improvements to maps and mechanics related to the new shield system. Released December 13, 2024.

---

### **Additions**
- `hud_watermark` setting now available in **Advanced Options**
- **Low ammo warning system**: ammo count flashes red & alert sound plays when ammo is low
- **New shield recharge damage sound**
- **Snow** texture material type added (prefix `N` in `materials.txt`)
- **Skyboxes added** from:
  - *Counter-Strike 1.6*
  - *DirectX SDK*
  - *HDSunset*
- **Holiday maps:**
  - `Penguin_Pit` – winter version of *Snark_Pit*
  - `Snowfire` – winter version of *Crossfire*
- **New typeface** in menus
- **New Human Grunt reload and kick sounds**
- Crosshairs now added to:
  - Crowbar
  - Pipe Wrench
  - Knife

---

### **Changes & Fixes**
- Fixed **shield regenerating** while dead or spectating
- Fixed **MP5 and Tau Cannon** fire rates not being predicted client-side
- Fixed **large watermark text** on lower resolutions
- Fixed **broken link** in Instruction Manual
- **Penguin viewmodel** now uses HEV arms
- Fixed **penguin deploy angle** (faces away from player now)
- Fixed **CTF announcer** lines being cut off
- Improved **out-of-bounds protection** in *Crossfire* and *City*
- Updated *Corssfire* & *Crossfire_Day* to match *Crossfire's* latest version
- Overhauled **lighting** on *Snark_Pit*
- Fixed **incorrect textures** in *Crossfire*
- **Subtarnsit** recompiled to match latest version of *Subtransit*

---

### **Gameplay Changes**
- **Unbanned Penguins** in *Arcade* mode
- **Unbanned Long Jump Module** in *Rockets* gamemode
  - Players now **automatically spawn** with the Long Jump in *Rockets*
- Replaced **double-barrel shotgun** sound

# Steam Release (2025-present)
## Season 9, Patch II - 2.9.2 (2025)
As part of the Steam Release in Summer 2025, the game underwent a large-scale patch update focusing on further QoL improvements in preparation for Season 10.
**Half-Life: Cross Product Multiplayer** officially launches on Steam with Version 2.9.2, marking a significant milestone in the game's development. This update introduces full Steam integration, a brand new VGUI2 server browser, support for modern controller input through Steam Input, and extensive quality-of-life changes. It enhances accessibility and stability, streamlines the menu UI, and refines core gameplay systems such as shield regeneration and gamemode balancing.

In addition to major under-the-hood improvements, the update brings visual and audio enhancements, new gamemodes, and revised map content in preparation for a broader audience. With legacy support retained and new systems layered on top, 2.9.2 lays the groundwork for a modernized yet faithful evolution of the original ZAMNHLMP experience under its new name.

---

### General Updates
- Official title updated to **Half-Life: Cross Product Multiplayer**
- Updated map and playermodel contents for the Steam release
- Holiday logo removed from the main menu
- Instruction Manual updated to reflect current mechanics and controls
- Default brightness settings tweaked for improved visual fidelity
- Default MOTD updated
- Fixed Shield Regeneration sound logic causing network channel overflows
- Shield Regeneration sounds are now predicted clientside
- Viewmodel arms now match playermodel color
- VGUI2 server browser added; VGUI1 remains for compatibility
- Fixed a bug where the game would try to precache "`shield_charge.wav`," despite the sound not existing
- Fixed a bug where player-deaths would create increased network traffic
- Fixed a bug where the "welcome-cam" would cause network channel overflows
- Fixed a bug where the shield would regenerate in the "welcome-cam"
- **Shield Regeneration** option removed from Custom Game settings, it's now set per gamemode automatically.
	- Exceptions to this rule are the Season 5 gamemodes, HLDM and SWAT
- New **team-based playermodels** for Capture the Flag, Domination, etc
- **Rebalanced majority of the weapons in the game**
- Added a new **killsound**

---

### Map Changes

#### Kasino
- Replaced props for visual consistency
- Switched from entity lighting to texture lights for better performance and fidelity

#### 2Fort
- **Ammunition and weapons** added throughout the map
- Added more spawn points around the map for **non-CTF gamemodes**, alongside **CTF team spawns** at the opposite side of both bases

#### Capture the Flag Maps
- CTF maps now compatible with all gamemodes
- Removed `CTF_` prefix from:
	- *Duff*, *Forsaken*, *Gauntlet*, *Omen*
- Added support for *Frenzy*
- Fixed an issue where a Red Team spawn on **Datacore** was placed inside the stairs, causing players to get stuck
- Spaced out team spawns on **Crossfire** and **Kasino**
- Moved the Blue Flag on **Crossfire** to the **corner building** next to the building where the flag originally was

#### Domination Maps
- Added support for:
	- **Compound**, **Duff**, **Forsaken**, **Gauntlet**, **Omen**, **Disposal**, **Radiated** & **Rocket_Frenzy**
- Relocated the Control Point on **Ascension** from the top of the stairs to the Server Room for better flow

#### Other
- Deathmatch Classic maps now feature weapon and ammo spawns

---

### Gameplay

#### New Gamemodes
- **Team Instant Gib**
- **Shotgun & Bow**, only the shotgun and precision weapons are allowed
- **Four-Team Arcade**
- **Four-Team Deathmatch**
- **GOAT**, only the *9mmAR + Sniper Rifle combo* is allowed

#### Gamemode Adjustments
- *Displacement* gametype updated to behave as an instagib mode
- All gamemodes now start players with full shields (except SWAT and Team SWAT)
- All weapons are now unbanned in Instant Gib
- Half-Life Deathmatch gamemode reverts to original Half-Life mechanics:
  - Default weapon damage
  - Movement speed
  - No suit regen; zero armor on spawn
- **Wild West,** **Penguin Wars,** and **creaTive Deathmatch** gamemodes removed
- The suit-flatline sound no longer plays in **SWAT**
- To improve balancing, Uranium-based weapons (e.g. Tau Cannon & Displacer) have been banned from CTF
- Capturing a control point in **Domination** now adds to the team's score every second
- You no longer score points for killing enemies in **Capture the Flag** and **Domination**
- Unrecognised gamemodes now appear as "Unknown" instead of "Half-Life"

---

### Options & Controls
- Removed the MP5 fire rate toggle
- Added "Drop Weapon" control bind
- New custom crosshair options added to Multiplayer Advanced
- Spawn system configuration options added in Custom Games
- Added `hud_playerid` to toggle player name display on aim
- Added configurable damage values for Opposing Force weapons
- Updated default damage values for several weapons to improve balance
- Fixed the wall rechargers ban command (`sv_aura_ban_recharg`) not working
- Removed **Location callout** control

---

### Miscellaneous Fixes & Enhancements
- Bullet hole decals now display correctly
- Pipe wrench heavy swing animation fixed
- Viewmodel visuals improved when jumping or landing
- Fixed a bug where you could reload the **M249** and the **9mm Handgun** if it had full ammo
- HEV wall-chargers & batteries no longer work if Shield Regeneration is on

---

### Audio
- New firing sound for Shock Rifle
- New sounds for Shield Regeneration
- Fixed a bug where shield regen sound would persist post-respawn

---

### Steam Integration
- Full Steam Input support:
  - Legacy SDL2 vibration removed
  - DualShock 4 and DualSense light bar support added
  - Xbox Elite compatibility likely supported
- Added **Steam Workshop** support
    > Create maps, gamemodes, models, sounds, and much more with the Steam Workshop. Aura SDK available now as a Tool on Steam.

---

### User Interface
- Capture the Flag HUD now shows:
  - Flag status (home/lost/stolen)
  - Flag carrier indicated with icon on scoreboard
- Net graph moved to bottom of the screen
- The **kill-feed** ("death notice") no longer uses sprites, it is now fully text-based
- Added **togglehud** command to quickly show/hide the HUD
	- Replaces the old **hudon/hudoff** commands
- New scoreboard font implemented
- Fixed an incorrect 'Close' button assignment in the Command and Spectator menus
- The menu ambience now plays again when you disconnect from a server
- Credits now display in the console (Credits map removed)
- Weapon HUD sprite (`hud_weapon`) removed from **Multiplayer Advanced** - now switched on automatically when viewmodel is disabled in the command menu
- Localization files updated

## Season 9, Patch III - 2.9.3 (2025)
The day following the Steam Release, on August 23, 2025, The Phoenix Project Software released a "day-two patch" to fix some issues in the game reported by players. 

---
### General Updates
- Fixed an issue where the server would crash on Linux
- Fixed an issue where Crossfire & Subtransit would crash the game under a heavy amount of players
- Added some missing team members to the in-game credits document
- Fixed an issue where the low ammo indicator would sometimes trigger, even if the player's weapon was at full capacity
---
### Map changes
- Added an extra light to one of the hallways in Subtransit
---
### Gameplay
- Reduced the Glock damage in the Halo gamemode
---
### User Interface
- Made the in-game HUD typeface easier to read with improved kerning