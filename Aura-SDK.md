>[!WARNING]
>**THIS WIKI IS OUT OF DATE!** The new wiki for Aura and the Aura SDK is located at: https://developer.valvesoftware.com/wiki/Aura

***

The **Aura SDK** is a comprehensive set of tools, source files, and resources developed by The Phoenix Project Software to enable the creation of custom content for **Aura,** the enhanced multiplayer framework built atop the GoldSrc engine.

Originally released alongside Aura 1.0 in 2021, the Aura SDK has served as the foundation for modding, mapping, and extending *Half-Life: Cross Product Multiplayer.* In Summer 2025, it was also made available on Steam as part of the *Cross Product Multiplayer* Steam Release Update. However, the full source code for Aura itself is only available in the GitHub repositories - [Aura-SE](https://github.com/phoenixprojectsoftware/aura-se) & [Aura-CL](https://github.com/phoenixprojectsoftware/aura-cl).

# Contents
## SourceCode
This folder contains the complete source code for the Aura-CL (`client.dll`) and Aura-SE (`aura.dll`) libraries. Developers can build upon the multiplayer enhancements introduced by Aura, including but not limited to:
- Custom gametypes
- VGUI2 support
- Steam Input & Workshop integration
- Custom console variables and command systems
- Item Cache System

>[!IMPORTANT]
> As it is constantly updated, the Source Code for Aura is only available on the GitHub version. The Steam Tool is only updated alongside the game.

## MapFiles
Includes the `.rmf` source files for official maps featured in *Cross Product Multiplayer* - as well as reworks of HLDM maps based on fan-recreations and decompilation references. These files can be opened in Valve Hammer and are ideal for learning best practices in layout, entity placement, and game logic. Developers & add-on creators can use these as a reference and/or create "remixes" of official levels for the Steam Workshop.

>[!IMPORTANT]
> The Phoenix Project Software urges that you use JACK and its bundled compilers as the level editor. Use of Valve Hammer Editor 3.x and TrenchBroom are *strongly* discouraged.

>[!TIP]
> When creating your own maps, you should stick to the naming scheme seen in *Cross Product Multiplayer* and *Halo: GoldSource,* where map names generally stick to one word and start with a capital letter - examples are "Crossfire," "Leveled," "Chiron," "Guardian," "Waypoint," "Bounce," and so forth. The Phoenix Project Software discourages add-on creators and developers alike from naming their maps with cryptic names such as "dm_map_v3_final_istg.bsp".

## ModelSources
Contains some of the model sources from *Cross Product Multiplayer.*

## TextureSources
A collection of HD-res images used to create certain textures in *Cross Product Multiplayer*.

## Tools
The collection of custom-built tools by The Phoenix Project Software, which are expanded and updated over-time.

### Spectra
***Spectra*** is a command-line utility to convert PNG files to TGA format, preserving alpha channels. Useful for preparing thumbnails for Workshop add-ons, which is required.

### Harbinger
***Harbinger*** is a **command-line-interface** (CLI) tool included in the **Aura SDK** by The Phoenix Project Software. It was created in 2025 as a quick and simple way of uploading Add-ons to the Steam Workshop for *Half-Life: Cross Product Multiplayer.*

See: https://github.com/phoenixprojectsoftware/crossproduct_wiki/wiki/Harbinger