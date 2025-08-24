***
Basics workshops:

[Notifications](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#notifications)

[Restart Warner](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#restart-warner)

[CFtools Gamelabs](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#cftools-gamelabs)

[Server Information Panel](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#server-information-panel)

[Community Online Tools](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#communmity-online-tools)


[VanillaPlusPlus Map](https://steamcommunity.com/sharedfiles/filedetails/?id=1623711988)

[Tombstone V++ Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2395118966)

[VPP Map GPS Required](https://steamcommunity.com/sharedfiles/filedetails/?id=2897917409)

[MiniMao Relocated](https://steamcommunity.com/sharedfiles/filedetails/?id=2979165671)

[MiniMap GPS Requirement](https://steamcommunity.com/sharedfiles/filedetails/?id=2887860968)

[Basic Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2270215132)

[Tombstone Basic Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2442126356)

[Basic Map GPS Requirement](https://steamcommunity.com/sharedfiles/filedetails/?id=3004013776)

[BasicMap_Markers_125fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3260361825)

[Basic_Territories_Updated](https://steamcommunity.com/sharedfiles/filedetails/?id=2999534116)

Stuff:

[BMC Case](https://steamcommunity.com/sharedfiles/filedetails/?id=2947657786)

[AdditionalMedicSupply](https://steamcommunity.com/sharedfiles/filedetails/?id=2579252958)

[Much Stuff Pack](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#much-stuff-pack)

[Mightys Military Gear - Base Storage](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#mightys-military-gear--base-storage)

[Munghards Itempack](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/Workshop-(my-selection)#munghards-itempack)

[placeholder]()




***

# A selection of workshops I am using or I have tested on different maps

This is a unsorted list of workshops I have at least tested (see "Outtakes" for the ones causing issues/trouble on my servers).

Some workshops are not listed here, but in the description of the installation&configuration of specific map versions (like "Winter on Chernarus", etc.)

## Basic workshops

### Notifications
[Notifications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)
"Per popular request via this mod we have made it possible to have it send notifications when Battle Eye Messages come through:"
```json
{
    "ConfigVersion": "1",
    "EnableBattlEye": 1,    //1 = Enabled
    "StopSpam": 1,          // 1 = Enabled
    "BattlEyeIcon": "Notifications/gui/data/notifications.edds", // This is the path to the notification image to use
    "BattlEyeHeading": "Server Message",                         // This is the heading for the message
    "BattlEyeKeywords": [   // This is a list of key words that it will look for to 
                            //  know to send the message to notification system, if the message starts with "[N]" it will remove "[N]" from the message
        "Restart",
        "Shutdown",
        "[N]"
    ]
}
```

To display messages send by CFtools, you have to put `[N]`in front of the text to be displayed:

```
[N]This server will restart on 01:00 AM, 07:00AM, 01:00 PM, and 07:00 PM (CEST).
```

![image](https://github.com/user-attachments/assets/c0d7ce27-ff8f-4e3c-b92b-c45d78056b0a)

### Restart Warner
[RestartWarner](https://steamcommunity.com/sharedfiles/filedetails/?id=3369106986)
A configuration file will be created at the first start of that mod: ´$profileRestartWarner/RestartWarner.json´:
```json
{
    "version": 2,
    "debug_log_level": 1,
    "environment": 1,
    "messages": [
        {
            "restart_message_until_before_number": "(Global) Admin: Server is restarting in",
            "restart_number_unit": "minutes",
            "hide_chat_message": 0,
            "subtract_from_restart_number_minutes": 0,
            "start_warning_at_minute": 5,
            "is_mod_update": 0
        },
        {
            "restart_message_until_before_number": "(Global) Admin: Server is going down in",
            "restart_number_unit": "seconds",
            "hide_chat_message": 0,
            "subtract_from_restart_number_minutes": 3,
            "start_warning_at_minute": 8,
            "is_mod_update": 1
        }
    ]
}
```

### CF Community Framework
[CF Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036)
Mandatory for mostly any workshop :-)

### DF Dabs Framework
[DF Dabs Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2307022759)
Mandatory for a lot of workshops :-)

### CFtools, Gamelabs
[CFtools, Gamelabs](https://steamcommunity.com/sharedfiles/filedetails/?id=2464526692)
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

### Server Information Panel
[Server Information Panel](https://steamcommunity.com/sharedfiles/filedetails/?id=1680019590)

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

### Autorun
Either us [Simple Autorun](https://steamcommunity.com/sharedfiles/filedetails/?id=2264162971), or [SIX-DayZ-Auto-Run](https://steamcommunity.com/sharedfiles/filedetails/?id=1781132597)

### Better Inspect

### Unlimited Stamina

### Communmity Online Tools
Inside the folder `$profile/PermissionsFrameWork/Players` create a json file with your GUID/SteamID:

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

## Maps
### Namalsk Tourist Map
[Namalsk Tourist Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2315833790)
### VanillaPlusPlusMap
[VanillaPlusPlusMap](https://steamcommunity.com/sharedfiles/filedetails/?id=1623711988)

* [Tombstone V++ Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2395118966)
* [VPP Map GPS Requirement](https://steamcommunity.com/sharedfiles/filedetails/?id=2897917409)
* [MiniMap Relocated](https://steamcommunity.com/sharedfiles/filedetails/?id=2979165671)
* [MiniMap Gps Requirement](https://steamcommunity.com/sharedfiles/filedetails/?id=2887860968)

### Basic Map
[Basic Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2270215132)

* [Tombstone Basic Map](https://steamcommunity.com/sharedfiles/filedetails/?id=2442126356)
* [Basic Map GPS Requirement](https://steamcommunity.com/sharedfiles/filedetails/?id=3004013776)
* [BasicMap_Markers_125fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3260361825)
* [Basic_Territories_Updated](https://steamcommunity.com/sharedfiles/filedetails/?id=2999534116)

### Heatmap
DayZ Heatmap Visualization Tool

This tool is a small website you can open with any browser on your local PC to inspect heatmap files.
The tool requires javascript to be enabled!
At first server start a folder called Heatmap is created in your server profiles folder.
In this folder the movement data is saved at server shutdown.
How to use:

1. Open the file `index.html`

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
[NBC case](https://steamcommunity.com/sharedfiles/filedetails/?id=2947657786)

### Additional Medic Supplies
[AdditionalMedicSupplies](https://steamcommunity.com/sharedfiles/filedetails/?id=2579252958)

### Much Stuff Pack
[Much Stuff Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1991570984)

MuchStuffPack is a collection of melee weapons, furniture items, retextures and much more.

The file `MSP_CodeLockConfiguration.json` will be created by the first run of the mod (directory `$profile/CodeLock`).

![image](https://user-images.githubusercontent.com/1233021/219865281-c32494cd-a4a4-4f83-89f6-661416579a40.png)

### Mightys Military Gear – Base Storage
[Mightys Military Gear – Base Storage](https://steamcommunity.com/sharedfiles/filedetails/?id=2789443787)
* Requirement: [Code Lock](https://steamcommunity.com/sharedfiles/filedetails/?id=1646187754)

### Munghards Itempack
[Munghards Itempack](https://steamcommunity.com/sharedfiles/filedetails/?id=1734713776)
This is an itempack adding a plethora of new items to DayZ, all models and textures are made by myself excluding: sizla rolling papers and the brain model.

## Weapons
My advice: Do not use to much different weapon types and ammo types, because it will overwalm the loot (and stress players finding the right ammo and attachments to different weapons). Except you are providing a trader (which may sell standard ammo, but not .338 etc. ;-))

### Better Suppressors
[BetterSuppressors](https://steamcommunity.com/sharedfiles/filedetails/?id=1748044748)

### Suppression Mod
[SuppressionMod](https://steamcommunity.com/sharedfiles/filedetails/?id=2934318559)
>This mod focuses on the often overlooked but crucial tactic of suppressive fire and its impact on the battlefield.
>With this mod, players will experience the true power of suppressive fire as they unleash a hail of bullets upon their enemies. The mod includes realistic visual and audio effects to create an immersive experience adding to the chaos of the battlefield.

### CJ187-ImmersiveNVG
[CJ187-ImmersiveNVG](https://steamcommunity.com/sharedfiles/filedetails/?id=2852243529)

### Ammunition Expansion
[AmmunitionExpansion](https://steamcommunity.com/sharedfiles/filedetails/?id=2741271183)

### Advanced Weapon Scopes
[Advanced Weapon Scopes](https://steamcommunity.com/sharedfiles/filedetails/?id=2143128974)

### EDO Weapons
[EDO_WEAPONS](https://steamcommunity.com/sharedfiles/filedetails/?id=2780914191)
Requires AmmunitionExpansion!

### SNAFU Weapons
[SNAFU Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=2443122116)

### Mortys Weapons
[Mortys Weapons](https://steamcommunity.com/sharedfiles/filedetails/?id=2155726353)

### ER7 Gauss Rifle (for Namalsk servers!)
[GRW ER7 Gauss Rifle](https://steamcommunity.com/sharedfiles/filedetails/?id=2307022759)

## Clothing

### Clothing Inventory Fix

### Bloody Nightmare Winter Camo Sets 

### LoftDModGR Clothes Pack
[LoftDModGR Clothes Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=2745352757)
A huge mod in size (Gigabytes!) with a mass of very nice clothing!

#### Fix available for Namalsk in discord (DISCORD COD: PaxmxuNyaR)

### Modular Vest System
* [Modular Vest System](https://steamcommunity.com/sharedfiles/filedetails/?id=1962144102)
* [Modular Vest System - Reworked](https://steamcommunity.com/sharedfiles/filedetails/?id=2629595854)
* [Winter Camo For Modular Vest System](https://steamcommunity.com/sharedfiles/filedetails/?id=2295565562)

### My Backpacks
[My Backpacks](https://steamcommunity.com/sharedfiles/filedetails/?id=3397511811)

### Namalsk Clothing Expansion
[Namalsk Clothing Expansion](https://steamcommunity.com/sharedfiles/filedetails/?id=2319479581)

## Animals and other creatures

### DayRats, Otter, Rabbits, Ravens, ...
* [Ambient Animals Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3114410963)

### dbo_creatures
[dbo_creatures](https://steamcommunity.com/sharedfiles/filedetails/?id=2331035245)
The bloodsuckers for Namalsk! :-)

### EVR Zombies
[EVR Zombies](https://steamcommunity.com/sharedfiles/filedetails/?id=2896141950)
This mod adds a trigger for zombie spawns when the Namalsk EVR sequence occurs.

This mod is free to be repacked. The author Shroom may will remove this mod in the future and aproves to repack!

### Designators
This is one of the mods I highly recommend any real hardcore servers: [Designators](https://steamcommunity.com/sharedfiles/filedetails/?id=2097380865)

The following configuration was the one I used on my Namalsk server - I am not sure, if created it, or the mod author dir.

```c
void SpawnDesignators()
{
	Get_ab_DesignatorManager().SetLessIntrusiveAmbientSounds(true); 
	Spawn_BK_L16_Designators();
	Spawn_BK_T12_Designators();
	Spawn_BK_M06_Designators();
	Spawn_BK_T07_Designators();
	Spawn_BK_L02_Designators();
	Spawn_BK_L01_Designators();
	Spawn_Athena_Research_Institute_Designators();
	Spawn_Sebjan_Uranium_Mine_Designators();
	Spawn_Refugee_Camp_Vorkuta_Designators();
	Spawn_Refugee_Camp_Sebjan_Designators();
	Spawn_Vorkuta_Town_Designators();
	Spawn_Jalovisko_Fields_Designators();
	Spawn_Sebjan_Valley_Designators();
	Spawn_Athena1_Designators();
}

void Spawn_BK_L16_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 11);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"5967.580078 17.901400 6665.549805",
			"5965.979980 14.370800 6694.859863",
			"5995.149902 21.210100 6596.140137",
			"5972.509766 20.542601 6635.209961",
			"5997.879883 18.336700 6654.450195"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"5990.580078 17.901400 6674.149902",
			"6017.100098 14.370800 6702.040039",
			"6008.180176 21.210100 6602.660156",
			"5989.689941 20.542601 6625.189941",
			"5961.959961 18.336700 6695.850098"
		};
	}
	
	if (dice == 3)
	{	
		designatorPositions = {
			"5956.959961 17.901400 6666.459961",
			"5976.250000 14.370800 6697.290039",
			"6013.390137 21.210100 6572.169922",
			"5991.919922 20.542601 6611.370117",
			"5985.319824 18.336700 6738.000000"
		};
	}

	if (dice == 4)
	{
		designatorPositions = {
			"5970.060059 17.901400 6742.720215",
			"5969.089844 14.370800 6664.500000",
			"5997.790039 21.210100 6602.810059"
		};
	}

	if (dice == 5)
	{
		designatorPositions = {
			"5985.350098 13.392200 6716.850098",
			"5996.509766 19.731400 6650.799805",
			"5967.490234 20.733101 6632.600098"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"5997.470215 21.236200 6588.520020",
			"5997.910156 21.219601 6592.020020",
			"5998.870117 21.201000 6595.859863"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"5961.330078 21.045900 6631.589844",
			"6017.410156 13.915200 6691.669922"
		};
	}
	
	if (dice == 8)
	{
		designatorPositions = {
			"6009.399902 20.806900 6574.520020",
			"5998.029785 20.788300 6624.759766"
		};
	}
	
	if (dice == 9)
	{
		designatorPositions = {
			"6017.089844 17.102900 6627.899902"
		};
	}
	
	if (dice == 10)
	{
		designatorPositions = {
			"5984.990234 21.222401 6585.750000"
		};
	}
	
	if (dice == 11)
	{
		designatorPositions = {
			"5965.870117 14.201600 6705.330078"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-L16", "5967.580078 17.901400 6665.549805", 600, designatorPositions);
}

void Spawn_BK_T12_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 8);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4079.620117 71.463097 9249.419922",
			"4083.510010 71.506203 9220.599609",
			"4056.280029 71.494102 9228.129883"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4064.820068 71.489098 9243.290039",
			"4098.209961 71.473396 9252.509766",
			"4045.000000 71.405998 9214.650391"
		};
	}
	
	if (dice == 3)
	{	
		designatorPositions = {
			"4059.949951 69.841499 9261.629883",
			"4072.780029 71.521400 9211.059570",
			"4081.250000 71.489098 9234.879883"
		};
	}

	if (dice == 4)
	{
		designatorPositions = {
			"4079.139893 71.483498 9251.740234",
			"4082.889893 71.513496 9216.009766"
		};
	}

	if (dice == 5)
	{
		designatorPositions = {
			"4053.300049 71.502098 9216.889648",
			"4087.530029 71.489098 9254.290039"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"4083.219971 71.517097 9213.790039"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"4072.199951 71.489098 9234.700195"
		};
	}
	
	if (dice == 8)
	{
		designatorPositions = {
			"4056.280029 69.745102 9263.370117"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-T12", "4079.620117 71.463097 9249.419922", 600, designatorPositions);
}

void Spawn_BK_M06_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 11);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4841.379883 14.632100 10810.500000",
			"4807.990234 14.632100 10791.400391",
			"4867.850098 14.632100 10897.299805",
			"4809.750000 14.632100 10829.400391"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4830.140137 14.632100 10814.799805",
			"4825.910156 14.632100 10814.700195",
			"4811.729980 14.632100 10829.099609",
			"4809.399902 14.632100 10831.000000"
		};
	}
	
	if (dice == 3)
	{	
		designatorPositions = {
			"4868.709961 13.196300 10803.000000",
			"4823.799805 14.518700 10827.900391",
			"4806.129883 14.965400 10780.200195",
			"4831.709961 14.264000 10875.000000"
		};
	}

	if (dice == 4)
	{
		designatorPositions = {
			"4795.109863 14.727600 10798.200195",
			"4855.859863 13.781800 10803.200195",
			"4849.279785 14.166500 10882.299805",
			"4811.089844 14.655400 10847.599609"
		};
	}

	if (dice == 5)
	{
		designatorPositions = {
			"4819.569824 14.651200 10790.700195",
			"4846.529785 14.237200 10849.799805",
			"4794.089844 14.727600 10827.000000"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"4849.959961 12.930700 10760.200195",
			"4802.000000 14.351000 10867.099609",
			"4902.850098 12.717900 10872.099609"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"4819.700195 14.646700 10793.400391",
			"4832.930176 14.542600 10814.099609"
		};
	}
	
	if (dice == 8)
	{
		designatorPositions = {
			"4837.799805 14.216200 10869.799805",
			"4807.629883 14.722200 10831.099609"
		};
	}
	
	if (dice == 9)
	{
		designatorPositions = {
			"4832.180176 14.376300 10844.599609"
		};
	}
	
	if (dice == 10)
	{
		designatorPositions = {
			"4826.750000 14.637600 10795.299805"
		};
	}
	
	if (dice == 11)
	{
		designatorPositions = {
			"4871.270020 14.112900 10860.000000"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-M06", "4841.379883 14.632100 10810.500000", 600, designatorPositions);
}

void Spawn_BK_T07_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 8);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4428.600098 15.920400 10760.599609",
			"4404.049805 15.927600 10775.099609",
			"4394.169922 15.927000 10723.200195"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4434.600098 16.014900 10742.900391",
			"4380.509766 15.927600 10743.000000",
			"4409.000000 15.927600 10731.500000"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"4403.649902 16.014900 10762.200195",
			"4433.479980 15.927600 10739.700195",
			"4406.649902 15.927600 10733.099609"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"4440.810059 16.014900 10722.299805",
			"4440.569824 15.927600 10727.299805",
			"4440.330078 15.927600 10732.500000"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"4402.080078 16.014900 10775.400391",
			"4422.720215 15.927600 10711.500000"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"4408.129883 15.927600 10737.799805",
			"4428.339844 15.917700 10742.900391"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"4450.509766 16.127600 10739.000000"
		};
	}
	
	if (dice == 8)
	{
		designatorPositions = {
			"4410.259766 15.917600 10718.700195"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-T07", "4428.600098 15.920400 10760.599609", 600, designatorPositions);
}

void Spawn_BK_L02_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 7);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"3428.659912 216.934998 6720.330078",
			"3472.000000 217.313004 6703.200195",
			"3409.739990 216.871002 6749.209961"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"3406.850098 217.212006 6689.149902",
			"3448.750000 217.011993 6729.850098",
			"3411.030029 216.897995 6737.709961"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"3482.080078 217.307999 6709.720215",
			"3447.080078 217.061005 6710.979980",
			"3394.719971 217.121002 6709.540039"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"3448.429932 217.067001 6709.950195",
			"3448.429932 217.067001 6709.950195"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"3400.530029 216.977997 6729.410156",
			"3445.510010 217.076996 6699.180176"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"3446.129883 217.001999 6726.419922"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"3410.780029 216.897995 6709.569824"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-L02", "3428.659912 216.934998 6720.330078", 600, designatorPositions);
}

void Spawn_BK_L01_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 5);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4080.979980 374.950989 6645.529785",
			"4181.450195 391.112000 6642.229980",
			"4138.549805 377.735992 6683.160156",
			"4207.060059 391.697998 6603.129883"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4060.239990 374.326996 6653.209961",
			"4175.149902 386.053009 6666.890137",
			"4128.640137 377.778015 6699.350098",
			"4154.069824 391.141998 6644.410156"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"4158.240234 377.269989 6710.220215",
			"4175.930176 391.027008 6596.560059",
			"4128.640137 377.778015 6699.350098",
			"4154.069824 391.141998 6644.410156"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"4076.419922 366.873993 6704.220215",
			"4103.339844 376.273987 6689.180176",
			"4141.220215 377.915009 6679.819824",
			"4192.390137 391.721985 6588.319824"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"4085.429932 377.541992 6633.359863",
			"4155.540039 387.066986 6555.290039",
			"4210.290039 380.095001 6689.580078",
			"4100.580078 370.088989 6720.939941"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("BK-L01", "4080.979980 374.950989 6645.529785", 600, designatorPositions);
}

void Spawn_Athena_Research_Institute_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 5);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4507.180176 87.886299 8202.490234",
			"4504.870117 87.929703 8228.429688",
			"4231.950195 78.514603 8081.220215",
			"4236.709961 78.568398 8123.149902",
			"4311.850098 79.753601 8049.379883"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4387.569824 79.396301 8134.100098",
			"4409.080078 79.618103 8070.640137",
			"4099.890137 83.017601 8054.649902",
			"4189.040039 78.863098 8072.770020",
			"4241.580078 78.979797 8025.629883"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"4369.689941 79.000603 8110.060059",
			"4351.419922 78.972198 8106.569824",
			"4331.569824 78.769897 8103.859863",
			"4305.959961 78.637604 8099.160156",
			"4282.750000 78.532799 8095.060059"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"4378.339844 78.854301 8142.459961",
			"4402.709961 79.461304 8072.120117",
			"4369.040039 79.689796 8048.729980",
			"4276.020020 79.120300 8013.529785",
			"4282.750000 78.532799 8095.060059"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"4080.370117 83.010902 8046.640137",
			"4149.009766 79.102898 8062.939941",
			"4090.459961 84.247803 8081.700195",
			"4154.609863 78.848602 8001.939941",
			"4169.049805 79.084198 8094.129883"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("Athena Research Institute", "4507.180176 87.886299 8202.490234", 600, designatorPositions);
}

void Spawn_Sebjan_Uranium_Mine_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 4);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"4907.149902 50.927700 8016.970215",
			"5105.339844 40.701599 8204.679688",
			"5042.060059 51.037102 7996.410156",
			"4885.040039 50.937599 7960.779785"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"4698.490234 50.927700 8040.950195",
			"4686.979980 50.937599 7982.700195",
			"4913.930176 50.903099 8043.919922",
			"5033.419922 50.937599 7965.890137"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"4950.149902 42.006001 8137.470215",
			"4888.180176 48.551201 8227.500000",
			"5075.629883 49.770500 8064.370117",
			"4821.770020 50.937599 8067.060059"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"4990.439941 40.107601 8168.009766",
			"5094.609863 40.442699 8175.200195",
			"5068.029785 51.216202 7937.020020",
			"5003.979980 41.798302 8274.370117"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("Sebjan Uranium Mine", "4907.149902 50.927700 8016.970215", 600, designatorPositions);
}

void Spawn_Refugee_Camp_Vorkuta_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 6);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"7278.609863 46.417599 10551.400391",
			"7316.109863 46.449200 10527.099609"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"7281.970215 46.417599 10512.700195",
			"7341.120117 46.146000 10554.500000"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"7296.859863 46.065701 10484.299805"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"7297.250000 46.417599 10535.299805"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"7331.649902 46.330898 10519.900391"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"7277.259766 46.423500 10508.799805"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("Refugee Camp Vorkuta", "7278.609863 46.417599 10551.400391", 600, designatorPositions);
}

void Spawn_Refugee_Camp_Sebjan_Designators()
{	
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	int dice = Math.RandomIntInclusive(1, 8);
	array<string> designatorPositions;
	
	if (dice == 1)
	{
		designatorPositions = {
			"5148.129883 75.080299 8974.769531",
			"5196.509766 74.654198 8996.309570",
			"5162.549805 75.187202 8939.860352"
		};
	}

	if (dice == 2)
	{
		designatorPositions = {
			"5162.060059 75.109398 8954.530273",
			"5169.939941 74.906998 8983.589844",
			"5190.609863 74.668503 8971.509766"
		};
	}
	
	if (dice == 3)
	{
		designatorPositions = {
			"5184.160156 74.787804 8938.820313",
			"5177.950195 74.738503 9008.269531",
			"5162.310059 75.056702 8969.070313"
		};
	}
	
	if (dice == 4)
	{
		designatorPositions = {
			"5223.680176 75.089897 9015.349609",
			"5146.640137 74.950401 8989.709961",
			"5145.770020 75.094597 8917.480469"
		};
	}
	
	if (dice == 5)
	{
		designatorPositions = {
			"5149.660156 75.061798 8977.250000",
			"5149.830078 75.163101 8950.750000"
		};
	}
	
	if (dice == 6)
	{
		designatorPositions = {
			"5174.459961 75.011200 8962.730469",
			"5169.509766 74.985298 8933.839844"
		};
	}
	
	if (dice == 7)
	{
		designatorPositions = {
			"5164.200195 75.102997 8952.879883"
		};
	}
	
	if (dice == 8)
	{
		designatorPositions = {
			"5170.049805 74.866501 8991.040039"
		};
	}

	Get_ab_DesignatorManager().CreatePredefinedDesignatorController("Refugee Camp Sebjan", "5148.129883 75.080299 8974.769531", 600, designatorPositions);
}

void Spawn_Vorkuta_Town_Designators()
{
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 1", "6789.689941 15.920100 11271.299805", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 2", "6886.740234 16.356400 11208.599609", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 3", "6654.000000 16.060900 11014.400391", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 4", "6720.399902 16.118700 10994.700195", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 5", "6823.720215 17.145700 11050.900391", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 6", "6833.569824 17.228701 10924.700195", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 7", "6965.470215 16.449499 11341.299805", 500, 8, Math.RandomIntInclusive(1, 2));
	}
	
	chance = 0.5;
	
	if (Math.RandomFloat01() < chance)
	{
		Get_ab_DesignatorManager().CreateRandomDesignatorController("Vorkuta Town 8", "6590.750000 19.726700 10910.200195", 500, 8, Math.RandomIntInclusive(1, 2));
	}
}

void Spawn_Jalovisko_Fields_Designators()
{
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	Get_ab_DesignatorManager().CreateRandomDesignatorController("Jalovisko Fields", "7804.879883 17.237801 11004.900391", 500, 100, Math.RandomIntInclusive(1, 3));
}

void Spawn_Sebjan_Valley_Designators()
{
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	Get_ab_DesignatorManager().CreateRandomDesignatorController("Sebjan Valley", "5487.600098 36.991699 9031.620117", 500, 150, Math.RandomIntInclusive(2, 5));
}

void Spawn_Athena1_Designators()
{
	float chance = 0.5;
	
	if (Math.RandomFloat01() >= chance) return;
	
	Get_ab_DesignatorManager().CreateRandomDesignatorController("Athena 1", "3776.159912 146.106995 8247.000000", 500, 25, Math.RandomIntInclusive(2, 4));
} 

void main()
{
	/*
	
		Your original main() content here
	
	*/
	
	SpawnDesignators();
};

```

### Will-o'-the-Wisp
[Will of the Wisp](https://steamcommunity.com/sharedfiles/filedetails/?id=2943755582)

My configuration in the file `init.c` for Namalsk:
```c
// insert at the begining of the file
void SpawnWillotheWisp()
{
	array<string> willowispPositions = {
		"5207.808105 31.122814 8559.270508",
		"5165.357910 32.630630 8456.169922",
		"5044.796875 37.371407 8348.903320",
		"4879.330078 49.734329 8255.538086",
		"4743.048828 57.490669 8172.273438",
		"4515.670898 82.439499 8303.774414",
		"4366.520508 87.454529 8233.184570",
		"4156.151855 91.286934 8235.656250",
		"4065.337402 98.118912 8172.045410",
		"4405.147461 83.327370 8189.345703",
		"4553.633301 87.148277 8344.577148"
	};
	
	Get_ab_WillowispManager().CreatePredefinedWillowispController("Sebjan", "5193.890137 31.089600 8548.589844", 500, willowispPositions );
}

...
void main()
{
...
	ab_Willowisp_Stealable_Items.Clear();
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_TIG");
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_ANPVS7");
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_ANPVS14");
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_BCNVG21");
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_ANPVS23");
	ab_Willowisp_Stealable_Items.Insert("CJ_NVG_GPNVG18_White");
	ab_Willowisp_Stealable_Items.Insert("dzn_module_card");
	ab_Willowisp_Stealable_Items.Insert("dzn_module_lantia");
	ab_Willowisp_Stealable_Items.Insert("dzn_module_surge");
	ab_Willowisp_Stealable_Items.Insert("dzn_module_ext");
	ab_Willowisp_Stealable_Items.Insert("dzn_module_ext2");
	ab_Willowisp_Stealable_Items.Insert("dzn_vega7_enzym");
	ab_Willowisp_Stealable_Items.Insert("dzn_apsi");
	ab_Willowisp_Stealable_Items.Insert("dzn_detector");
	ab_Willowisp_Stealable_Items.Insert("dzn_blueprint_lehs");
	ab_Willowisp_Stealable_Items.Insert("dzn_lehs_helmet");
	
	SpawnWillotheWisp();

};

```

## Environment

### dbo surface Namalsk

## Base Building

### BuildEverywhereV2
[BuildEverywhereV2](https://steamcommunity.com/sharedfiles/filedetails/?id=3257424504)

Instead of using this workshop you should change the following entries in the file `cfggameplay.json`:

You will only "loose" the carry "non-empty barrels", which is part of that workshop.

```json

	"BaseBuildingData":
	{
		"HologramData":
		{
			"disableIsCollidingBBoxCheck": true,
			"disableIsCollidingPlayerCheck": true,
			"disableIsClippingRoofCheck": true,
			"disableIsBaseViableCheck": true,
			"disableIsCollidingGPlotCheck": false,
			"disableIsCollidingAngleCheck": true,
			"disableIsPlacementPermittedCheck": true,
			"disableHeightPlacementCheck": true,
			"disableIsUnderwaterCheck": false,
			"disableIsInTerrainCheck": true,
			"disallowedTypesInUnderground": ["FenceKit","TerritoryFlagKit","WatchtowerKit"]
		},
		"ConstructionData":
		{
			"disablePerformRoofCheck": true,
			"disableIsCollidingCheck": true,
			"disableDistanceCheck": true
		}
	},

```

### BBP, BaseBuildingPlus
[BaseBuildingPlus](https://steamcommunity.com/sharedfiles/filedetails/?id=1710977250)

* [Translation Base Building Plus](https://steamcommunity.com/sharedfiles/filedetails/?id=2209750541)

#### First issue and workaround

Since Dayz 1.24 BBP has a problem with constantly (each server restart) spawning in the static cement mixer (if part of the BBP

Workaround:

0. "Install" the workshop [DayZ Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135) on your server.

1. Open the file BBP_Settings.json located in the BBP configuration folder `\config\BaseBuildingPlus`.

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/babdbcd4-f68c-4342-9765-f7d75bd4650b)

2. Delete all entries between the brackets:

```json
    "BBP_CementMixerLocations": []
```

3. Commit changes.

4. Use [DayZ Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=2250764298) to create a dze-file containing only the required BBP_static_cement_mixer at the required locations.

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/39cbd65b-f732-4c8b-9036-fc3d9563cd62)

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/fb935b58-203a-450e-baf0-2ddf1ff81ece)

5. Store that file in the mpmissions folder of your server:

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/6f38a687-a4b3-45eb-81ee-6a8466f2496c)

6. Restart the server

#### 2nd issue and workaround
Due to an unsolved issue in the following mod (BBP, Base Building Plus), which allows dropping things like grenades through floors, I am recommending the usage of the mod '[Wilmas BBP Item Drop Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3395124310)' to prevent that!
It is a very simple to install workshop (server- and client side).

### Underground Bases
[Underground Bases](https://steamcommunity.com/sharedfiles/filedetails/?id=3029439021)
[Underground Bases Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=3341050905)

### CZ Underground Bases 2.0
[CZ Underground Bases 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=3216309629)

### RaG Base Building
[RaG_BaseBuilding](https://steamcommunity.com/sharedfiles/filedetails/?id=2878980498)

### Building Fortifications
[Building Fortifications](https://steamcommunity.com/sharedfiles/filedetails/?id=2670506982&searchtext=building+fortification)

### DayZ-Expansion-BaseBuilding
[DayZ-Expansion-BaseBuilding](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982513)
Requires the following workshops:
* [CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036)
* [Dabs Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648)
* [DayZ-Expansion-Core](https://steamcommunity.com/sharedfiles/filedetails/?id=2291785308)
* [DayZ-Expansion-Licensed](https://steamcommunity.com/sharedfiles/filedetails/?id=2116157322)

### Codelock

## Real Survival, Role Play

The following mods seem to be a good basic for a real survival feeling in DayZ, or for role playing:

### Workshops by Dumpgrah:

* [Ammo Making](https://steamcommunity.com/sharedfiles/filedetails/?id=2834392060)
* [Metallurgy Forging](https://steamcommunity.com/sharedfiles/filedetails/?id=2279476398)
* [Tanning & Leather Working](https://steamcommunity.com/sharedfiles/filedetails/?id=2382476310)

### Vanilla++ Tanning & Coloring
[Vanilla++ Tanning & Coloring](https://steamcommunity.com/sharedfiles/filedetails/?id=2503521333)

### Zeroy-FishingZ
[Zeroy-FishingZ](https://steamcommunity.com/sharedfiles/filedetails/?id=1850623448)

### Namalsk_Igloo
[Namalsk_Igloo](https://steamcommunity.com/sharedfiles/filedetails/?id=2306929525)

### Raft
[Raft](https://steamcommunity.com/sharedfiles/filedetails/?id=2668520000)

### New Toilet (RELIFE)
[New Toilet (RELIFE)](https://steamcommunity.com/sharedfiles/filedetails/?id=2951364242)

>This mod replaces the model of all toilets on the map with a new one, and that's it.
Repacking is allowed, do whatever.

Updated data for the file cfgmapgrouproto.xml`:
```xml
	<group name="Land_Misc_Toilet_Dry" lootmax="1">
		<usage name="Farm" />
		<usage name="Village" />
		<container name="lootshelves" lootmax="1">
			<category name="tools" />
			<category name="weapons" />
			<category name="books" />
			<tag name="shelves" />
			<point pos="0.217285 -0.786583 -0.442139" range="0.287598" height="0.718994" />
			<point pos="0.176758 -0.786583 0.495117" range="0.16875" height="0.421875" />
		</container>
	</group>
```

### FarmingPlus 2.0
[FarmingPlus 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=2728880040)

### CannabisPlus
[CannabisPlus](https://steamcommunity.com/sharedfiles/filedetails/?id=1932611410)
That workshop does only make sense to me to be used when implementing a (black market) [trader](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/How-to-build-a-Trader) at the same time :-)

### mushigarden
[mushigarden](https://steamcommunity.com/sharedfiles/filedetails/?id=3312566053)

### Bitcoin-Mining-Farm (Official)
[Bitcoin-Mining-Farm ([Official)](https://steamcommunity.com/sharedfiles/filedetails/?id=2935355326)

### Virus infection
* [VIRUS](https://steamcommunity.com/sharedfiles/filedetails/?id=1674233729) 
* [ZenVirus](https://steamcommunity.com/sharedfiles/filedetails/?id=2822531337)

### Workshops by BoomLay
* [BoomLay's Things](https://steamcommunity.com/sharedfiles/filedetails/?id=2860643107)
* [Boomlay's Craftables](https://steamcommunity.com/sharedfiles/filedetails/?id=2850695680)

### Workshops by RaG
* [RaG_BeeHive](https://steamcommunity.com/sharedfiles/filedetails/?id=2879040969)
* [RaG_Immersive_Wells](https://steamcommunity.com/sharedfiles/filedetails/?id=3406196859&searchtext=well)
* [RaG_BaseItems](https://steamcommunity.com/sharedfiles/filedetails/?id=2878980498)
* [DayZ-Bicycle](https://steamcommunity.com/sharedfiles/filedetails/?id=2971190303), requires [Survivor Animations](https://steamcommunity.com/sharedfiles/filedetails/?id=2918418331)

### Workshops by DZR
* [DZR Rags by hands](https://steamcommunity.com/sharedfiles/filedetails/?id=2647375545)
* [DZR Disinfect by Boiling](https://steamcommunity.com/sharedfiles/filedetails/?id=2801107536)

### SimpleMatch
[SimpleMatch](https://steamcommunity.com/sharedfiles/filedetails/?id=2848676009) including a nice candle :-)

### Workshops by Zenarchist:
* [ZenOpenCansRock](https://steamcommunity.com/sharedfiles/filedetails/?id=2854695336)
* [Zen's Persistent Trees](https://steamcommunity.com/sharedfiles/filedetails/?id=2905487932)
* [Zen's Firewood Piles](https://steamcommunity.com/sharedfiles/filedetails/?id=2877877368)
* [ZenVirus](https://steamcommunity.com/sharedfiles/filedetails/?id=2822531337)
* [ZenLeftovers](https://steamcommunity.com/sharedfiles/filedetails/?id=2793619401)
* [ZenSleep](https://steamcommunity.com/sharedfiles/filedetails/?id=2799531123)
* [Zens Blood Trail](https://steamcommunity.com/sharedfiles/filedetails/?id=3412155287)
* [Zens Flint](https://steamcommunity.com/sharedfiles/filedetails/?id=3339034042)
* [Zens Chessboard](https://steamcommunity.com/sharedfiles/filedetails/?id=3025337619)
* [Zens Chicken Coops](https://steamcommunity.com/sharedfiles/filedetails/?id=2977262455)

### Garbage Search
* [GarbageSearch](https://steamcommunity.com/sharedfiles/filedetails/?id=2208230845)
* [GarbageSearchFix](https://steamcommunity.com/sharedfiles/filedetails/?id=3236678132&searchtext=garbage+search)

### Workshops by Hunterz
* [Treasure](https://steamcommunity.com/sharedfiles/filedetails/?id=1982919196) plus [TreasurePhotos](https://steamcommunity.com/sharedfiles/filedetails/?id=2098595838)
* [Search For Loot Improved](https://steamcommunity.com/sharedfiles/filedetails/?id=3200745813)
* [SpawnerBubaku](https://steamcommunity.com/sharedfiles/filedetails/?id=2482312670) - Zombies spawning at unexpected places!!
* [Ambient Animals Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3114410963)
