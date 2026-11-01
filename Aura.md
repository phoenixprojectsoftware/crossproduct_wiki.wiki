>[!WARNING]
>**THIS WIKI IS OUT OF DATE!** The new wiki for Aura and the Aura SDK is located at: https://developer.valvesoftware.com/wiki/Aura

***

>[!IMPORTANT]
> This article is a **stub.** It will be expanded upon in the future.

**Aura** is a codebase for Mutliplayer games on the *Half-Life* Engine, created by **The Phoenix Project Software.** It is the successor to creaTive Deathmatch Player, and debuted in 2021 with the release of *Half-Life: Cross Product Multiplayer* version 2.4.

It is a heavily-modified [fork](https://en.wikipedia.org/wiki/Fork_(software_development)) of *Adrenaline Gamer,* a *Half-Life* mod which released circa 2000 and was developed by Martin Webrant. Aura's clientside binary is a fork of [OpenAG](https://github.com/yalter/openag) by YaLTeR.

# Technologies
## Music Playback System
Aura's Music system runs under two methods; gamemode music and map music. There are certain gamemodes which do and do not have their own soundtrack. The behaviour of the `target_cdaudio` entity changes depending on the gamemode.
```cpp
		if (ARENA != AgGametype() && CTF != AgGametype() && LMS != AgGametype())
		{
			if (iTrack == -1)
			{
				CLIENT_COMMAND(pClient, "cd stop\n");
			}
			else
			{
				char string[64];

				sprintf(string, "cd play %3d\n", iTrack);
				CLIENT_COMMAND(pClient, string);
			}
		}
		else
		{
			ClientPrint(&pClient->v, HUD_PRINTCONSOLE, "Map music unavailable in this gamemode\n");
		}
```
## Steam Integration
### Input
Aura uses **Steam Input** for the integration of Controller Vibration and PlayStation Lightbar support.

## Viewmodel bob & viewpunch backported from Source 2013