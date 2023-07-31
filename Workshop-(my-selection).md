# A selection of workshops I am using or I have tested on different maps

This is a unsorted list of workshops I have at least tested (see "Outtakes" for the ones causing issues/trouble on my servers).

Some workshops are not listed here, but in the description of the installation&configuration of specific map versions (like "Winter on Chernarus", etc.)

## Basic workshops

### [CF Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036)

### [DF Dabs Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2307022759)

### [CFtools, Gamelabs](https://steamcommunity.com/sharedfiles/filedetails/?id=2464526692)

For the installation, create a file called `gamelabs.cfg` in your profiles directory. Do not add any additional file extensions. 

Inside this file, put following JSON configuration:
```json
{
	"debugEnabled": 0,
	"connectionVerification": 1,
	"serverId": "Server-Id",
	"apiKey": "API-Key",
        "preventDynamicItemPopulation": false
}
```
Replace the Server-Id and API-Key placeholders with your appropiate API information.

![image](https://user-images.githubusercontent.com/1233021/219865090-91256d6e-7475-4557-a94e-963b91264e3e.png)

### [Server Information Panel](https://steamcommunity.com/sharedfiles/filedetails/?id=1680019590)

Call the server panel pressing the PAUSE-key:
![image](https://user-images.githubusercontent.com/1233021/219865555-b2de6d1d-db85-45be-aecd-ff2778120a07.png)

Copy&paste the folder `/ServerPanel` into your `/config`folder.That folder contains the `ServerPanel.json`file.

![image](https://user-images.githubusercontent.com/1233021/219865480-3b2bc664-3491-4ee6-a457-25a101ac9f86.png)

As an example our json file:
```json
{
	"SERVERNAME": "Dovecote, Namalsk",
	"BUTTON1NAME": "DISCORD 'Dovecote'",
	"BUTTON1LINK": "https://discord.gg/M3haXyR7DC",
	"BUTTON2NAME": "WEBSITE",
	"BUTTON2LINK": "",
	"BUTTON3NAME": "DONATE",
	"BUTTON3LINK": "",
	"BUTTONTAB0NAME": "About us",
	"BUTTONTAB1NAME": "Server Rules",
	"BUTTONTAB2NAME": "Workshops",
	"BUTTONTAB3NAME": "Additional Information",
	"DISPLAYPLAYERINFO": 1,
	"DISPLAYPLAYERTAB": 1,
	"sServerTab0": [
		"This is somehow a family DayZ server, created for my sun and his friends.",
		"We found a lot of nice mods which make this server more interesting for children looking for advanture and fun.",
		"Base building is enabled (please report issues with base building via our Discord).",
		"We are trying to keep the survival aspect in focus.",
		"So, a few workshops have been implemented for not to overpower players and to make survival the most important aspect.",
		"   ",
		"Please let us know your impression of this server and the mods. ",
		"Feedback is allways very welcome - let us know what you are missing!"
	],
	"sServerTab1": [
		"We have only a few rules - please read these and follow'm!",
		"______________________________________________________________________________________________________________",
		"   ",
		"Do not be a dick! (Like placing explosive traps on a low populated server!)",
		"Respect the admins!",
		"Respect other players!",
		"No cheating!",
		"No obuse of glitches!",
		"No duping!",
		"No racism, neither in side chat, nor on VoIP!",
		"Please prevent KOS! Try talking first ;-)",
		"Raiding: The destruction of any building elements other than doors and gates is strictly forbidden!",
		"German or English in sidechat, only!",
		"______________________________________________________________________________________________________________",
		"   ",
		"Any suspects? Do not communicate in side chat, but call an admin on our Discord!",
		"Our server is inspected by CFTools Cloud"
	],
	"sServerTab2": [
		"Workshops in use on this server:",
		"______________________________________________________________________________________________________________",
		"   ",
		"Namalsk Island and Survival",
		"SkyZ",
		"Unlimited Stamina (I may will remove that to make it a bit more 'hardcore' ;-)",
		"Server Information Panel",
		"Inventory Move Sounds",
		"Better Snap Sounds",
		"Inventory Plus",
		"Spawners Bubaku",
		"EDO Weapons plus Ammunition Expansion",
		"ER7 Gauss Rifle",
		"NBC Cases",
		"Windstrides Clothing Pack",
		"Namalsk Clothing Expansion",
		"LoftDModGR Clothes Pack",
		"Bloody Nightmare Winter Camo Sets",
		"More Food",
		"Additional Medical Supplies",
		"Bloodsucker aka 'dbo Creatures'",
		"EVR Zombie Trigger",
		"   ",
		"... and the new workshop by HERPSPERR providing a first completely enterable building (the Military Barrack 5)",
		"______________________________________________________________________________________________________________",
		"   ",
		"Experimental mods:     Zen Trees",
		"''''''''''''''''''",
		"______________________________________________________________________________________________________________",
		"   ",
		"Other workshops will follow on your desire and after checking the mod compatibility.",
		"______________________________________________________________________________________________________________",
		"   ",
		"Removed mods:          Frozen Corpses - issues/conflicts with other mods",
		"'''''''''''''          VPP Map (removed to make it a bit more 'hardcore' ;-)"
	],
	"sServerTab3": [
		"Expect zombies at unexpected places, doing unexpected things!",
		"Be aware of destinators!",
		"______________________________________________________________________________________________________________"
	]
}
```

Fo further information please check https://github.com/LaGTeK/Server_Information_Panel/blob/master/%40Server_Information_Panel/ServerPanel/ServerPanel.json

![image](https://user-images.githubusercontent.com/1233021/219868790-e2f3cd17-0f34-4032-92f6-d81d4f3ef410.png)


### Simple Autorun

### Better Inspect

### Unlimited Stamina

### Communmity Online Tools
Inside the folder `/config/PermissionsFrameWork/Players` create a json file with your GUID/SteamID:

![image](https://user-images.githubusercontent.com/1233021/219866052-ea274a97-530c-4ee8-986e-5bbaa615942d.png) with the following content:

```json
	{
		"Roles": ["admin"]
	}
```

| Key | Operation |
| :---: | :--- |
| Y | Open the toolbar menue|
| INSERT | Toggle free camera; note: This teleporst your player to the position you looked at when exiting out of it |
| H | Teleports you to the position you are looking at |
| END | toggles keybindings on/off |

### Heatmap
DayZ Heatmap Visualization Tool

This tool is a small website you can open with any browser on your local PC to inspect heatmap files.
The tool requires javascript to be enabled!
At first server start a folder called Heatmap is created in your server profiles folder.
In this folder the movement data is saved at server shutdown.
How to use:

1. Open the index.html

2. Select the map at the top of the page.

3. Drag and drop any number of heatmap files into the browser window.

4. Click Merge Data and Map to generate a combined image you can save using right click context

If the map is not present but you have a image of the map and know the maps size you can use Local Map and select the image and set the size yourself.
Adding your own map:

1. Add a your map to the mapSelect element.

2. Add the size of your map to mapSize.

3. Add a link to the image of your map to mapImage.

4. Open the website in your browser

#### Heatmap for Namalsk
https://github.com/GarageMan/Namalsk-Map-for-workshop-Heatmap

## Stuff

### More Food

### CJ185 More Items

### Collectable items

### NBC case

### Additional Medic Supplies

### [Much Stuff Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1991570984)

MuchStuffPack is a collection of melee weapons, furniture items, retextures and much more.

The file `MSP_CodeLockConfiguration.json` will be created by the first run of the mod (directory `config/CodeLock`).

![image](https://user-images.githubusercontent.com/1233021/219865281-c32494cd-a4a4-4f83-89f6-661416579a40.png)

### [Mightys Military Gear – Base Storage](https://steamcommunity.com/sharedfiles/filedetails/?id=2789443787)
* Requirement: [Code Lock](https://steamcommunity.com/sharedfiles/filedetails/?id=1646187754)

### [Munghards Itempack](https://steamcommunity.com/sharedfiles/filedetails/?id=1734713776)
This is an itempack adding a plethora of new items to DayZ, all models and textures are made by myself excluding: sizla rolling papers and the brain model.

## Weapons

### Immersive NVG

### Ammunition Expansion

### Advanced Weapon Scopes

### EDO Weapons

### ER7 Gauss Rifle

## Clothing

### Clothing Inventory Fix

### Bloody Nightmare Winter Camo Sets 

### LoftD Mod GR Clothes Pack

### Modular Vest System

#### MVS Winter Camo

### Namalsk Clothing Expansion

## Animals and other creatures

### DayRats, Otter, Rabbits, Ravens, ...

### dbo creatures

### EVR Zombies

### Designators

## Environment

### dbo surface Namalsk

## Base Building

### BBP

### Building Fortification

### Codelock

### Build Anywhere

## Real Survival, Role Play

The following mods seem to be a good basic for a real survival feeling in DayZ, or for role playing:

### Workshops by Dumpgrah:

* [Ammo Making](https://steamcommunity.com/sharedfiles/filedetails/?id=2834392060)
* [Metallurgy Forging](https://steamcommunity.com/sharedfiles/filedetails/?id=2279476398)
* [Tanning & Leather Working](https://steamcommunity.com/sharedfiles/filedetails/?id=2382476310)

### [Vanilla++ Tanning & Coloring](https://steamcommunity.com/sharedfiles/filedetails/?id=2503521333)

### [Zeroy-FishingZ](https://steamcommunity.com/sharedfiles/filedetails/?id=1850623448)

### [Namalsk_Igloo](https://steamcommunity.com/sharedfiles/filedetails/?id=2306929525)

### [Raft](https://steamcommunity.com/sharedfiles/filedetails/?id=2668520000)

### [FarmingPlus 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=2728880040)

### Virus infection
* [VIRUS](https://steamcommunity.com/sharedfiles/filedetails/?id=1674233729) 

* [ZenVirus](https://steamcommunity.com/sharedfiles/filedetails/?id=2822531337)

### Workshops by BoomLay
* [BoomLay's Things](https://steamcommunity.com/sharedfiles/filedetails/?id=2860643107)
* [Boomlay's Craftables](https://steamcommunity.com/sharedfiles/filedetails/?id=2850695680)

### [RaG_BeeHive](https://steamcommunity.com/sharedfiles/filedetails/?id=2879040969)

### Workshops by DZR
* [DZR Rags by hands](https://steamcommunity.com/sharedfiles/filedetails/?id=2647375545)

* [DZR Disinfect by Boiling](https://steamcommunity.com/sharedfiles/filedetails/?id=2801107536)

### [SimpleMatch](https://steamcommunity.com/sharedfiles/filedetails/?id=2848676009) including a nice candle :-)

### Workshops by Zenarchist:
* [ZenOpenCansRock](https://steamcommunity.com/sharedfiles/filedetails/?id=2854695336)

* [Zen's Persistent Trees](https://steamcommunity.com/sharedfiles/filedetails/?id=2905487932)

* [Zen's Firewood Piles](https://steamcommunity.com/sharedfiles/filedetails/?id=2877877368)

* [ZenVirus](https://steamcommunity.com/sharedfiles/filedetails/?id=2822531337)

* [ZenLeftovers](https://steamcommunity.com/sharedfiles/filedetails/?id=2793619401)
 
* [ZenSleep](https://steamcommunity.com/sharedfiles/filedetails/?id=2799531123)

### [GarbageSearch](https://steamcommunity.com/sharedfiles/filedetails/?id=2208230845)

### Workshops by Hunterz

*
[Treasure](https://steamcommunity.com/sharedfiles/filedetails/?id=1982919196) plus [TreasurePhotos](https://steamcommunity.com/sharedfiles/filedetails/?id=2098595838)

* [Search For Loot](https://steamcommunity.com/sharedfiles/filedetails/?id=2863278667)

* [SpawnerBubaku](https://steamcommunity.com/sharedfiles/filedetails/?id=2482312670) - Zombies spawning at unexpected places!!

### [RaG_ChickenCoop](https://steamcommunity.com/sharedfiles/filedetails/?id=1982919196)