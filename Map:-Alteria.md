# Sources of kowledge
Discord: [JohnMcLane]([discord.gg/fXtNDZV](https://steamcommunity.com/linkfilter/?u=http%3A%2F%2Fdiscord.gg%2FfXtNDZV))
# Important: Issues with Frostline (DayZ 1.26)
You will find a lot of floating elements on the map Alteria. The author is working on fixing this.
Till a final fix, you may use the following .dze file (DayZEditor) to fix most of these issues:

![image](https://github.com/user-attachments/assets/f27d1d43-3a54-46fc-9636-f098014f254a)

[Alteria floating tile fix (by ARSENIC)](https://discord.com/channels/529706632003977226/979348300723527720/1298303790583250977)

# Installation

## Server and mission files
Copy the server files from John McLane's github to your server's missions folder: Github: [DayZ-Alteria-Stable](https://github.com/johnmclane666/DayZ-Alteria-Stable) by Jonmclane666

![image](https://github.com/user-attachments/assets/d7eabd10-0c58-42f5-b42b-9baad10e62d9)

Set the following parameters in the file `serverDZ.cfg`:

```
class Missions
{
    class DayZ
    {
        template="empty.alteria";
    };
};

enableCfgGameplayFile = 1;	// The file 'cfggameplay.json does not exist! That file has to be copied/pasted from e.g. Chernarus!
```

Copy the file `cfggameplay.json` from a vanilla source like dayzOffline.chernarusplus to your Alteria server:

![image](https://github.com/user-attachments/assets/f6530f29-4f47-41ea-8441-7b1139a5ee02)

```json
{
	"version": 122,
	"GeneralData":
	{
		"disableBaseDamage": false,
		"disableContainerDamage": false,
		"disableRespawnDialog": false,
		"disableRespawnInUnconsciousness": false
	},
    "PlayerData":
	{
		"disablePersonalLight": true,
		"StaminaData":
		{
			"sprintStaminaModifierErc": 1.0,
			"sprintStaminaModifierCro": 1.0,
			"staminaWeightLimitThreshold": 6000.0,
			"staminaMax": 100.0,
			"staminaKgToStaminaPercentPenalty": 1.75,
			"staminaMinCap": 5.0,
			"sprintSwimmingStaminaModifier": 1.0,
			"sprintLadderStaminaModifier": 1.0,
			"meleeStaminaModifier": 1.0,
			"obstacleTraversalStaminaModifier": 1.0,
			"holdBreathStaminaModifier": 1.0
		},
		"ShockHandlingData":
		{
			"shockRefillSpeedConscious": 5.0,
			"shockRefillSpeedUnconscious": 1.0,
			"allowRefillSpeedModifier": true
		},
		"MovementData":
		{
			"timeToStrafeJog": 0.1,
			"rotationSpeedJog": 0.3,
			"timeToSprint": 0.45,
			"timeToStrafeSprint": 0.3,
			"rotationSpeedSprint": 0.15,
			"allowStaminaAffectInertia": true
		},
		"DrowningData":
		{
			"staminaDepletionSpeed": 10.0,
			"healthDepletionSpeed": 10.0,
			"shockDepletionSpeed": 10.0
		}
	},
	"WorldsData":
	{
		"lightingConfig": 1,
		"objectSpawnersArr": [],
		"environmentMinTemps": [-6.5, -9.5, -6.5, -9.5, 2, 6, 9, 10, 6, 1, -5, -10],
		"environmentMaxTemps": [-3, -5, -3, -5, 9, 14, 16, 17, 14, 8, 1, -3],
		"wetnessWeightModifiers": [1.0, 1.0, 1.33, 1.66, 2.0],
		"playerRestrictedAreaFiles": ["pra/warheadstorage.json"]
	},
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
	"UIData":
	{
		"use3DMap": false,
		"HitIndicationData":
		{
			"hitDirectionOverrideEnabled": false,
			"hitDirectionBehaviour": 1,
			"hitDirectionStyle": 0,
			"hitDirectionIndicatorColorStr": "0xffbb0a1e",
			"hitDirectionMaxDuration": 2.0,
			"hitDirectionBreakPointRelative": 0.2,
			"hitDirectionScatter": 10.0,
			"hitIndicationPostProcessEnabled": true
		}
	},
	"MapData":
	{
		"ignoreMapOwnership": true,
		"ignoreNavItemsOwnership": false,
		"displayPlayerPosition": true,
		"displayNavInfo": true
	}
}
```
## Required workshops
If using more than a few workshops, you should set the following parameter in the serverDZ.cfg:

```
steamProtocolMaxDataSize = 2048;	// This is an important setting, if using more than a few workshops. This should avoid workshops not showing up in DayZ Launcher, because the sent protocol data crosses 1,024 bytes! (I had that problem, and that change solved it!)
```

After the installation of the workshops your server's folder structure should look like:

![image](https://github.com/user-attachments/assets/455fb58f-eb92-4a95-a2ba-b212d2bca331)

The key-folder should contain at least:

![image](https://github.com/user-attachments/assets/70fc55cc-13fa-4351-a26a-dc503bc5d8dc)

### Required: Alteria
https://steamcommunity.com/sharedfiles/filedetails/?id=3296994216

### Required: GSC Gameworld Assets (JMC Edition)
What is it?
https://steamcommunity.com/sharedfiles/filedetails/?id=3154500253

## cfgeconomycore.xml
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<economycore>
	<classes>
		<rootclass name="DefaultWeapon" /> <!-- weapons -->
		<rootclass name="DefaultMagazine" /> <!-- magazines -->
		<rootclass name="Inventory_Base" /> <!-- inventory items -->
		<rootclass name="HouseNoDestruct" reportMemoryLOD="no" /> <!-- houses, wrecks -->
		<rootclass name="SurvivorBase" act="character" reportMemoryLOD="no" /> <!-- player characters -->
		<rootclass name="DZ_LightAI" act="character" reportMemoryLOD="no" /> <!-- infected, animals -->
		<rootclass name="CarScript" act="car" reportMemoryLOD="no" /> <!-- cars (sedan, hatchback, transitBus, V3S, ...) -->
	</classes>
	<defaults>
		<default name="dyn_radius" value="30" />
		<default name="dyn_smin" value="0" />
		<default name="dyn_smax" value="0" />
		<default name="dyn_dmin" value="1" />
		<default name="dyn_dmax" value="5" />
		<default name="log_ce_loop" value="false"/>
		<default name="log_ce_dynamicevent" value="true"/>
		<default name="log_ce_vehicle" value="false"/>
		<default name="log_ce_lootspawn" value="false"/>
		<default name="log_ce_lootcleanup" value="false"/>
		<default name="log_ce_lootrespawn" value="false"/>
		<default name="log_ce_statistics" value="true"/>
		<default name="log_ce_zombie" value="true"/>
		<default name="log_storageinfo" value="false"/>
		<default name="log_hivewarning" value="true"/>
		<default name="log_missionfilewarning" value="true"/>
		<default name="save_events_startup" value="true"/>
		<default name="save_types_startup" value="true"/>
		<default name="randomloot_deloot_perevent" value="6" /> <!-- <default name="randomloot_deloot_perevent" value="2" /> -->
	</defaults>
	<!-- Extra Map Items -->
	<ce folder="jmc_ce">
		<file name="types_jmc.xml" type="types" />
	</ce>
</economycore>
```

## init.c
My (Dovecote-specific) modification:
```c
class CustomMission: MissionServer
{
	void SetRandomHealth(EntityAI itemEnt)
	{
		if ( itemEnt )
		{
			float rndHlt = Math.RandomFloat( 0.45, 0.65 );
			itemEnt.SetHealth01( "", "", rndHlt );
		}
	}

	override void StartingEquipSetup(PlayerBase player, bool clothesChosen)
	{
		player.RemoveAllItems();

		player.GetInventory().CreateInInventory("ImpCourierBag_Dovecote");
		player.GetInventory().CreateInInventory("SodaCan_PigeonHeadPilsner_Dovecote");
		
		ItemBase knife = player.GetInventory().CreateInInventory("SmallStone");
		ItemBase rags = player.GetInventory().CreateInInventory("Rag");
		
		player.GetInventory().CreateInInventory("TShirt_Dovecote");
		player.GetInventory().CreateInInventory("Jeans_Black_Dovecote");
		player.GetInventory().CreateInInventory("Sneakers_Black_Dovecote");
		player.GetInventory().CreateInInventory("BeanieHat_Black_Dovecote");

		player.SetQuickBarEntityShortcut(rags, 0, true);

		player.GetStatWater().Set( 900 );
		player.GetStatEnergy().Set( 1100 );
	}
};
```
## Known issues

- Animal_CapreolusCapreolusF ran to fare off the map? (`1:20:46.678 ERROR: Will delete object with !finite or outside world coords, object=0x2412fb057c0=Animal_CapreolusCapreolusF:268 oldPos=(16126.459961, -0.526968, 6260.639160), 1000.0, l=1 --> newPos=(16793.644531, -5.971319, 6422.564453), 1000.0, l=1`)

- Animal_CervusElaphusF ran to fare off the map? (`1:21:36.294 ERROR: Will delete object with !finite or outside world coords, object=0x2412fb02160=Animal_CervusElaphusF:265 oldPos=(15680.559570, 154.174179, 8649.519531), 1000.0, l=1 --> newPos=(16523.273438, 149.502853, 9042.422852), 1000.0, l=1`)

# Tier Map

<img src="https://github.com/user-attachments/assets/1686c593-eb34-4094-ba2a-a7db7ec0dfa3" width="1000">
<br/><br/>

Source: [iZurvive](https://dayz.ginfo.gg/alteria/)
# Custom modifications

## More Dry Toilettes

I added some more Land_Misc_Toilet_Dry to the map, due to there were only a few ;-)

<img src="https://github.com/user-attachments/assets/d91ab2c7-ac3c-462b-8cd4-3a19304dab23" width="250">
<br/><br/>

The dze-file can be found here:

Addition to the `mapgrouppos.xml`:
```xml
	<!-- some more dry toilets -->
	<!-- Added by Garageman on 14-AUG-2024 -->
	<group name="Land_Misc_Toilet_Dry" pos="5439.775391 7.242285 7027.753906" rpy="-0.000000 -0.000000 27.000021" a="63"/>
	<group name="Land_Misc_Toilet_Dry" pos="5365.156250 6.951924 6994.323730" rpy="-0.000000 -0.000000 1.159404" a="88.8406"/>
	<group name="Land_Misc_Toilet_Dry" pos="6019.179688 14.720738 6751.431152" rpy="-0.000000 -0.000000 -88.195038" a="178.195"/>
	<group name="Land_Misc_Toilet_Dry" pos="5296.848145 7.094201 7025.299805" rpy="-0.000000 -0.000000 -73.179794" a="163.18"/>
	<group name="Land_Misc_Toilet_Dry" pos="5347.948242 8.084427 7061.672363" rpy="-0.000000 -0.000000 -83.403526" a="173.404"/>
	<group name="Land_Misc_Toilet_Dry" pos="6085.315918 12.171962 6202.999023" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="6196.489746 16.681026 6721.587891" rpy="-0.000000 -0.000000 -27.131550" a="117.132"/>
	<group name="Land_Misc_Toilet_Dry" pos="6138.482422 13.966358 6789.176270" rpy="-0.000000 -0.000000 -84.383026" a="174.383"/>
	<group name="Land_Misc_Toilet_Dry" pos="5113.973633 17.503149 7332.601074" rpy="-0.000000 -0.000000 -40.875217" a="130.875"/>
	<group name="Land_Misc_Toilet_Dry" pos="5318.816406 10.754275 7186.797363" rpy="-0.000000 -0.000000 7.150792" a="82.8492"/>
	<group name="Land_Misc_Toilet_Dry" pos="6241.459961 17.132927 6779.439941" rpy="-0.000000 0.000000 -98.999931" a="-171"/>
	<group name="Land_Misc_Toilet_Dry" pos="6088.631836 10.967628 7133.713867" rpy="0.000000 0.000000 -44.999992" a="135"/>
	<group name="Land_Misc_Toilet_Dry" pos="6928.589844 16.125526 6064.830078" rpy="0.000000 0.000000 -170.999985" a="-99"/>
	<group name="Land_Misc_Toilet_Dry" pos="7596.428711 5.790071 5483.297852" rpy="0.000000 0.000000 -62.999973" a="153"/>
	<group name="Land_Misc_Toilet_Dry" pos="7625.398926 5.577126 5329.209961" rpy="-0.000000 -0.000000 178.410507" a="-88.4105"/>
	<group name="Land_Misc_Toilet_Dry" pos="7603.903809 4.774940 5017.614746" rpy="-0.000000 -0.000000 -93.306427" a="-176.694"/>
	<group name="Land_Misc_Toilet_Dry" pos="7265.913086 6.142694 4571.167969" rpy="-0.000000 -0.000000 -71.989349" a="161.989"/>
	<group name="Land_Misc_Toilet_Dry" pos="7318.602051 4.771398 4225.982422" rpy="-0.000000 0.000000 -135.000092" a="-135"/>
	<group name="Land_Misc_Toilet_Dry" pos="7461.758789 14.128310 3977.184814" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="7101.960938 9.989099 3827.637451" rpy="-0.000000 0.000000 -144.000076" a="-126"/>
	<group name="Land_Misc_Toilet_Dry" pos="5246.713867 33.964550 1554.937988" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="4911.079590 8.111218 697.797607" rpy="-0.000000 -0.000000 -55.141376" a="145.141"/>
	<group name="Land_Misc_Toilet_Dry" pos="5407.791504 11.515378 1942.329712" rpy="-0.000000 -0.000000 14.003715" a="75.9963"/>
	<group name="Land_Misc_Toilet_Dry" pos="5364.807617 8.248078 2142.142090" rpy="-0.000000 -0.000000 33.916660" a="56.0833"/>
	<group name="Land_Misc_Toilet_Dry" pos="5267.087402 8.027100 2071.907471" rpy="-0.000000 -0.000000 137.966965" a="-47.967"/>
	<group name="Land_Misc_Toilet_Dry" pos="4866.433105 16.341692 2336.806152" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="4770.372070 8.523542 2258.099609" rpy="-0.000000 -0.000000 158.988251" a="-68.9883"/>
	<group name="Land_Misc_Toilet_Dry" pos="4238.046387 29.908566 1828.900513" rpy="-0.000000 -0.000000 -55.706753" a="145.707"/>
	<group name="Land_Misc_Toilet_Dry" pos="3873.714844 53.348072 1295.436768" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="2341.334229 79.436516 1685.831543" rpy="-0.000000 -0.000000 -140.321564" a="-129.678"/>
	<group name="Land_Misc_Toilet_Dry" pos="1638.598389 40.178280 1376.307983" rpy="-0.000000 -0.000000 51.579403" a="38.4206"/>
	<group name="Land_Misc_Toilet_Dry" pos="1388.509399 71.906586 1532.540039" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="1219.306030 70.215820 1129.776123" rpy="-0.000000 -0.000000 -65.692490" a="155.692"/>
	<group name="Land_Misc_Toilet_Dry" pos="756.081604 26.311707 6073.888672" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="373.124268 7.038702 6025.507813" rpy="-0.000000 -0.000000 33.855885" a="56.1441"/>
	<group name="Land_Misc_Toilet_Dry" pos="343.249268 5.529582 6270.501465" rpy="-0.000000 -0.000000 57.423180" a="32.5768"/>
	<group name="Land_Misc_Toilet_Dry" pos="1715.842529 19.475721 7476.423828" rpy="-0.000000 -0.000000 25.130596" a="64.8694"/>
	<group name="Land_Misc_Toilet_Dry" pos="1767.014893 7.159128 7678.410645" rpy="-0.000000 -0.000000 134.374313" a="-44.3743"/>
	<group name="Land_Misc_Toilet_Dry" pos="3498.831299 12.157614 7103.029297" rpy="-0.000000 -0.000000 -165.798523" a="-104.201"/>
	<group name="Land_Misc_Toilet_Dry" pos="3767.018799 6.375037 6025.330566" rpy="-0.000000 -0.000000 99.703796" a="-9.7038"/>
	<group name="Land_Misc_Toilet_Dry" pos="1835.110474 100.112503 6466.227539" rpy="-0.000000 -0.000000 135.699753" a="-45.6998"/>
	<group name="Land_Misc_Toilet_Dry" pos="2057.989502 73.004707 6933.767578" rpy="-0.000000 -0.000000 11.426374" a="78.5736"/>
	<group name="Land_Misc_Toilet_Dry" pos="2227.892578 67.513199 7011.096680" rpy="-0.000000 -0.000000 17.746763" a="72.2532"/>
	<group name="Land_Misc_Toilet_Dry" pos="2439.691650 19.199455 7338.040527" rpy="-0.000000 -0.000000 -107.860764" a="-162.139"/>
	<group name="Land_Misc_Toilet_Dry" pos="2122.984863 6.222463 7661.021484" rpy="-0.000000 -0.000000 -113.135185" a="-156.865"/>
	<group name="Land_Misc_Toilet_Dry" pos="2984.420898 22.042763 3952.647217" rpy="-0.000000 -0.000000 171.988068" a="-81.9881"/>
	<group name="Land_Misc_Toilet_Dry" pos="3222.263428 7.121071 4237.820313" rpy="-0.000000 -0.000000 -57.676888" a="147.677"/>
	<group name="Land_Misc_Toilet_Dry" pos="2490.976807 4.445581 5169.912598" rpy="-0.000000 -0.000000 58.322361" a="31.6776"/>
```
## HeadtorchHeadgear

https://steamcommunity.com/sharedfiles/filedetails/?id=2723577701

`cfgrandompresets.xml`:
```xml
<!-- added Zomby Headtorches  -->
	<attachments chance="0.20" name="Zmb_headtorch" >
		<item name="Headtorch_Black" chance="0.50" />
		<item name="Headtorch_Grey" chance="0.50" />
	</attachments>
```

## ZenVirus: Static Microscopes

https://steamcommunity.com/sharedfiles/filedetails/?id=2822531337

dze files and snipets: [here](https://github.com/GarageMan/Setting-up-a-DayZ-server/tree/main/DayZ%20Alteria%20Server%20Files)

`cfgrandompresets.xml`:
```xml
<!-- added for Zen Virus -->
	<cargo chance="0.01" name="Zmb_brain" >
		<item name="Zen_Virus_Brain" chance="1.00" />
	</cargo>
```

`cfgspawnabletypes.xml`:
```xml
	<!-- Zombies -->
	<type name="ZmbM_NBC_Grey">
		<cargo preset="Zmb_brain" />
		<attachments preset="Zmb_headtorch" />
		<cargo preset="ContaminatedCargo" />
		<cargo chance="0.05">
			<item name="AntiChemInjector" chance="1.0" />
		</cargo>
	</type>
	<type name="ZmbM_NBC_Yellow">
		<cargo preset="Zmb_brain" />
		<attachments preset="Zmb_headtorch" />
		<cargo preset="ContaminatedCargo" />
		<cargo chance="0.05">
			<item name="AntiChemInjector" chance="1.0" />
		</cargo>
	</type>
	<type name="ZmbM_PatrolNormal_Autumn">
		<cargo preset="Zmb_brain" />
		<attachments preset="Zmb_headtorch" />
		<cargo preset="foodArmy" />
		<cargo preset="ammoArmy" />
		<attachments preset="glassesArmy" />
		<attachments preset="hatsArmy" />
		<attachments preset="bagsArmy" />
		<attachments preset="vestsArmy" />
	</type>
...

```


# Recommended Workshops

## SpawnerBubaka
[SpawnerBubaku](https://steamcommunity.com/sharedfiles/filedetails/?id=2482312670)

### My individual spawn locations on Alteria are:

* Tunnel Emtry NW
* Tunnel entry South
* Tunnel Exit Hill Northeast
* Tunnel Exit Hill Center
* Fort Miden
* The Mine
* The Reservoir

### Fenris' exploding zombies
Kindly approved and provided by [Fenris](https://www.youtube.com/@fenris3496) I am using modified (yellow) NBS Zombies (fnr_Zed_18) and others (fnr_Zed_xx) on my server.

![image](https://github.com/user-attachments/assets/a258e563-37db-4e61-8eae-a92dcbbccc13)

Some of them are controlled via the following json file. If you do not use :-) these modded Zs, you have to exchange their classnames in below data.

### The file `SpawnerBubaku.json`:
```json
{
    "loglevel": 0,
    "BubakLocations": [
        {
            "name": "Fort Miden",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "1640.760498 87.566071 2636.777100",
            "triggermins": "-1 -0.2 -1",
            "triggermaxs": "1 1 1",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "1643.721191 87.415421 2652.902344",
                "1633.952637 72.481987 2644.446533"
            ],
            "spawnradius": -1.0,
            "bubaknum": 2,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18"
            ],
            "bubakinventory": []
        },
        {
            "name": "Mine",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "3023.207520 33.619942 1207.673340",
            "triggermins": "-1 -0.2 -1",
            "triggermaxs": "1 1 1",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "3026.030762 33.642551 1220.091431",
                "3030.702881 41.272717 1284.476074",
                "3004.677490 33.664406 1252.883179",
                "3028.006348 43.901314 1255.120728",
                "3028.767090 43.904812 1245.270752",
                "3023.291260 48.834187 1239.021729",
                "3027.489990 48.832142 1254.199097",
                "3008.244141 56.339981 1262.597046",
                "3025.271240 68.734818 1252.080688",
                "3037.365234 56.240059 1244.220093",
                "2993.248535 56.141777 1266.082520",
                "2998.979736 50.300995 1291.841919",
                "2995.754639 50.299313 1285.975098",
                "3003.396484 50.290691 1252.171753"
            ],
            "spawnradius": -1.0,
            "bubaknum": 2,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18"
            ],
            "bubakinventory": []
        },
        {
            "name": "Tunnel Entry Northwest",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "5957.394043 55.799744 4780.824707",
            "triggermins": "-1 -0.2 -1",
            "triggermaxs": "1 1 1",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "6075.592285 55.800560 4657.256836",
                "6116.757813 71.591454 4614.720703",
                "6117.524902 56.040421 4604.689453",
                "6156.628906 55.800606 4581.278320",
                "6188.319336 130.046707 4547.044434",
                "6221.567383 130.081375 4521.052246",
                "6231.705078 55.800488 4508.809082",
                "6240.682129 130.205994 4481.427246",
                "6247.627441 143.504944 4484.320313",
                "6256.573730 44.843945 4467.751953",
                "6272.653320 141.270355 4447.660156",
                "6273.503418 127.562889 4449.053223",
                "6279.414063 130.109009 4492.275879",
                "6295.581055 14.456388 4511.241211",
                "6312.514648 141.286667 4381.575684",
                "6502.093750 193.032669 4802.139160",
                "6509.297363 197.245728 4824.055176",
                "6509.595215 193.072952 4805.573730",
                "6520.308594 195.181961 4855.830078",
                "6544.790039 195.511459 4913.388184"
            ],
            "spawnradius": -1.0,
            "bubaknum": 4,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18",
                "ZmbM_PatrolNormal_Autumn",
                "ZmbM_PatrolNormal_Flat",
                "ZmbM_PatrolNormal_PautRev",
                "ZmbM_PatrolNormal_Summer",
                "ZmbM_SoldierNormal",
                "ZmbM_nacSoldier_normal",
                "ZmbM_usSoldier_normal_Desert",
                "ZmbM_usSoldier_normal_Woodland",
                "ZmbM_ruSoldier_normal_Woodland1",
                "ZmbM_ruSoldier_normal_Woodland2"
            ],
            "bubakinventory": []
        },
        {
            "name": "Tunnel Entry South",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "6314.011230 55.799759 4117.666504",
            "triggermins": "-1 -0.2 -1",
            "triggermaxs": "1 1 1",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "6075.592285 55.800560 4657.256836",
                "6116.757813 71.591454 4614.720703",
                "6117.524902 56.040421 4604.689453",
                "6156.628906 55.800606 4581.278320",
                "6188.319336 130.046707 4547.044434",
                "6221.567383 130.081375 4521.052246",
                "6231.705078 55.800488 4508.809082",
                "6240.682129 130.205994 4481.427246",
                "6247.627441 143.504944 4484.320313",
                "6256.573730 44.843945 4467.751953",
                "6272.653320 141.270355 4447.660156",
                "6273.503418 127.562889 4449.053223",
                "6279.414063 130.109009 4492.275879",
                "6295.581055 14.456388 4511.241211",
                "6312.514648 141.286667 4381.575684",
                "6502.093750 193.032669 4802.139160",
                "6509.297363 197.245728 4824.055176",
                "6509.595215 193.072952 4805.573730",
                "6520.308594 195.181961 4855.830078",
                "6544.790039 195.511459 4913.388184"
            ],
            "spawnradius": -1.0,
            "bubaknum": 4,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18",
                "ZmbM_PatrolNormal_Autumn",
                "ZmbM_PatrolNormal_Flat",
                "ZmbM_PatrolNormal_PautRev",
                "ZmbM_PatrolNormal_Summer",
                "ZmbM_SoldierNormal",
                "ZmbM_nacSoldier_normal",
                "ZmbM_usSoldier_normal_Desert",
                "ZmbM_usSoldier_normal_Woodland",
                "ZmbM_ruSoldier_normal_Woodland1",
                "ZmbM_ruSoldier_normal_Woodland2"
            ],
            "bubakinventory": []
        },
        {
            "name": "Tunnel Exit Hill Northeast",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "6546.166992 206.674728 4919.541016",
            "triggermins": "",
            "triggermaxs": "",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "6075.592285 55.800560 4657.256836",
                "6116.757813 71.591454 4614.720703",
                "6117.524902 56.040421 4604.689453",
                "6156.628906 55.800606 4581.278320",
                "6188.319336 130.046707 4547.044434",
                "6221.567383 130.081375 4521.052246",
                "6231.705078 55.800488 4508.809082",
                "6240.682129 130.205994 4481.427246",
                "6247.627441 143.504944 4484.320313",
                "6256.573730 44.843945 4467.751953",
                "6272.653320 141.270355 4447.660156",
                "6273.503418 127.562889 4449.053223",
                "6279.414063 130.109009 4492.275879",
                "6295.581055 14.456388 4511.241211",
                "6312.514648 141.286667 4381.575684",
                "6502.093750 193.032669 4802.139160",
                "6509.297363 197.245728 4824.055176",
                "6509.595215 193.072952 4805.573730",
                "6520.308594 195.181961 4855.830078",
                "6544.790039 195.511459 4913.388184"
            ],
            "spawnradius": -1.0,
            "bubaknum": 4,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18",
                "ZmbM_PatrolNormal_Autumn",
                "ZmbM_PatrolNormal_Flat",
                "ZmbM_PatrolNormal_PautRev",
                "ZmbM_PatrolNormal_Summer",
                "ZmbM_SoldierNormal",
                "ZmbM_nacSoldier_normal",
                "ZmbM_usSoldier_normal_Desert",
                "ZmbM_usSoldier_normal_Woodland",
                "ZmbM_ruSoldier_normal_Woodland1",
                "ZmbM_ruSoldier_normal_Woodland2"
            ],
            "bubakinventory": []
        },
        {
            "name": "Tunnel Exit Hill Center",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "6246.349121 184.459122 4471.246094",
            "triggermins": "",
            "triggermaxs": "",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "6075.592285 55.800560 4657.256836",
                "6116.757813 71.591454 4614.720703",
                "6117.524902 56.040421 4604.689453",
                "6156.628906 55.800606 4581.278320",
                "6188.319336 130.046707 4547.044434",
                "6221.567383 130.081375 4521.052246",
                "6231.705078 55.800488 4508.809082",
                "6240.682129 130.205994 4481.427246",
                "6247.627441 143.504944 4484.320313",
                "6256.573730 44.843945 4467.751953",
                "6272.653320 141.270355 4447.660156",
                "6273.503418 127.562889 4449.053223",
                "6279.414063 130.109009 4492.275879",
                "6295.581055 14.456388 4511.241211",
                "6312.514648 141.286667 4381.575684",
                "6502.093750 193.032669 4802.139160",
                "6509.297363 197.245728 4824.055176",
                "6509.595215 193.072952 4805.573730",
                "6520.308594 195.181961 4855.830078",
                "6544.790039 195.511459 4913.388184"
            ],
            "spawnradius": -1.0,
            "bubaknum": 4,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18",
                "ZmbM_PatrolNormal_Autumn",
                "ZmbM_PatrolNormal_Flat",
                "ZmbM_PatrolNormal_PautRev",
                "ZmbM_PatrolNormal_Summer",
                "ZmbM_SoldierNormal",
                "ZmbM_nacSoldier_normal",
                "ZmbM_usSoldier_normal_Desert",
                "ZmbM_usSoldier_normal_Woodland",
                "ZmbM_ruSoldier_normal_Woodland1",
                "ZmbM_ruSoldier_normal_Woodland2"
            ],
            "bubakinventory": []
        },
        {
            "name": "Resevoir",
            "workinghours": "0-24",
            "triggerdependency": [],
            "triggerpos": "2201.145020 19.545652 892.763794",
            "triggermins": "-1 -0.2 -1",
            "triggermaxs": "1 1 1",
            "triggerradius": 0.0,
            "triggercylradius": 2.0,
            "triggercylheight": 3.0,
            "notification": "CREATURS TRIGGERED!",
            "notificationtime": 5,
            "triggerdelay": 720,
            "spawnerpos": [
                "1923.137085 2.050560 1194.968262",
                "1875.885620 2.050555 1213.488647",
                "1890.385986 2.050545 1254.113647",
                "2184.258301 11.601744 889.887512",
                "2123.009521 6.274053 944.094666",
                "32089.444580 2.908019 1050.201538",
                "2067.192139 3.104100 1169.034668",
                "2008.248535 2.193098 1166.756958",
                "1995.997681 2.050556 1126.938110"
            ],
            "spawnradius": -1.0,
            "bubaknum": 6,
            "onlyfilluptobubaknum": 0,
            "itemrandomdmg": 0,
            "bubaci": [
                "ZmbM_BloodSucker_superhardR",
                "fnr_Zed_09",
                "fnr_Zed_10",
                "fnr_Zed_12",
                "fnr_Zed_18",
                "ZmbF_MechanicNormal_Beige",
                "ZmbF_MechanicNormal_Green",
                "ZmbF_MechanicNormal_Grey",
                "ZmbF_MechanicNormal_Orange",
                "ZmbM_ConstrWorkerNormal_Beige",
                "ZmbM_ConstrWorkerNormal_Black",
                "ZmbM_ConstrWorkerNormal_Green",
                "ZmbM_ConstrWorkerNormal_Grey",
                "ZmbM_HeavyIndustryWorker",
                "ZmbM_MechanicSkinny_Blue",
                "ZmbM_MechanicSkinny_Green",
                "ZmbM_MechanicSkinny_Grey",
                "ZmbM_MechanicSkinny_Red",
                "ZmbM_OffshoreWorker_Green",
                "ZmbM_OffshoreWorker_Orange",
                "ZmbM_OffshoreWorker_Red",
                "ZmbM_OffshoreWorker_Yellow"
            ],
            "bubakinventory": []
        }
    ]
}
```
## MMG - Mightys Military Gear
[MMG - Mightys Military Gear](https://steamcommunity.com/sharedfiles/filedetails/?id=2663169692)

### cfgspawnabletypes.xml
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>

<!-- adapted for Alteria by garageman on 17-AUG-2024 -->

<!-- JPC-VEST -->

<spawnabletypes>
    <type name="MMG_JPC_Vest_black">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_Black" 		chance="0.20" />
			<item name="MMG_Med_Pouch_black" 		chance="0.20" />
			<item name="MMG_ammo_pouch_black" 		chance="0.20" />
			<item name="MMG_bottle_black" 			chance="0.20" />
			<item name="MMG_sheath_black" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_olive">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_olive" 		chance="0.20" />
			<item name="MMG_Med_Pouch_olive" 		chance="0.20" />
			<item name="MMG_ammo_pouch_olive" 		chance="0.20" />
			<item name="MMG_bottle_olive" 			chance="0.20" />
			<item name="MMG_sheath_olive" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_tan">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_tan" 			chance="0.20" />
			<item name="MMG_Med_Pouch_tan" 			chance="0.20" />
			<item name="MMG_ammo_pouch_tan" 		chance="0.20" />
			<item name="MMG_bottle_tan" 			chance="0.20" />
			<item name="MMG_sheath_tan" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_multicam">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_multicam" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicam" 	chance="0.20" />
			<item name="MMG_ammo_pouch_multicam" 	chance="0.20" />
			<item name="MMG_bottle_multicam" 		chance="0.20" />
			<item name="MMG_sheath_multicam" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_ammo_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_bottle_multicamblack" 		chance="0.20" />
			<item name="MMG_sheath_multicamblack" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_Med_Pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_ammo_pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_bottle_dark_woodland" 		chance="0.20" />
			<item name="MMG_sheath_dark_woodland" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_erdl">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_erdl" 	chance="0.20" />
			<item name="MMG_Med_Pouch_erdl" 	chance="0.20" />
			<item name="MMG_ammo_pouch_erdl" 	chance="0.20" />
			<item name="MMG_bottle_erdl" 		chance="0.20" />
			<item name="MMG_sheath_erdl" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_alpine">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_alpine" 	chance="0.20" />
			<item name="MMG_Med_Pouch_alpine" 	chance="0.20" />
			<item name="MMG_ammo_pouch_alpine" 	chance="0.20" />
			<item name="MMG_bottle_alpine" 		chance="0.20" />
			<item name="MMG_sheath_alpine" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_ucp">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_ucp" 		chance="0.20" />
			<item name="MMG_Med_Pouch_ucp" 		chance="0.20" />
			<item name="MMG_ammo_pouch_ucp"		chance="0.20" />
			<item name="MMG_bottle_ucp" 		chance="0.20" />
			<item name="MMG_sheath_ucp" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_Med_Pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_ammo_pouch_multicam_tropic"		chance="0.20" />
			<item name="MMG_bottle_multicam_tropic" 		chance="0.20" />
			<item name="MMG_sheath_multicam_tropic" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_JPC_Vest_atacs">
		<attachments chance="1.00">
			<item name="MMG_Mag_Pouch_atacs" 		chance="0.20" />
			<item name="MMG_Med_Pouch_atacs" 		chance="0.20" />
			<item name="MMG_ammo_pouch_atacs"		chance="0.20" />
			<item name="MMG_bottle_atacs" 			chance="0.20" />
			<item name="MMG_sheath_atacs" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
<!-- TT-VEST --> 
	<type name="MMG_tt_vest_black">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_black" 		chance="0.20" />
			<item name="MMG_double_magpouch_black" 		chance="0.20" />
			<item name="MMG_Med_Pouch_black" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_black" 			chance="0.20" />
			<item name="MMG_bottle_black" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
		</type>
	<type name="MMG_tt_vest_olive">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_green" 		chance="0.20" />
			<item name="MMG_double_magpouch_green" 		chance="0.20" />
			<item name="MMG_Med_Pouch_olive" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_olive" 			chance="0.20" />
			<item name="MMG_bottle_olive" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_tan">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_tan" 	chance="0.20" />
			<item name="MMG_double_magpouch_tan" 	chance="0.20" />
			<item name="MMG_Med_Pouch_tan" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_tan" 		chance="0.20" />
			<item name="MMG_bottle_tan" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_multicam">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_multicam" 	chance="0.20" />
			<item name="MMG_double_magpouch_multicam" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicam" 		chance="0.20" />
			<item name="MMG_ammo_Pouch_multicam" 		chance="0.20" />
			<item name="MMG_bottle_multicam" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_multicamblack" 		chance="0.20" />
			<item name="MMG_double_magpouch_multicamblack" 		chance="0.20" />
			<item name="MMG_Med_Pouch_multicamblack" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_multicamblack" 			chance="0.20" />
			<item name="MMG_bottle_multicamblack" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_double_magpouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_Med_Pouch_dark_woodland" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_dark_woodland" 			chance="0.20" />
			<item name="MMG_bottle_dark_woodland" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_erdl">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_erdl" 		chance="0.20" />
			<item name="MMG_double_magpouch_erdl" 		chance="0.20" />
			<item name="MMG_Med_Pouch_erdl" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_erdl" 			chance="0.20" />
			<item name="MMG_bottle_erdl" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_alpine">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_double_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_Med_Pouch_alpine" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_alpine" 			chance="0.20" />
			<item name="MMG_bottle_alpine" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_ucp">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_ucp" 	chance="0.20" />
			<item name="MMG_double_magpouch_ucp" 	chance="0.20" />
			<item name="MMG_Med_Pouch_ucp" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_ucp" 		chance="0.20" />
			<item name="MMG_bottle_ucp" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_double_magpouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicam_tropic" 			chance="0.20" />
			<item name="MMG_ammo_Pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_bottle_multicam_tropic" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_tt_vest_atacs">
		<attachments chance="1.00">
			<item name="MMG_double_magpouch_atacs" 	chance="0.20" />
			<item name="MMG_double_magpouch_atacs" 	chance="0.20" />
			<item name="MMG_Med_Pouch_atacs" 		chance="0.20" />
			<item name="MMG_ammo_Pouch_atacs" 		chance="0.20" />
			<item name="MMG_bottle_atacs" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
<!-- CHESTRIG --> 
	<type name="MMG_chestrig_black">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_black" 		chance="0.20" />
			<item name="MMG_double_magpouch_black" 	chance="0.20" />
			<item name="MMG_bottle_black" 			chance="0.20" />
			<item name="MMG_sheath_black" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_green">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_olive" 		chance="0.20" />
			<item name="MMG_ammo_pouch_olive" 		chance="0.20" />
			<item name="MMG_bottle_olive" 			chance="0.20" />
			<item name="MMG_sheath_olive" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_tan">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_tan" 			chance="0.20" />
			<item name="MMG_double_magpouch_tan" 	chance="0.20" />
			<item name="MMG_bottle_tan" 			chance="0.20" />
			<item name="MMG_sheath_tan" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_multicam">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicam" 	chance="0.20" />
			<item name="MMG_ammo_pouch_multicam" 	chance="0.20" />
			<item name="MMG_bottle_multicam" 		chance="0.20" />
			<item name="MMG_sheath_multicam" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_ammo_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_bottle_multicamblack" 		chance="0.20" />
			<item name="MMG_sheath_multicamblack" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_ammo_pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_bottle_dark_woodland" 		chance="0.20" />
			<item name="MMG_sheath_dark_woodland" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_erdl">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_erdl" 	chance="0.20" />
			<item name="MMG_ammo_pouch_erdl" 	chance="0.20" />
			<item name="MMG_bottle_erdl" 		chance="0.20" />
			<item name="MMG_sheath_erdl" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_alpine">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_alpine" 	chance="0.20" />
			<item name="MMG_ammo_pouch_alpine" 	chance="0.20" />
			<item name="MMG_bottle_alpine" 		chance="0.20" />
			<item name="MMG_sheath_alpine" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_chestrig_ucp">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_ucp" 		chance="0.20" />
			<item name="MMG_ammo_pouch_ucp"		chance="0.20" />
			<item name="MMG_bottle_ucp" 		chance="0.20" />
			<item name="MMG_sheath_ucp" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
	</type>
	<type name="mmg_chestrig_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_ammo_pouch_multicam_tropic"		chance="0.20" />
			<item name="MMG_bottle_multicam_tropic" 		chance="0.20" />
			<item name="MMG_sheath_multicam_tropic" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />
		</attachments>
	</type>
	<type name="mmg_chestrig_atacs">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_atacs" 		chance="0.20" />
			<item name="MMG_ammo_pouch_atacs"		chance="0.20" />
			<item name="MMG_bottle_atacs" 			chance="0.20" />
			<item name="MMG_sheath_atacs" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
<!-- MK III VEST -->
	<type name="MMG_MK_III_Armor_black">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_black" 	chance="0.20" />
			<item name="MMG_double_magpouch_black" 	chance="0.20" />
			<item name="MMG_Med_Pouch_black" 		chance="0.20" />
			<item name="MMG_tactical_pouch_black" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_green">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_green"	chance="0.20" />
			<item name="MMG_double_magpouch_green" 	chance="0.20" />
			<item name="MMG_Med_Pouch_olive" 		chance="0.20" />
			<item name="MMG_tactical_pouch_green"	chance="0.20" />
			<item name="MMG_nbc_pouch"				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_tan">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_tan"	chance="0.20" />
			<item name="MMG_double_magpouch_tan" 	chance="0.20" />
			<item name="MMG_Med_Pouch_tan" 			chance="0.20" />
			<item name="MMG_tactical_pouch_tan" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_multicam">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_multicam" 	chance="0.20" />
			<item name="MMG_double_magpouch_multicam" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicam" 		chance="0.20" />
			<item name="MMG_tactical_pouch_multicam" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_multicamblack" 	chance="0.20" />
			<item name="MMG_double_magpouch_multicamblack" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicamblack" 		chance="0.20" />
			<item name="MMG_tactical_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_woodland" 		chance="0.20" />
			<item name="MMG_double_magpouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_Med_Pouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_tactical_pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_erdl">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_erdl" 	chance="0.20" />
			<item name="MMG_double_magpouch_erdl" 	chance="0.20" />
			<item name="MMG_Med_Pouch_erdl" 		chance="0.20" />
			<item name="MMG_tactical_pouch_erdl" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_alpine">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_double_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_Med_Pouch_alpine" 			chance="0.20" />
			<item name="MMG_tactical_pouch_alpine" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_ucp">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_ucp" 	chance="0.20" />
			<item name="MMG_double_magpouch_ucp" 	chance="0.20" />
			<item name="MMG_Med_Pouch_ucp" 			chance="0.20" />
			<item name="MMG_tactical_pouch_ucp" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_double_magpouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_Med_Pouch_multicam_tropic" 			chance="0.20" />
			<item name="MMG_tactical_pouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />
		</attachments>
	</type>
	<type name="MMG_MK_III_Armor_atacs">
		<attachments chance="1.00">
			<item name="MMG_single_magpouch_atacs" 		chance="0.20" />
			<item name="MMG_double_magpouch_atacs" 		chance="0.20" />
			<item name="MMG_Med_Pouch_atacs" 			chance="0.20" />
			<item name="MMG_tactical_pouch_atacs" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
	</type>
<!-- MK-V VEST -->
	<type name="MMG_MK_V_Armor_black">
		<attachments chance="1.00">
			<item name="MMG_Holster_black" 				chance="0.20" />
			<item name="MMG_double_magpouch_black" 		chance="0.20" />
			<item name="MMG_double_magpouch_black" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_black" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_black" 	chance="0.20" />
			<item name="MMG_sheath_black" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_green">
		<attachments chance="1.00">
			<item name="MMG_Holster_green" 				chance="0.20" />
			<item name="MMG_double_magpouch_green" 		chance="0.20" />
			<item name="MMG_double_magpouch_green" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_green" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_green" 	chance="0.20" />
			<item name="MMG_sheath_olive" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_tan">
		<attachments chance="1.00">
			<item name="MMG_Holster_tan" 				chance="0.20" />
			<item name="MMG_double_magpouch_tan" 		chance="0.20" />
			<item name="MMG_double_magpouch_tan" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_tan" 		chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_tan" 	chance="0.20" />
			<item name="MMG_sheath_tan"					chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_multicam">
		<attachments chance="1.00">
			<item name="MMG_Holster_multicam" 				chance="0.20" />
			<item name="MMG_double_magpouch_multicam" 		chance="0.20" />
			<item name="MMG_double_magpouch_multicam" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_multicam" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_multicam" 	chance="0.20" />
			<item name="MMG_sheath_multicam" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_Holster_multicamblack" 				chance="0.20" />
			<item name="MMG_double_magpouch_multicamblack" 		chance="0.20" />
			<item name="MMG_double_magpouch_multicamblack" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_sheath_multicamblack" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_Holster_dark_woodland" 				chance="0.20" />
			<item name="MMG_double_magpouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_double_magpouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_sheath_dark_woodland" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_erdl">
		<attachments chance="1.00">
			<item name="MMG_Holster_erdl" 				chance="0.20" />
			<item name="MMG_double_magpouch_erdl" 		chance="0.20" />
			<item name="MMG_double_magpouch_erdl" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_erdl" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_erdl" 	chance="0.20" />
			<item name="MMG_sheath_erdl" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_alpine">
		<attachments chance="1.00">
			<item name="MMG_Holster_alpine" 			chance="0.20" />
			<item name="MMG_double_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_double_magpouch_alpine" 	chance="0.20" />
			<item name="MMG_mk5_utility_pouch_alpine" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_alpine" 	chance="0.20" />
			<item name="MMG_sheath_alpine" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_ucp">
		<attachments chance="1.00">
			<item name="MMG_Holster_ucp" 				chance="0.20" />
			<item name="MMG_double_magpouch_ucp" 		chance="0.20" />
			<item name="MMG_double_magpouch_ucp" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_ucp" 		chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_ucp" 	chance="0.20" />
			<item name="MMG_sheath_ucp" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_Holster_multicam_tropic" 				chance="0.20" />
			<item name="MMG_double_magpouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_double_magpouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_sheath_multicam_tropic" 				chance="0.20" />
		</attachments>
	</type>
	<type name="MMG_MK_V_Armor_atacs">
		<attachments chance="1.00">
			<item name="MMG_Holster_atacs" 				chance="0.20" />
			<item name="MMG_double_magpouch_atacs" 		chance="0.20" />
			<item name="MMG_double_magpouch_atacs" 		chance="0.20" />
			<item name="MMG_mk5_utility_pouch_atacs" 	chance="0.20" />
			<item name="MMG_mk_V_grenade_pouch_atacs" 	chance="0.20" />
			<item name="MMG_sheath_atacs" 				chance="0.20" />
		</attachments>
	</type>
<!-- BELT -->
	<type name="MMG_falcon_b1_belt_black">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_black" 		chance="0.20" />
			<item name="MMG_tactical_pouch_black" 	chance="0.20" />
			<item name="MMG_Holster_black" 			chance="0.20" />
			<item name="MMG_tactical_pouch_black" 	chance="0.20" />
			<item name="MMG_carbine_red" 			chance="0.05" />
			<item name="MMG_carbine_blue" 			chance="0.05" />
			<item name="MMG_carbine_green" 			chance="0.05" />
			<item name="MMG_carbine_black" 			chance="0.05" />
			<item name="MMG_carbine_grey" 			chance="0.05" />
		    <item name="MMG_carbine_orange" 		chance="0.05" />
			<item name="MMG_Epinephrine" 			chance="0.10" />
			<item name="MMG_Morphine" 				chance="0.10" />
			<item name="MMG_sheath_black" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_olive">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_olive" 		chance="0.20" />
			<item name="MMG_tactical_pouch_green" 	chance="0.20" />
			<item name="MMG_Holster_green" 			chance="0.20" />
			<item name="MMG_carbine_red" 			chance="0.05" />
			<item name="MMG_carbine_blue" 			chance="0.05" />
			<item name="MMG_carbine_green" 			chance="0.05" />
			<item name="MMG_carbine_black" 			chance="0.05" />
			<item name="MMG_carbine_grey" 			chance="0.05" />
		    <item name="MMG_carbine_orange" 		chance="0.05" />
			<item name="MMG_Epinephrine" 			chance="0.10" />
			<item name="MMG_Morphine" 				chance="0.10" />
			<item name="MMG_sheath_olive" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_tan">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_tan" 			chance="0.20" />
			<item name="MMG_tactical_pouch_tan" 	chance="0.20" />
			<item name="MMG_Holster_tan" 			chance="0.20" />
			<item name="MMG_carbine_red" 			chance="0.05" />
			<item name="MMG_carbine_blue" 			chance="0.05" />
			<item name="MMG_carbine_green" 			chance="0.05" />
			<item name="MMG_carbine_black" 			chance="0.50" />
			<item name="MMG_carbine_grey" 			chance="0.50" />
		    <item name="MMG_carbine_orange" 		chance="0.50" />
			<item name="MMG_Epinephrine" 			chance="0.10" />
			<item name="MMG_Morphine" 				chance="0.10" />
			<item name="MMG_sheath_tan" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 				chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_multicam">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicam" 		chance="0.20" />
			<item name="MMG_tactical_pouch_multicam" 	chance="0.20" />
			<item name="MMG_Holster_multicam" 			chance="0.20" />
			<item name="MMG_carbine_red" 				chance="0.05" />
			<item name="MMG_carbine_blue" 				chance="0.05" />
			<item name="MMG_carbine_green" 				chance="0.05" />
			<item name="MMG_carbine_black" 				chance="0.05" />
			<item name="MMG_carbine_grey" 				chance="0.05" />
		    <item name="MMG_carbine_orange" 			chance="0.05" />
			<item name="MMG_Epinephrine" 				chance="0.10" />
			<item name="MMG_Morphine" 					chance="0.10" />
			<item name="MMG_sheath_multicam" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicamblack" 		chance="0.20" />
			<item name="MMG_tactical_pouch_multicamblack" 	chance="0.20" />
			<item name="MMG_Holster_multicamblack" 			chance="0.20" />
			<item name="MMG_carbine_red" 					chance="0.05" />
			<item name="MMG_carbine_blue" 					chance="0.05" />
			<item name="MMG_carbine_green" 					chance="0.05" />
			<item name="MMG_carbine_black" 					chance="0.05" />
			<item name="MMG_carbine_grey" 					chance="0.05" />
		    <item name="MMG_carbine_orange" 				chance="0.05" />
			<item name="MMG_Epinephrine" 					chance="0.10" />
			<item name="MMG_Morphine" 						chance="0.10" />
			<item name="MMG_sheath_multicamblack" 			chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_dark_woodland" 			chance="0.20" />
			<item name="MMG_tactical_pouch_dark_woodland" 		chance="0.20" />
			<item name="MMG_Holster_dark_woodland" 				chance="0.20" />
			<item name="MMG_carbine_red" 						chance="0.05" />
			<item name="MMG_carbine_blue" 						chance="0.05" />
			<item name="MMG_carbine_green" 						chance="0.05" />
			<item name="MMG_carbine_black" 						chance="0.05" />
			<item name="MMG_carbine_grey" 						chance="0.05" />
		    <item name="MMG_carbine_orange" 					chance="0.05" />
			<item name="MMG_Epinephrine" 						chance="0.10" />
			<item name="MMG_Morphine" 							chance="0.10" />
			<item name="MMG_sheath_dark_woodland" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_erdl">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_erdl" 					chance="0.20" />
			<item name="MMG_tactical_pouch_erdl" 				chance="0.20" />
			<item name="MMG_Holster_erdl" 						chance="0.20" />
			<item name="MMG_carbine_red" 						chance="0.05" />
			<item name="MMG_carbine_blue" 						chance="0.05" />
			<item name="MMG_carbine_green" 						chance="0.05" />
			<item name="MMG_carbine_black" 						chance="0.05" />
			<item name="MMG_carbine_grey" 						chance="0.05" />
		    <item name="MMG_carbine_orange" 					chance="0.05" />
			<item name="MMG_Epinephrine" 						chance="0.10" />
			<item name="MMG_Morphine" 							chance="0.10" />
			<item name="MMG_sheath_erdl" 						chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_alpine">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_alpine" 			chance="0.20" />
			<item name="MMG_tactical_pouch_alpine" 		chance="0.20" />
			<item name="MMG_Holster_alpine" 			chance="0.20" />
			<item name="MMG_carbine_red" 				chance="0.05" />
			<item name="MMG_carbine_blue" 				chance="0.05" />
			<item name="MMG_carbine_green" 				chance="0.05" />
			<item name="MMG_carbine_black" 				chance="0.05" />
			<item name="MMG_carbine_grey" 				chance="0.05" />
		    <item name="MMG_carbine_orange" 			chance="0.05" />
			<item name="MMG_Epinephrine" 				chance="0.10" />
			<item name="MMG_Morphine" 					chance="0.10" />
			<item name="MMG_sheath_alpine" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_ucp">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_ucp" 				chance="0.20" />
			<item name="MMG_tactical_pouch_ucp" 		chance="0.20" />
			<item name="MMG_Holster_ucp" 				chance="0.20" />
			<item name="MMG_carbine_red" 				chance="0.05" />
			<item name="MMG_carbine_blue" 				chance="0.05" />
			<item name="MMG_carbine_green" 				chance="0.05" />
			<item name="MMG_carbine_black" 				chance="0.05" />
			<item name="MMG_carbine_grey" 				chance="0.05" />
		    <item name="MMG_carbine_orange" 			chance="0.05" />
			<item name="MMG_Epinephrine" 				chance="0.10" />
			<item name="MMG_Morphine" 					chance="0.10" />
			<item name="MMG_sheath_ucp" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_multicam_tropic" 		chance="0.20" />
			<item name="MMG_tactical_pouch_multicam_tropic" chance="0.20" />
			<item name="MMG_Holster_multicam_tropic" 		chance="0.20" />
			<item name="MMG_carbine_red" 					chance="0.05" />
			<item name="MMG_carbine_blue" 					chance="0.05" />
			<item name="MMG_carbine_green" 					chance="0.05" />
			<item name="MMG_carbine_black" 					chance="0.05" />
			<item name="MMG_carbine_grey" 					chance="0.05" />
		    <item name="MMG_carbine_orange" 				chance="0.05" />
			<item name="MMG_Epinephrine" 					chance="0.10" />
			<item name="MMG_Morphine" 						chance="0.10" />
			<item name="MMG_sheath_multicam_tropic" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 						chance="0.05" />	
		</attachments>
	</type>
	<type name="MMG_falcon_b1_belt_atacs">
		<attachments chance="1.00">
			<item name="MMG_Med_Pouch_atacs" 			chance="0.20" />
			<item name="MMG_tactical_pouch_atacs" 		chance="0.20" />
			<item name="MMG_Holster_atacs" 				chance="0.20" />
			<item name="MMG_carbine_red" 				chance="0.05" />
			<item name="MMG_carbine_blue" 				chance="0.05" />
			<item name="MMG_carbine_green" 				chance="0.05" />
			<item name="MMG_carbine_black" 				chance="0.05" />
			<item name="MMG_carbine_grey" 				chance="0.05" />
		    <item name="MMG_carbine_orange" 			chance="0.05" />
			<item name="MMG_Epinephrine" 				chance="0.10" />
			<item name="MMG_Morphine" 					chance="0.10" />
			<item name="MMG_sheath_atacs" 				chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />	
		</attachments>
	</type>
<!-- MMG CARRIER PACK -->
	<type name="MMG_carrier_backpack_black">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
			<item name="Chemlight_Blue" 	chance="0.05" />
			<item name="Chemlight_Green" 	chance="0.05" />
			<item name="Chemlight_Red" 		chance="0.05" />
			<item name="Chemlight_White" 	chance="0.05" />
			<item name="Chemlight_yellow" 	chance="0.05" />
		</attachments>
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_olive">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_multicam">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_multicamblack">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_tan">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_dark_woodland">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_erdl">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_alpine">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_ucp">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_multicam_tropic">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
	<type name="MMG_carrier_backpack_atacs">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
	    <cargo preset="mixArmy" />
	    <cargo preset="foodVillage" />
	</type>
<!-- MMG SUPPLYBAG -->
	<type name="MMG_supplybag_black">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_olive">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_multicam">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_tan">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_dark_woodland">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_erdl">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_alpine">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_ucp">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_multicam_tropic">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_supplybag_atacs">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	  <!--MMG assault packs-->
	<type name="MMG_assault_pack_black">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_olive">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_multicam">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_multicamblack">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_tan">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_dark_woodland">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_erdl">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_alpine">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_ucp">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_mct">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_assault_pack_atacs">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
<!-- MMG CAMELBACK -->
	<type name="MMG_camelback_black">
		<attachments chance="1.00">
			<item name="PersonalRadio" 			chance="0.33" />
			<item name="MMG_Med_Pouch_black" 	chance="0.20" />
			<item name="MMG_bottle_black" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_green">
		<attachments chance="1.00">
			<item name="PersonalRadio" 			chance="0.33" />
			<item name="MMG_Med_Pouch_olive" 	chance="0.20" />
			<item name="MMG_bottle_olive" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_multicam">
		<attachments chance="1.00">
			<item name="PersonalRadio" 			chance="0.33" />
			<item name="MMG_Med_Pouch_multicam" chance="0.20" />
			<item name="MMG_bottle_multicam" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_multicamblack">
		<attachments chance="1.00">
			<item name="PersonalRadio" 							chance="0.33" />
			<item name="MMG_Med_Pouch_multicamblack" 			chance="0.20" />
			<item name="MMG_bottle_multicamblack"		 		chance="0.20" />
			<item name="MMG_nbc_pouch" 							chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_tan">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
			<item name="MMG_Med_Pouch_tan" 	chance="0.20" />
			<item name="MMG_bottle_tan" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 		chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_dark_woodland">
		<attachments chance="1.00">
			<item name="PersonalRadio" 					chance="0.33" />
			<item name="MMG_Med_Pouch_dark_woodland" 	chance="0.20" />
			<item name="MMG_bottle_dark_woodland" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 					chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_erdl">
		<attachments chance="1.00">
			<item name="PersonalRadio" 			chance="0.33" />
			<item name="MMG_Med_Pouch_erdl" 	chance="0.20" />
			<item name="MMG_bottle_erdl" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_alpine">
		<attachments chance="1.00">
			<item name="PersonalRadio" 			chance="0.33" />
			<item name="MMG_Med_Pouch_alpine" 	chance="0.20" />
			<item name="MMG_bottle_alpine" 		chance="0.20" />
			<item name="MMG_nbc_pouch" 			chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_ucp">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
			<item name="MMG_Med_Pouch_ucp" 	chance="0.20" />
			<item name="MMG_bottle_ucp" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 		chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_multicam_tropic">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
			<item name="MMG_Med_Pouch_multicam_tropic" 	chance="0.20" />
			<item name="MMG_bottle_multicam_tropic" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 		chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_camelback_atacs">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
			<item name="MMG_Med_Pouch_atacs" 	chance="0.20" />
			<item name="MMG_bottle_atacs" 	chance="0.20" />
			<item name="MMG_nbc_pouch" 		chance="0.05" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<!--MMG MMPS-->
	<type name="MMG_mmps_bag_black">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_green">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_multicam">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_multicamblack">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_tan">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_dark_woodland">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_erdl">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_alpine">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_ucp">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_multicam_tropic">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
	<type name="MMG_mmps_bag_atacs">
		<attachments chance="1.00">
			<item name="PersonalRadio" 		chance="0.33" />
		</attachments>
		<attachments preset="add_a_chemlight" />
		<cargo preset="mixArmy" />
		<cargo preset="mixArmy" />
		<cargo preset="foodVillage" />
	</type>
<!-- POUCHES -->
<!-- MMG MAG POUCH -->
	<type name="MMG_Mag_Pouch_Black">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_olive">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_multicam">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_multicamblack">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_tan">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_dark_woodland">
			<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_erdl">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_alpine">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_ucp">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_multicam_tropic">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mag_pouch_atacs">
		<cargo preset="mixArmy" />
	</type>
	
<!--MMG MED POUCH -->
	<type name="MMG_Med_Pouch_black">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_olive">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
    </type>
	<type name="MMG_Med_Pouch_multicam">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_multicamblack">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_tan">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_dark_woodland">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_erdl">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_alpine">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_ucp">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_multicam_tropic">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	<type name="MMG_Med_Pouch_atacs">
		<tag name="shelves" />
		<cargo chance="1">
			<item name="BandageDressing" />
		</cargo>
		<cargo chance="0.8">
			<item name="Thermometer" />
		</cargo>
		<cargo chance="0.8">
			<item name="StartKitIV" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodBagEmpty" />
		</cargo>
		<cargo chance="0.8">
			<item name="BloodTestKit" />
		</cargo>
	</type>
	
<!-- MMG AMMO POUCH -->
	<type name="MMG_ammo_pouch_black">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_olive">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_multicam">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_multicamblack">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_tan">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_dark_woodland">
			<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_erdl">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_alpine">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_ucp">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_multicam_tropic">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_ammo_pouch_atacs">
		<cargo preset="mixArmy" />
	</type>
	
<!-- MMG TACTICAL POUCH -->
	<type name="MMG_tactical_pouch_black">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_green">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_multicam">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_multicamblack">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_tan">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_dark_woodland">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_erdl">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_alpine">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_ucp">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_multicam_tropic">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_tactical_pouch_atacs">
		<cargo preset="mixArmy" />
	</type>
	
<!-- MMG MK-V UTILITY POUCH -->
	<type name="MMG_mk5_utility_pouch_black">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_green">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_multicam">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_multicamblack">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_tan">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_dark_woodland">
      <cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_erdl">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_alpine">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_ucp">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_multicam_tropic">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_utility_pouch_atacs">
		<cargo preset="mixArmy" />
	</type>
	
<!-- MMG MK-V GRENADE POUCH -->
	<type name="MMG_mk5_grenade_pouch_black">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_green">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_tan">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_multicam">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_multicamblack">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_erdl">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_alpine">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_dark_woodland">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_ucp">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_multicam_tropic">
		<cargo preset="mixArmy" />
	</type>
	<type name="MMG_mk5_grenade_pouch_atacs">
		<cargo preset="mixArmy" />
	</type>

<!-- HELMETS -->
<!-- MMG TACTICAL HELMET -->
	<type name="MMG_tactical_helmet_black">
		<attachments chance="1.00">
			<item name="MMG_headphones_black" 			chance="0.20" />
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_green">
		<attachments chance="1.00">
			<item name="MMG_headphones_green" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_tan">
		<attachments chance="1.00">
			<item name="MMG_headphones_tan" 			chance="0.20" />
			<item name="mmg_gp_nvg_tan" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_multicam">
		<attachments chance="1.00">
			<item name="MMG_headphones_tan" 			chance="0.20" />
			<item name="mmg_gp_nvg_tan" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_multicamblack">
		<attachments chance="1.00">
			<item name="MMG_headphones_green" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_erdl">
		<attachments chance="1.00">
			<item name="MMG_headphones_green" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_alpine">
		<attachments chance="1.00">
			<item name="MMG_headphones_gren" 			chance="0.20" />
			<item name="mmg_gp_nvg_grey" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_dark_woodland">
		<attachments chance="1.00">
			<item name="MMG_headphones_black" 			chance="0.20" />
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_ucp">
		<attachments chance="1.00">
			<item name="MMG_headphones_ucp" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_multicam_tropic">
		<attachments chance="1.00">
			<item name="MMG_headphones_green" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_tactical_helmet_atacs">
		<attachments chance="1.00">
			<item name="MMG_headphones_green" 			chance="0.20" />
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	
<!-- MMG STRIKER HELMET -->
	<type name="MMG_striker_helmet_black">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_green">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_tan">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_tan" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_multicam">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_ucp">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_grey" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_multicamblack">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_erdl">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_green" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_alpine">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_grey" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_dark_woodland">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_multicam_tropic">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
	<type name="MMG_striker_helmet_atacs">
		<attachments chance="1.00">
			<item name="mmg_gp_nvg_black" 				chance="0.05" />
			<item name="NVGoggles" 						chance="0.05" />
			<item name="UniversalLight" 				chance="0.15" />
		</attachments>
	</type>
</spawnabletypes>
```

