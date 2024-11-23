**Gamemodes** in ZAMNHLMP are a featured inherited from AG under a system originally written by Martin Webbrant in Aura. Gamemodes use a unique CFG file within a folder in the ZAMNHLMP files. Each CFG file contains commands to be executed by the server which make up the settings of that gamemode. 

By using this system, developers and casual tinkers can create gamemodes alike without heaving to modify the actual C++ code of the game. In order to use special rules and mechanics that can't be defined by console commands, some gamemodes have their own **gametype,** which are defined within the code of the game and can't be changed by players.

> [!TIP]
> Except for CTF, gamemode CFGs ending with a two are Season 5 versions, which lack the **_Half-Life: Opposing Force_** content.

# Arcade
Players start with all weapons, max ammo and armour. When a player kills another, their ammo, health and armour are immediately refilled to max.
- CFG name: `arcade`, `arcade2` (Season 5) and `tarcade` (Team Arcade)
- Gametype: `arcade`

# Arena
In Arena, all players in the server take turn in 1v1 matches against each other preceded by a 10 second countdown.
- CFG name: `arena` and `arena2` (Season 5)
- Gametype: `arena`

# Barnacles
Players have only the Barnacle Grapple weapon.
- CFG name: `barnacle`, `tbarnacle` (Team Barnacles) and `superbarnacle` (Instagib variant)
- Gametype: `arcade`

# Boobies
Players have only "booby-trap" weapons: satchels, displacers, grenades, and tripmines.
- CFG name: `boobies`
- Gametype: `arcade`

# Crowbar Arena
Arena, but players have only the Crowbar weapon.
- CFG name: `cbar` and `tcbar` (Team Crowbar Arena)
- Gametype: `arena`

# Chill
Hangout, talk and explore. All weapons are banned in this gamemode.
- CFG name: `chill`
- Gametype: `ffa`

# creaTive Deathmatch
The original gamemode from 2019 and also the default. Players start with the MP5 and 75% health.
- CFG name: `creative` and `creative2` (Season 5)
- Gametype: `ffa`

# Capture the Flag
- CFG name: `ctf` and `ctf2` (Round-based variant)
- Gametype: `ctf`

# Displacement
Players have only the Displacer Cannon.
- CFG name: `displace`
- Gametype: `ffa`

# Domination
Two teams must capture and hold all the Control Points in a map.
- CFG name: `dom`
- Gametype: `dom`

# Free-for-all
- CFG name: `ffa` and `ffa2` (Season 5)
- Gametype: `ffa`

# Halo
Mimics the gameplay of *Halo* with decreased gravity. Players start with the 9mm handgun and assault rifle. The damage on the handgun is massively increased to mimic the overpowered magnum in *Halo.*
- CFG name: `halo`
- Gametype: `ffa`

# Hide & Seek
An experimental gamemode & gametype not yet fully implemented.
- CFG name: `has`
- Gametype: `hideandseek`

# Half-Life Deathmatch
HLDM as you know it.
- CFG name: `hldm`
- Gametype: `ffa`

# Instagib
One shot, instant kill. Be careful!
- CFG name: `instagib`
- Gametype: `instagib`

# Last Man Standing & Last Team Standing
Plays similarly to Arena; once you're dead, you can't respawn! The last person alive is the winner. Each round is preceded by a 5 second countdown.
- CFG name: `lms` & `lts`
- Gametype: `lms`

# One In the Chamber
Players have only one bullet in the handgun and one chance to get a kill. Once shot, they have only the crowbar until they die and respawn.
- CFG name: `oitc`
- Gametype: `instagib`

# Penguin Wars
Players have only the penguins - they're not as friendly as they look.
- CFG name: `pengwars`
- Gametype: `arcade`

# Rockets
Players have only the rocket launcher.
- CFG name: `rockets`
- Gametype: `instagib`

# Snipers
Players have only the sniper rifle.
- CFG name: `snipers` and `tsnipers` (Team Snipers)
- Gametype: `instagib`

# SWAT (Special Weapons And Tactics)
Mimics the iconic competitive SWAT gamemode from *Halo.* The speed is lowered, and shield regeneration is forced off.
- CFG name: `swat` and `tswat` (Team SWAT)
- Gametype: `ffa`

# Team Deathmatch
- CFG name: `tdm` and `tdm2` (Season 5)
- Gametype: `tdm`

# Wild West
Players have only the magnum.
- CFG name: `wildwest`
- Gametype: `instagib`