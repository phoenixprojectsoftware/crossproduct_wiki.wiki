**Gamemodes** in *Half-Life: Cross Product Multiplayer* are a featured inherited from AG under a system originally written by Martin Webrant in Aura. Gamemodes use a unique CFG file within the `gamemodes` folder in the game files. Each CFG file contains commands to be executed by the server which make up the settings of that gamemode. 

By using this system, developers and casual tinkers can create gamemodes alike without having to modify the actual C++ code of the game. In order to use special rules and mechanics that can't be defined by console commands, some gamemodes have their own **gametype,** which are defined within the code of the game and can't be changed by players.

> [!TIP]
> Except for CTF, gamemode CFGs ending with a two are their Season 5 versions, which lack the **_Half-Life: Opposing Force_** content.

> [!TIP]
> The following gametypes are available for use: `arcade`, `arena`, `ctf`, `dom`, `ffa`, `hideandseek`, `instagib`, `lms` and `sgbow`

# Arcade
Players start with all weapons, max ammo and armour. When a player kills another, they immediately get a refill.
- CFG name: `arcade`
- CFG name: `arcade2` | Season 5
- CFG name: `tarcade` | Team Arcade
- Gametype: `arcade`

# Arena
In Arena, all players in the server take turns in 1v1 matches against each other preceded by a 3 second countdown.
- CFG name: `arena`
- CFG name: `arena2` | Season 5
- Gametype: `arena`

# Barnacles
Players have only the Barnacle Grapple weapon.
- CFG name: `barnacle`
- CFG name: `tbarnacle` | Team Barnacles
- CFG name: `superbarnacle` | Instant Gib version
- Gametype: `arcade`

# Boobies
Players have only "booby-trap" weapons: satchels, displacers, grenades, and tripmines.
- CFG name: `boobies`
- Gametype: `arcade`

# Crowbar Arena
Arena, but players have only the Crowbar.
- CFG name: `cbar`
- CFG name: `tcbar` | Team Crowbar Arena
- Gametype: `arena`

# Chill
Hangout, talk and explore. All weapons are banned in this gamemode.
- CFG name: `chill`
- Gametype: `ffa`

# creaTive Deathmatch
The original gamemode from 2019 and also the default. Players start with the MP5 and 75% health.
- CFG name: `creative`
- CFG name: `creative2` | Season 5
- Gametype: `ffa`

# Capture the Flag
Capture the enemy teams flag and bring it back to your base!
- CFG name: `ctf`
- CFG name: `ctf2` | Round-based CTF, everyone starts over at spawn after a successful capture
- Gametype: `ctf`
> [!NOTE]
> It is recommended to use the `ctf` mapcycle for this gamemode.

# Displacement
Players have only the Displacer Cannon.
- CFG name: `displace`
- Gametype: `instagib`

# Domination
Two teams must capture and hold as many Control Points as they can in the map.
- CFG name: `dom`
- Gametype: `dom`
> [!NOTE]
> It is recommended to use the `dom` mapcycle for this gamemode.

# Free-for-all
Standard free-for-all with ZAMNHLMP settings.
- CFG name: `ffa`
- CFG name: `ffa2` | Season 5
- Gametype: `ffa`

# Halo
Mimics the gameplay of *Halo* with decreased gravity. Players start with the 9mm Handgun and MP5 Submachine Gun. The damage on the handgun is massively increased to mimic the overpowered magnum in *Halo.*
- CFG name: `halo`
- Gametype: `ffa`

# Hide & Seek
You don't need me to tell you what this is about.
- CFG name: `has`
- Gametype: `hideandseek`
> [!WARNING]
> This is an experimental gamemode & gametype and has not been fully implemented yet.

# Half-Life Deathmatch
HLDM as you know it. Player speed is decreased and suit regeneration is turned off.
- CFG name: `hldm`
- Gametype: `ffa`

# Instant Gib
One shot, instant kill. Be careful!
- CFG name: `instagib`
- CFG name: `tinstagib` | Team Instant Gib
- Gametype: `instagib`

# Last Man Standing & Last Team Standing
Plays similarly to Arena; except all players go against each other at once. Once you're dead, you can't respawn! The last player/team alive is the winner. Each round is preceded by a 5 second countdown.
- CFG name: `lms` & `lts`
- Gametype: `lms`

# One In the Chamber
Players have only one bullet in their handgun and only one chance to get a kill. Once shot, they have only the Crowbar until they die and respawn.
- CFG name: `oitc`
- Gametype: `instagib`

# Penguin Wars
Players have only the penguins - they're not as friendly as they look.
- CFG name: `penguins`
- Gametype: `arcade`

# Rockets
Players have only the Rocket Launcher.
- CFG name: `rockets`
- Gametype: `instagib`

# Shotgun & Bow
Players can only use the Shotgun and Crossbow which can be found around the map. They start off with a .357 Magnum to fend themselves with.
- CFG name: `sgbow`
- Gametype: `sgbow`

# Snipers
Players have only the Sniper Rifle.
- CFG name: `snipers`
- CFG name: `tsnipers` | Team Snipers
- Gametype: `instagib`

# SWAT (Special Weapons And Tactics)
Mimics the iconic competitive SWAT gamemode from *Halo.* The speed is lowered, armour is forced off and headshots deal more damage.
- CFG name: `swat`
- CFG name: `tswat` | Team SWAT
- Gametype: `ffa`

# Team Deathmatch
Team-based deathmatch. The team with the most frags wins the game!
- CFG name: `tdm`
- CFG name: `tdm2` | Season 5
- Gametype: `tdm`