> [!WARNING]  
> **THIS WIKI IS OUT OF DATE!** The new wiki for gamemodes is located at: https://developer.valvesoftware.com/wiki/Half-Life:_Cross_Product/Gamemodes

***

**Gamemodes** in *Half-Life: Cross Product Multiplayer* are a feature inherited from AG under a system originally written by Martin Webrant in Aura. Gamemodes use a unique CFG file within the `gamemodes` folder in the game files. Each CFG file contains commands to be executed by the server which make up the settings of that gamemode. 

By using this system, developers and casual tinkers can create gamemodes without having to modify the actual C++ code of the game. In order to use special rules and mechanics that can't be defined by console commands, some gamemodes have their own **gametype,** which are defined within the code of the game and can't be changed by players.

To play on one of these gamemodes, simply type its CFG name into the **Gamemode** entry box in the Create Server settings or in the console. Additionally, the **Command Menu** in-game (forward-slash key by default) also provides a list of gamemodes you can choose from.

> [!TIP]
> Gamemode configs that end with `S5` is their Season 5 versions, which lack any content added to the game after then (e.g. automatic suit regeneration and the *Half-Life: Opposing Force* weapons.)

# Arcade
Players start with all weapons and max ammunition. When a player kills another, they immediately get a refill. A good mode to get a feel for the weapons.
- CFG name: `arcade`
- CFG name: `arcadeS5` | Season 5
- CFG name: `tarcade` | Team Arcade
- CFG name: `tarcade4` | Four-Team Arcade
- Gametype: `arcade`

<!--
# Arena
All players in the server take turns in 1v1 matches against each other preceded by a 3 second countdown.
- CFG name: `arena`
- CFG name: `arenaS5` | Season 5
- Gametype: `arena`
-->

# Barnacles
Players have only the Barnacle Grapple weapon.
- CFG name: `barnacle`
- CFG name: `tbarnacle` | Team Barnacles
- CFG name: `superbarnacle` | Instant Gib version
- Gametype: `arcade`

# Boobies
Players have only the "booby-trap" weapons: satchels, displacers, grenades, and tripmines.
- CFG name: `boobies`
- Gametype: `arcade`

<!--
# Crowbar Arena
Arena, but players have only the Crowbar.
- CFG name: `cbar`
- Gametype: `arena`
-->

# Chill
Hangout, talk and explore. No harm can come to you or others.
- CFG name: `chill`
- Gametype: `ffa`

# Capture the Flag
Capture the enemy teams flag and bring it back to your base!
- CFG name: `ctf`
- CFG name: `ctf2` | Round-based CTF, everyone starts over at spawn after a successful capture
- CFG name: `ctfS5` | Season 5
- Gametype: `ctf`
> [!NOTE]
> It is recommended to use the `ctf` mapcycle for this gamemode.

# Displacement
Players have only the Displacer Cannon.
- CFG name: `displace`
- Gametype: `instagib`

# Domination
Two teams must capture and hold as many Control Points as they can on the map.
- CFG name: `dom`
- CFG name: `domS5` | Season 5
- Gametype: `dom`
> [!NOTE]
> It is recommended to use the `dom` mapcycle for this gamemode.

# Free-for-all
Standard free-for-all with ZAMNHLMP settings.
- CFG name: `ffa`
- CFG name: `ffaS5` | Season 5
- Gametype: `ffa`

# GOAT
Players only have the 9mmAR + Sniper Rifle **combo** and begin with 1 health point until they get a kill. Play wisely.
- CFG name: `goat`
- CFG name: `tgoat` | Team GOAT
- Gametype: `arcade`

# Halo
Mimics the gameplay of *Halo* with decreased gravity. Players start with the 9mm Handgun and MP5 Submachine Gun. The damage on the handgun is massively increased to mimic the overpowered magnum in *Halo.*
- CFG name: `halo`
- Gametype: `ffa`

<!--
# Hide & Seek
You don't need me to tell you what this is about.
- CFG name: `has`
- Gametype: `hideandseek`
> [!WARNING]
> This is an experimental gamemode & gametype and has not been fully implemented yet.
-->

# Half-Life Deathmatch
HLDM as you know it. Reverts nearly all settings to their *Half-Life Deathmatch* counterparts. Player speed has also been decreased and automatic suit regeneration is turned off.
- CFG name: `hldm`
- Gametype: `ffa`

# Instant Gib
One shot, instant kill. Be careful!
- CFG name: `instagib`
- CFG name: `tinstagib` | Team Instant Gib
- Gametype: `instagib`

<!--
# Last Man Standing & Last Team Standing
Plays similarly to Arena; except all players go against each other at once. Once you're dead, you can't respawn! The last player/team alive is the winner. Each round is preceded by a 5 second countdown.
- CFG name: `lms` & `lts`
- Gametype: `lms`
-->

# One In the Chamber
Players have only one bullet in their handgun and only one chance to get a kill. Once shot, they have only the Crowbar until they die and respawn.
- CFG name: `oitc`
- Gametype: `instagib`

# Rockets
Players have only the Rocket Launcher.
- CFG name: `rockets`
- Gametype: `instagib`

# Shotgun & Bow
Players have only the Shotgun and Crossbow.
- CFG name: `sgbow`
- Gametype: `sgbow`

# Snipers
Players have only the Sniper Rifle.
- CFG name: `snipers`
- CFG name: `tsnipers` | Team Snipers
- Gametype: `instagib`

# SWAT (Special Weapons And Tactics)
Mimics the iconic competitive SWAT gamemode from the *Halo* series. Player speed has been decreased, armour is forced off and headshots deal more damage. Only precision weapons can be used.
- CFG name: `swat`
- CFG name: `tswat` | Team SWAT
- Gametype: `swat`

# Team Deathmatch
Team-based deathmatch. The team with the most frags wins the game!
- CFG name: `tdm`
- CFG name: `tdmS5` | Season 5
- CFG name: `tdm4` | Four-Team Deathmatch
- Gametype: `tdm`