## Much Stuff Pack
[MuchStuffPack](https://steamcommunity.com/sharedfiles/filedetails/?id=1991570984)

## Search for Loot

### include GSC-classnames (... boxes ...)

## Munghard's Itempack
[MunghardsItempack](https://steamcommunity.com/sharedfiles/filedetails/?id=1734713776)

### cfgspawnables.xml
```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>

<!-- source: https://pastebin.com/jzBPMPjn -->
<!-- adapted by Garageman on 22-AUG-2024 -->

<spawnabletypes>

	<type name="csmcmillan_mung">
		<attachment chance="0.50">
			<item name=" Mag_cs5_10Rnd_mung" chance="1.00" />
		</attachment>
		<attachment chance="0.50">
			<item name="mcmillan_buttstock" chance="1.00" />
		</attachment>
	</type>
	
	<type name="jaakari_simple_tan_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_simple_black_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_simple_camo_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_simple_brown_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_tan_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_black_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_camo_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="jaakari_brown_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
		</attachments>
	</type>
	<type name="bag_6B38_Snow_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="AmmoBox" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="PlateCarrierPouches" chance="0.50" />
		</attachments>
	</type>
	<type name="bag_6B38_camo_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="AmmoBox" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="PlateCarrierPouches" chance="0.50" />
		</attachments>
	</type>
	<type name="bag_6B38_black_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="AmmoBox" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="PlateCarrierPouches" chance="0.50" />
		</attachments>
	</type>
	<type name="bag_6B38_LETO_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="AmmoBox" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="PlateCarrierPouches" chance="0.50" />
		</attachments>
	</type>
	<type name="Hikingbagmung_pink">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_meow">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_snow">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_white">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_yellow">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_red">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_blue">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_green">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_black">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="Hikingbagmung_camo">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="PersonalRadio" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Chemlight_Blue" chance="0.50" />
			<item name="Chemlight_Green" chance="0.50" />
			<item name="Chemlight_Red" chance="0.50" />
			<item name="Chemlight_White" chance="0.50" />
			<item name="Chemlight_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="MediumTent" chance="0.50" />
			<item name="MediumTent_Green" chance="0.50" />
			<item name="MediumTent_Orange" chance="0.50" />
			<item name="Camonet" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Pot" chance="0.50" />
			<item name="dutchoven_mung" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Tripod" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="FirstAidKit" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Compass" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Binoculars" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="oillamp_mung" chance="0.50" />
			<item name="PortableGasLamp" chance="0.50" />
			<item name="PortableGasStove" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<cargo chance="0.50">
			<item name="LargeGasCanister" chance="0.50" />
			<item name="MediumGasCanister" chance="0.50" />
			<item name="SmallGasCanister" chance="0.50" />
			<item name="kv5_mung" chance="0.50" />
		</cargo>
	</type>
	<type name="simplebackpack_blue_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="SmallProtectorCase" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Bear_Beige" chance="0.50" />
			<item name="Bear_Dark" chance="0.50" />
			<item name="Bear_Pink" chance="0.50" />
			<item name="Bear_White" chance="0.50" />
		</attachments>
	</type>
	<type name="simplebackpack_camoblack_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="SmallProtectorCase" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Bear_Beige" chance="0.50" />
			<item name="Bear_Dark" chance="0.50" />
			<item name="Bear_Pink" chance="0.50" />
			<item name="Bear_White" chance="0.50" />
		</attachments>
	</type>
	<type name="simplebackpack_green_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="SmallProtectorCase" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Bear_Beige" chance="0.50" />
			<item name="Bear_Dark" chance="0.50" />
			<item name="Bear_Pink" chance="0.50" />
			<item name="Bear_White" chance="0.50" />
		</attachments>
	</type>
	<type name="simplebackpack_redpink_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="SmallProtectorCase" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Bear_Beige" chance="0.50" />
			<item name="Bear_Dark" chance="0.50" />
			<item name="Bear_Pink" chance="0.50" />
			<item name="Bear_White" chance="0.50" />
		</attachments>
	</type>
	<type name="simplebackpack_redyellow_mung">
		<attachments chance="0.50">
			<item name="Canteen" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Flashlight" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="WaterproofBag_Green" chance="0.50" />
			<item name="WaterproofBag_Orange" chance="0.50" />
			<item name="WaterproofBag_Yellow" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="SmallProtectorCase" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Bear_Beige" chance="0.50" />
			<item name="Bear_Dark" chance="0.50" />
			<item name="Bear_Pink" chance="0.50" />
			<item name="Bear_White" chance="0.50" />
		</attachments>
	</type>
	<type name="fannypack_pink_mung">
		<attachments chance="0.50">
			<item name="PlateCarrierHolster" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Machete" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Hatchet" chance="0.50" />
		</attachments>
	</type>
	<type name="fannypack_black_mung">
		<attachments chance="0.50">
			<item name="PlateCarrierHolster" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Machete" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Hatchet" chance="0.50" />
		</attachments>
	</type>
	<type name="fannypack_camo_mung">
		<attachments chance="0.50">
			<item name="PlateCarrierHolster" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Machete" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Hatchet" chance="0.50" />
		</attachments>
	</type>
	<type name="fannypack_multi_mung">
		<attachments chance="0.50">
			<item name="PlateCarrierHolster" chance="0.20" />
		</attachments>
		<attachments chance="0.50">
			<item name="Machete" chance="0.50" />
		</attachments>
		<attachments chance="0.50">
			<item name="Hatchet" chance="0.50" />
		</attachments>
	</type>
</spawnabletypes>
```
## SNAFU Weapons

### cfgrandompresets.xml

### the files

## DayZ-Rat

### cfgrandompresets.xml ;-)

### the files

# Customized Loot Spawn

## Land_Tenement_Big - mapgroupproto.xml
The large building blocks (called Land_Tenement_Big) do not spawn any loot - as configured:

```xml
	<group name="Land_Tenement_Big" lootmax="0">
		<usage name="Town" />
		<container name="lootFloor" lootmax="0">
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<tag name="floor" />
		</container>
		<container name="lootshelves" lootmax="0">
			<category name="clothes" />
			<category name="books" />
			<tag name="shelves" />
		</container>
		<container name="lootweapons" lootmax="0">
			<category name="weapons" />
			<category name="explosives" />
		</container>
	</group>
```

I copied/pasted the configuration out of Namalsk's `mapgroupproto.xml`, and modified the categories and usage names:

```xml
	<group name="Land_Tenement_Big" lootmax="32" >
		<container name="FloorCivilian" lootmax="30" >
			<category name="tools" />
			<category name="food" />
			<category name="containers" />
			<category name="clothes" />
			<category name="books" />
			<usage name="Office"/>
			<usage name="School"/>
			<usage name="Town"/>
			<usage name="Village"/>
			<point pos="5.215211 15.123657 9.234131" range="0.100000" height="0.250000" />
			<point pos="3.862917 -2.640669 10.493590" range="0.108582" height="0.188389" />
			<point pos="6.573243 15.137600 8.968749" range="0.134375" height="0.335938" />
			<point pos="6.546386 -5.706966 -6.059875" range="0.134375" height="0.335938" />
			<point pos="5.792849 15.128983 9.140808" range="0.134375" height="0.335938" />
			<point pos="-5.817996 -5.260164 10.468321" range="0.168750" height="0.299999" />
			<point pos="-6.394290 -5.260164 10.442260" range="0.168750" height="0.299999" />
			<point pos="3.637451 10.988808 -3.871583" range="0.169922" height="0.424805" />
			<point pos="-6.452515 1.134655 -9.014037" range="0.184937" height="0.462343" />
			<point pos="-4.328002 14.929802 -10.531922" range="0.197030" height="0.492575" />
			<point pos="3.606324 14.388580 3.606445" range="0.197998" height="0.494995" />
			<point pos="2.170410 14.239140 3.801819" range="0.201904" height="0.504760" />
			<point pos="-2.766847 -5.170860 3.249022" range="0.203125" height="0.357735" />
			<point pos="-1.725957 14.734657 8.610045" range="0.203125" height="0.507813" />
			<point pos="6.648804 -5.170860 -2.575257" range="0.203125" height="0.357811" />
			<point pos="-4.352051 -5.170561 -0.576600" range="0.203125" height="0.357744" />
			<point pos="4.361328 -5.170860 -3.900391" range="0.203125" height="0.357635" />
			<point pos="-6.092528 1.631142 -6.124145" range="0.203125" height="0.357403" />
			<point pos="-6.166992 1.134655 -10.227906" range="0.203125" height="0.507813" />
			<point pos="4.347900 -5.170860 -2.693848" range="0.203125" height="0.357399" />
			<point pos="-2.759523 -5.170860 3.787780" range="0.203125" height="0.357841" />
			<point pos="4.370971 11.829140 -3.932190" range="0.203125" height="0.357548" />
			<point pos="6.156250 11.829140 -2.591858" range="0.203125" height="0.357666" />
			<point pos="6.677490 11.829140 -2.595337" range="0.203125" height="0.357635" />
			<point pos="-4.517944 1.134655 -10.295532" range="0.219543" height="0.548858" />
			<point pos="-1.989017 7.588558 5.681335" range="0.224365" height="0.560912" />
			<point pos="-5.403566 8.291294 9.901427" range="0.225342" height="0.563355" />
			<point pos="-0.713630 14.734657 10.053589" range="0.231384" height="0.578460" />
			<point pos="3.605225 10.990486 -3.289185" range="0.232300" height="0.580750" />
			<point pos="3.562866 -6.011316 -3.913391" range="0.233704" height="0.584260" />
			<point pos="2.980225 14.390430 3.630737" range="0.235107" height="0.587767" />
			<point pos="-6.140379 1.798820 -3.140200" range="0.237500" height="0.593750" />
			<point pos="-4.423340 -5.310503 0.257567" range="0.237500" height="0.593750" />
			<point pos="5.444823 11.688793 -2.769165" range="0.237500" height="0.593750" />
			<point pos="6.300903 -1.902304 2.431213" range="0.237500" height="0.593750" />
			<point pos="5.458129 -5.311205 -2.773133" range="0.237500" height="0.593750" />
			<point pos="-6.651124 -6.160862 2.232970" range="0.239197" height="0.597992" />
			<point pos="3.507202 -2.611300 2.385559" range="0.239563" height="0.598908" />
			<point pos="-5.896118 0.639141 -2.554138" range="0.247864" height="0.619660" />
			<point pos="6.724854 14.239140 2.354797" range="0.248657" height="0.621643" />
			<point pos="-1.345218 7.590462 5.693358" range="0.250732" height="0.626830" />
			<point pos="3.575073 -6.009523 -3.307434" range="0.261353" height="0.653382" />
			<point pos="-4.346923 0.639141 -6.130738" range="0.270508" height="0.676270" />
			<point pos="1.834352 14.654881 9.942932" range="0.271240" height="0.678100" />
			<point pos="0.344116 -5.833162 -9.150085" range="0.271875" height="0.679688" />
			<point pos="4.864624 -6.160862 -2.663025" range="0.276367" height="0.690917" />
			<point pos="-2.766356 7.439140 3.973145" range="0.279175" height="0.697938" />
			<point pos="4.869507 10.839138 -2.592896" range="0.281250" height="0.703125" />
			<point pos="3.509766 -2.609621 2.952820" range="0.285767" height="0.714417" />
			<point pos="-1.645386 14.734657 9.872865" range="0.288384" height="0.720960" />
			<point pos="6.624389 10.839138 -3.102967" range="0.293701" height="0.734252" />
			<point pos="-2.087646 -6.160862 3.547424" range="0.298828" height="0.747070" />
			<point pos="7.543946 -2.760860 6.844848" range="0.301086" height="0.752715" />
			<point pos="-7.531010 7.439140 6.845456" range="0.301697" height="0.754242" />
			<point pos="-5.371216 8.148804 -1.553041" range="0.306250" height="0.765625" />
			<point pos="2.706177 10.839138 -4.009461" range="0.306763" height="0.708954" />
			<point pos="-6.656617 7.439140 2.303832" range="0.310059" height="0.775148" />
			<point pos="2.455689 -6.160862 -10.732239" range="0.317749" height="0.180153" />
			<point pos="-2.805299 -6.160862 5.683288" range="0.318115" height="0.795287" />
			<point pos="2.733154 10.839138 -2.627991" range="0.321716" height="0.804290" />
			<point pos="7.608154 -6.160862 -7.179017" range="0.322754" height="0.806885" />
			<point pos="6.647461 -2.760860 6.594847" range="0.326050" height="0.815125" />
			<point pos="6.567505 -6.160862 -10.217528" range="0.331421" height="0.828552" />
			<point pos="-7.613281 0.639141 -7.188843" range="0.332581" height="0.831453" />
			<point pos="2.800050 -2.760860 6.532530" range="0.334473" height="0.836183" />
			<point pos="-4.609497 14.928314 -2.690857" range="0.340625" height="0.851563" />
			<point pos="-3.217896 8.125748 8.864989" range="0.340625" height="0.851563" />
			<point pos="-4.419434 -6.160862 1.524720" range="0.342896" height="0.857240" />
			<point pos="-0.903442 14.239140 -4.237121" range="0.342896" height="0.857240" />
			<point pos="6.625854 -2.760860 3.163696" range="0.347656" height="0.869140" />
			<point pos="4.423462 -2.760860 3.343384" range="0.349976" height="0.874940" />
			<point pos="2.702515 -2.760860 3.649840" range="0.353882" height="0.884705" />
			<point pos="4.427369 14.239140 3.423400" range="0.353882" height="0.884705" />
			<point pos="-5.345581 7.439140 -1.727967" range="0.358765" height="0.587555" />
			<point pos="-0.012818 -2.760860 5.702271" range="0.358887" height="0.897217" />
			<point pos="-4.386110 -6.160862 10.225768" range="0.360840" height="0.902100" />
			<point pos="0.326905 -2.760860 6.555664" range="0.361938" height="0.904845" />
			<point pos="-2.862058 -6.160862 10.182313" range="0.366156" height="0.915390" />
			<point pos="6.520141 -6.160862 -6.877991" range="0.366760" height="0.916900" />
			<point pos="0.265260 -2.760860 10.365541" range="0.373596" height="0.933990" />
			<point pos="-2.867920 -6.160862 4.558532" range="0.381348" height="0.928164" />
			<point pos="-1.626098 0.639141 -10.669434" range="0.381531" height="0.953828" />
			<point pos="3.207155 14.239140 6.577085" range="0.383362" height="0.958405" />
			<point pos="5.516847 -6.160862 -9.881775" range="0.384216" height="0.960540" />
			<point pos="-6.590820 7.439140 9.017396" range="0.385742" height="0.964355" />
			<point pos="-0.087526 14.239140 5.640808" range="0.386597" height="0.966493" />
			<point pos="-0.899170 0.639141 -9.134765" range="0.386841" height="0.967103" />
			<point pos="-4.523071 14.239140 -6.903076" range="0.391846" height="0.979615" />
			<point pos="-5.704223 -6.160862 -1.811707" range="0.394531" height="0.986328" />
			<point pos="-6.456664 0.639141 -6.914490" range="0.403259" height="1.008147" />
			<point pos="5.095583 -2.760860 10.315917" range="0.407043" height="1.017608" />
			<point pos="3.927860 14.239140 10.297667" range="0.408532" height="1.021330" />
			<point pos="3.616211 -5.833162 -10.345643" range="0.409375" height="1.023438" />
			<point pos="-3.156863 -5.833162 7.009337" range="0.409375" height="1.023438" />
			<point pos="-2.897462 7.439140 8.146057" range="0.410278" height="1.025695" />
			<point pos="-6.563719 0.639141 -3.735291" range="0.412842" height="1.032105" />
			<point pos="-4.374756 7.439140 2.412353" range="0.418579" height="1.046448" />
			<point pos="-6.550171 -6.160862 -1.054626" range="0.426392" height="1.065980" />
			<point pos="-6.551270 -6.160862 6.500182" range="0.426758" height="1.066895" />
			<point pos="0.037841 10.839138 -9.791748" range="0.436035" height="1.090088" />
			<point pos="-4.615966 14.239140 -5.962892" range="0.438354" height="1.095885" />
			<point pos="-1.947875 -2.760860 6.647399" range="0.438599" height="1.096498" />
			<point pos="-3.340699 8.090145 9.983093" range="0.443750" height="1.109375" />
			<point pos="0.518433 -5.833162 -9.900756" range="0.443750" height="1.109375" />
			<point pos="-1.385132 14.561039 -9.875976" range="0.443750" height="1.109375" />
			<point pos="5.324463 14.239140 2.452941" range="0.459167" height="1.147918" />
			<point pos="2.505493 -6.160862 -3.852539" range="0.463684" height="0.862501" />
			<point pos="3.028566 -2.760860 10.258055" range="0.465027" height="1.162567" />
			<point pos="1.737061 -19.760811 1.297729" range="0.468750" height="1.171875" />
			<point pos="-6.505858 0.639141 -5.381774" range="0.470703" height="1.176758" />
			<point pos="2.876466 14.239140 10.251526" range="0.471436" height="1.178590" />
			<point pos="0.301392 14.239140 10.145141" range="0.475098" height="1.187745" />
			<point pos="-4.468874 7.439140 10.169617" range="0.483765" height="1.209413" />
			<point pos="-3.604614 0.639141 -10.471864" range="0.488037" height="1.220093" />
			<point pos="-6.161742 14.239140 -3.738160" range="0.489685" height="1.224213" />
			<point pos="6.437743 10.839138 -9.226257" range="0.517456" height="1.293640" />
			<point pos="-3.016847 -6.160862 8.615602" range="0.529663" height="1.324158" />
			<point pos="4.491212 14.239140 9.531982" range="0.542069" height="1.355173" />
			<point pos="6.431152 -6.160862 -5.392334" range="0.542358" height="1.355895" />
			<point pos="3.306763 14.239140 2.545592" range="0.551819" height="1.379548" />
			<point pos="-1.764648 0.639141 -5.844604" range="0.554382" height="1.385955" />
			<point pos="6.385621 -6.160862 -3.377320" range="0.568054" height="1.420135" />
			<point pos="3.802004 -2.760860 7.386718" range="0.570190" height="1.425475" />
			<point pos="4.390993 14.239140 6.773986" range="0.580261" height="1.450652" />
			<point pos="-1.795534 14.239140 6.965637" range="0.590942" height="1.477355" />
			<point pos="4.850098 10.839138 -10.451841" range="0.598022" height="1.495055" />
			<point pos="-0.948613 -2.760860 9.110961" range="0.637085" height="1.592713" />
			<point pos="1.479858 10.839138 -10.401550" range="0.648315" height="1.620788" />
			<point pos="-6.304201 -6.160862 9.371885" range="0.672363" height="1.680907" />
			<point pos="6.300661 -2.760860 9.153014" range="0.672852" height="1.682130" />
			<point pos="-1.406005 14.239140 -7.191163" range="0.679932" height="1.699830" />
			<point pos="2.247925 10.839138 -7.197021" range="0.685791" height="1.714478" />
			<point pos="2.587525 -6.160862 -7.337036" range="0.825806" height="2.064515" />
			<point pos="-1.546021 -6.160862 5.211243" range="0.840454" height="2.080153" />
			<point pos="-5.975829 14.239140 -5.504273" range="0.896973" height="2.080154" />
			<point pos="-5.980224 14.239140 -8.169862" range="0.948731" height="2.080154" />
		</container>
		<container name="SniperPost" lootmax="2" >
			<category name="weapons" />
			<usage name="Hunting"/>
			<point pos="-1.836304 21.903385 3.682861" range="0.237500" height="0.593750" />
			<point pos="-1.862549 21.903385 -3.737854" range="0.237500" height="0.593750" />
			<point pos="3.323974 21.903385 -7.820801" range="0.237500" height="0.593750" />
			<point pos="3.434694 21.903385 7.526611" range="0.271875" height="0.679688" />
			<point pos="1.350830 21.229137 -1.523499" range="0.575012" height="1.437530" />
			<point pos="1.457520 21.229137 0.995178" range="0.742920" height="1.857300" />
			<point pos="-3.012207 21.229137 -1.895691" range="1.199951" height="2.000000" />
			<point pos="-3.310425 21.229137 1.877197" range="1.199951" height="2.000000" />
			<point pos="5.182861 21.229137 -6.550293" range="1.199951" height="2.000000" />
			<point pos="5.264040 21.229137 6.691404" range="1.199951" height="2.000000" />
		</container>
	</group>
```
