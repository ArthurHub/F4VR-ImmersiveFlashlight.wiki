A highly versatile and configurable Pip-Boy flashlight replacement mod that allows the player to hold the flashlight in hand, attach it to the head, or mount it on a weapon, with separate per-mode settings for beam intensity, distance, spread, color, and gobo.


## Usage
* Long-press offhand trigger to turn flashlight on/off (default F4VR).
* Bring hand close to head or other hand and press grab to switch flashlight location.
* Configure via FRIK configuration UI (hold both thumbsticks for 2 seconds).


## Features:
* Multiple flashlight modes: 
  * In-hand flashlight - held in player right or left hand as a stick flashlight directed by player hands.
  * Head-mounted flashlight - headlamp on player head following player head direction.
  * Weapon-mounted flashlight - attached to a non-melee weapon and following weapon direction in two-handed mode.
* Switch flashlight between head and hands by grabbing when close to head or other hand.
* Configurable flashlight beam: 
  * Intensity - how bright the beam is
  * Distance - how far object from the player are illuminated
  * Spread - how wide the field of view of the beam is
  * Color - the RBG color of the beam
  * Gobo - the pattern of the beam light
* Configuration is per flashlight mode allowing distinct flashlight type.
* In-game and live configuration of flashlight beam via simple UI.
* Immersive auto switch primary hand from in-hand flashlight to weapon mounted when weapon equipped, switch flashlight hand on melee weapon.


## Planned Features:
* Show Actual flashlight in player hand.
* Restrict head-mounted only to specific headgear (helmets).
* Restrict weapon mounted only if weapon has flashlight attachment (integrate with other mods).
* TBD.


## Installation:
* Requirements: 
  * [F4SEVR](https://f4se.silverlock.org/)
  * [VR Address Library](https://www.nexusmods.com/fallout4/mods/64879)﻿
  * [FRIK v77](https://www.nexusmods.com/fallout4/mods/53464)﻿ and above
* Install as normal through your mod manager or extract into "data" folder.
* There is no esp and load order is unimportant.


## Incompatibilities:
* FRIK v76 and below: need to disable FRIK flashlight manually in FRIK.ini (bRemoveFlashlight)
* Other flashlight mods? (TBD)


## Mod Recommendations:
* [Comfort Swim VR](https://www.nexusmods.com/fallout4/mods/94647) - Fixes the terrible swimming mechanic.﻿
* [Virtual Holsters](https://www.nexusmods.com/fallout4/mods/51224)﻿ - Realistic holstering and sheathing to the body.



## Source Code:
GitHub: [ArthurHub/F4VR-ImmersiveFlashlight](https://github.com/ArthurHub/F4VR-ImmersiveFlashlight)


## Credits / Thanks:
* Modding is built on the community. I couldn't do it without people public code.
* Ryan-rsm-McKenzie-alandtse and other [CommonLib](https://github.com/alandtse/CommonLibVR/tree/vr) contributors.
* RollingRock-alandtse-shizof-CylonSurfer for open source mods like FRIK, VirtualHolsters, etc. to learn and adopt code from.
* CylonSurfer for implementation of flashlight head/hand switch in FRIK for inspiration.
* Other flashlight mods, like [Pip-Boy Flashlight](https://www.nexusmods.com/fallout4/mods/10840)﻿, I took inspiration from.