All about installing and configuring Namalsk (hardcore)

# The installation (server side)

[Discord](https://discord.gg/nn3fC4e4) und [Github](https://github.com/SumrakDZN/Namalsk-Server).

[Scalespeeder's installation instructions on Youtube](https://www.youtube.com/watch?v=rQPSYukiS9A&ab_channel=ScalespeederGaming).

## Mission files

Download the latest mission files from [Github](https://github.com/SumrakDZN/Namalsk-Server)

Coose between regular and harcore (no base building, no cars - see below my advice about how to enable it)

### serverDZ.cfg
```
...
serverTimeAcceleration=6;
serverNightTimeAcceleration=2;
...
// the mission
class Missions
{
    class DayZ
    {
        template="hardcore.namalsk";
    };
};
...
```
### My init.c
```c
void main()
{
	CreateHive();
	GetHive().InitOffline();

	int year, month, day, hour, minute;
	GetGame().GetWorld().GetDate( year, month, day, hour, minute );

	if ( month < 12 )
	{
		year = 2011;
		month = 12;
		day = 21;	<!-- shortest day, can be set to 1 -->
		GetGame().GetWorld().SetDate( year, month, day, hour, minute );
	}
};

class CustomMission: MissionServer
{
	override void OnInit()
	{
		super.OnInit();

		if ( m_EventManagerServer )
		{
			m_EventManagerServer.OnInitServer( true, 550, 1000, 2 );
			m_EventManagerServer.RegisterEvent( Aurora, 0.85 );
			m_EventManagerServer.RegisterEvent( Blizzard, 0.5 );
			m_EventManagerServer.RegisterEvent( ExtremeCold, 0.4 );
			m_EventManagerServer.RegisterEvent( Snowfall, 0.7 );
			m_EventManagerServer.RegisterEvent( EVRStorm, 0.6 );
			m_EventManagerServer.RegisterEvent( HeavyFog, 0.6 );
		}
	}

	void SetRandomHealth(EntityAI itemEnt)
	{
		if (itemEnt)
		{
			float rndHlt = Math.RandomFloat( 0.50, 0.85 );
			itemEnt.SetHealth01( "", "", rndHlt );
		}
	}

	override void StartingEquipSetup(PlayerBase player, bool clothesChosen)
	{
		player.RemoveAllItems();

		player.GetInventory().CreateInInventory("BeanieHat_Grey_Dovecote");
		player.GetInventory().CreateInInventory("Hoodie_Dovecote");
		player.GetInventory().CreateInInventory("Jeans_Grey_Dovecote");
		player.GetInventory().CreateInInventory("Sneakers_White_Dovecote");
		player.GetInventory().CreateInInventory("ImpCourierBag_Dovecote");
		player.GetInventory().CreateInInventory("Heatpack");

		ItemBase knife = player.GetInventory().CreateInInventory("Stoneknife");
		ItemBase rags = player.GetInventory().CreateInInventory("Rag");
		ItemBase watch = player.GetInventory().CreateInInventory("dzn_tool_watch2");

		player.SetQuickBarEntityShortcut(rags, 0, true);
		player.SetQuickBarEntityShortcut(knife, 1, true);
		player.SetQuickBarEntityShortcut(watch, 2, true);

		ItemBase pda = player.GetInventory().CreateInInventory("ItemPDA");
		pda.GetInventory().CreateAttachment("Battery9V");

		player.SetQuickBarEntityShortcut(knife, 0, true);
		player.SetQuickBarEntityShortcut(rags, 1, true);
		player.SetQuickBarEntityShortcut(pda, 2, true);
		player.SetQuickBarEntityShortcut(watch, 3, true);

		player.GetStatWater().Set( 900 );
		player.GetStatEnergy().Set( 1100 );
	}
};

Mission CreateCustomMission(string path)
{
	return new CustomMission();
};

```

### spawntime
login: 5 sec
logout: 15 ces

### anything else?

## Increasing the EVR storms etc.

```
init.c
```
![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/e5e687aa-0236-4fe7-a6f1-3c5fa57205c0)
(Original configuration)

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/904d9dc3-1e5e-494b-8495-e3b8e971e6e9)
(my customization)

## Workshops required


## Hardcore with base building

I added the following required typpes from Chernarus to Namalsk hardcore types.xml:
```xml

```

## Add (dynamic) vehicle spawn to Namalsk hardcore

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/161c51f4-08b6-4f1a-af5b-97b12a5471d7)

### Adding vehicle parts to the types.xml

```xml
	<!-- GENERAL VEHICLE PARTS -->
	<type name="CanisterGasoline">
		<nominal>25</nominal>
		<min>22</min>
		<lifetime>5400</lifetime>
		<restock>0</restock>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name="tools" />
		<tag name="civilian" />
		<tag name="industrial" />
	</type>
	<type name="SparkPlug">
		<nominal>60</nominal>
		<lifetime>14400</lifetime>
		<restock>0</restock>
		<min>40</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name="tools"/>
		<tag name="shelves"/>
		<usage name="Industrial"/>
	</type>
	<type name="CarBattery">
		<nominal>60</nominal>
		<lifetime>28800</lifetime>
		<restock>360</restock>
		<min>40</min>
		<quantmin>20</quantmin>
		<quantmax>100</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name="tools"/>
		<usage name="Industrial"/>
	</type>
	<type name="CarRadiator">
		<nominal>60</nominal>
		<lifetime>28800</lifetime>
		<restock>0</restock>
		<min>40</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name="tools"/>
		<tag name="floor"/>
		<usage name="Industrial"/>
	</type>
   <type name="HeadlightH7">
		<nominal>0</nominal>
		<lifetime>14400</lifetime>
		<restock>0</restock>
		<min>0</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
		<category name="tools"/>
	</type>
	<type name="HeadlightH7_Box">
		<nominal>60</nominal>
		<lifetime>14400</lifetime>
		<restock>0</restock>
		<min>40</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
		<category name="tools"/>
		<tag name="shelves"/>
		<usage name="Industrial"/>
	</type>
```

# Tier zones on Namals (w/o Tier 7 and the planet Lathina)

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/a30922de-5c0d-4fe4-9003-34dd36e96296)

# Namalsk unique items

![namalsk](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/0a767766-f5dc-4b4f-9975-d96465c8c1f4)

Source: https://cdn.discordapp.com/attachments/785222119889698837/1154190852839714836/namalsk.png

# Trader on Tara isle 

The basis of my trader is the data created by [Krylor](https://steamcommunity.com/sharedfiles/filedetails/?id=2349107969)Krylor, which I have imported to DayZEditor and modified it a bit:

1. I deleted some of the vanilla objects using the DayZEditor, like:
```
	Land_Shed_W6
	Land_Workshop4
	Land_Workshop2
	Land_Shed_Closed
	land_seb_bouda_plech
	land_misc_barel_fire_2
```
2. I saved the file as .dze to load it via the DayZEditor Loader.

3a. I added a few objects (broken trees, [Forever_Lights_and_Campofires by Helkhiana](https://steamcommunity.com/sharedfiles/filedetails/?id=1890912719)

3b. And deleted (CTRL-G) these line from the mapgrouppos.xml to avoid loot spawning in (without the buildings/objects):
```xml
	<group name="Land_Workshop4" pos="7265.928711 239.712799 7032.719238" rpy="0.025076 0.012405 -26.322222" a="116.322212" />
	<group name="Land_Workshop2" pos="7259.395996 239.348907 7022.539551" rpy="-0.013943 0.024255 -119.892105" a="-150.107880" />
	<group name="Land_Shed_W6" pos="7279.131836 240.109543 7040.708496" rpy="-0.000000 0.000000 154.537323" a="-64.537331" />
	<group name="Land_Shed_Closed" pos="7272.294434 244.105789 7061.159668" rpy="-0.000000 0.000000 154.105789" a="-64.105797" />
	<group name="Land_Sawmill_Illuminanttower" pos="7269.695313 248.797791 7074.691406" rpy="-0.000000 0.000000 -25.295294" a="115.295296" />
```
4. Load the mod [DayZ Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135) on your server. On the first run this mod will generated a folder called `EditorFiles` in your servers mission folder `mpmissions/hardcore.namalsk/EditorFiles`

![image](https://user-images.githubusercontent.com/1233021/218260443-5456dfa8-52f9-47db-bda7-a23ad3293a31.png)

5. I removed the (one) Zombie spawn point from zombie_territories.xml. Read more about that in that [chapter](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/How-to-build-a-Trader#an-example)

5. Stop the server.

6. Drag the .dze files from the DayZ Editor working directory on your client and drop it in that new folder `EditorFiles` on your server.

![image](https://user-images.githubusercontent.com/1233021/218260458-1d11da6d-a2d7-4e54-9fc9-3d1cd021c4de.png)

7. Spawning Loot: Add this line of code to the end if your `init.c` main function to export loot to your storage_1 folder `EditorLoaderModule.ExportLootData = true;`

8. Run the server!

## Work in progress: The trader configuration
The configuration of [`Dr_J0nes workshop Trader`](https://steamcommunity.com/sharedfiles/filedetails/?id=1590841260) is still work in progress.

# Custom locations on Namalsk
## Medical Tents, city of Vorkuta
There are no medical facilities on Namalsk, except the one hospital on Tara isle. So, I set up some medical tents and showers in the city of Vorkuta, and in both military camps.

In order for these a) to appear/spawn in, and b) for loot to spawn in, various configurations must be made.
### Medical_Tents.json
The following file has been created using the `DayZ Editor` by exporting the data to Object Spawner (*.json):
```json
{
	"Objects": [
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [7315.06982421875,45.470001220703128,10558.0],
				"ypr": [-88.49999237060547,0.3999998867511749,0.3999998867511749]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [7347.7998046875,45.220001220703128,10547.400390625],
				"ypr": [0.0,-0.09999997168779373,0.20000000298023225]},
			{
				"name": "Land_Medical_Tent_Shower",
				"pos": [5184.8798828125,75.41999816894531,8956.759765625],
				"ypr": [-149.4010009765625,0.5999997854232788,-1.5]},
			{
				"name": "Land_Medical_Tent_Shower",
				"pos": [5169.10986328125,75.5999984741211,8927.6103515625],
				"ypr": [-8.999716758728028,0.7999997735023499,0.2999998927116394]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [4970.5,48.21969985961914,8085.5],
				"ypr": [-135.67599487304688,0.0,0.0]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [5001.2099609375,48.29999923706055,8085.18994140625],
				"ypr": [0.0,0.0,0.0]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [6793.47998046875,15.024999618530274,11279.2998046875],
				"ypr": [26.999794006347658,-0.0756400004029274,0.09135999530553818]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [6789.31005859375,15.0,11270.900390625],
				"ypr": [26.99989128112793,0.13323193788528443,0.2102310061454773]},
			{
				"name": "Land_Medical_Tent_Big",
				"pos": [6770.259765625,15.079999923706055,11291.099609375],
				"ypr": [-152.99993896484376,0.0,0.0]},
			{
				"name": "Land_Medical_Tent_Shower",
				"pos": [6763.81982421875,16.649999618530275,11283.7001953125],
				"ypr": [26.99989128112793,-0.13174398243427277,0.2330099493265152]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6764.759765625,15.861100196838379,11295.400390625],
				"ypr": [116.99899291992188,0.0,0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6762.22021484375,15.899999618530274,11290.5],
				"ypr": [117.0,0.0,0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6757.1201171875,15.961099624633789,11281.400390625],
				"ypr": [117.0,0.0,0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6758.419921875,15.961099624633789,11276.0],
				"ypr": [45.0,0.0,0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6778.240234375,16.061067581176759,11294.7734375],
				"ypr": [134.99990844726563,0.0,-0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6782.740234375,15.783100128173829,11266.2998046875],
				"ypr": [-35.999996185302737,0.0,0.0]},
			{
				"name": "Static_Misc_Barbedwire",
				"pos": [6793.240234375,15.961099624633789,11287.5],
				"ypr": [98.99989318847656,0.0,0.0]},
			{
				"name": "Static_Misc_ConcreteBlock2",
				"pos": [6778.7158203125,15.249144554138184,11271.5439453125],
				"ypr": [35.99998474121094,-0.0,-0.0]},
			{
				"name": "Static_Misc_ConcreteBlock2_Damaged",
				"pos": [6776.68603515625,15.214479446411133,11273.47265625],
				"ypr": [27.0,-0.0,-0.0]},
			{
				"name": "Static_Hanged_doctor",
				"pos": [6780.56005859375,19.810300827026368,11290.2001953125],
				"ypr": [0.0,0.0,0.0]},
			{
				"name": "Static_chair_broken",
				"pos": [6780.53515625,15.100000381469727,11290.7841796875],
				"ypr": [0.0,0.0,0.0]}
	]
}
```
### cfggameplay.json
The file **Medical_Tents.json** will be used in the **cfggameplay.json** file. That allows spawning objects.
Just add the path and filename in the `objectSpawnersArr`:
```
"WorldsData":
	{
		"lightingConfig": 222,
		"objectSpawnersArr": ["custom_spawn/Medical_Tents.json"],
	...
```
### mapgrouppos.xml
To allow items to spawn in at the new locations/inside the new objects, the coordinates have to be added to the **mapgrouppos.xml**.
This data can be generated with the `DayZ Editor` by using the export function "to MapGroupPos (*.xml)".
```xml
...
	<group name="Land_Medical_Tent_Big" pos="7315.069824 45.470001 10558.000000" rpy="0.400000 0.400000 -88.499992" a="178.5"/>
	<group name="Land_Medical_Tent_Big" pos="7347.799805 45.220001 10547.400391" rpy="0.200000 -0.100000 0.000000" a="90"/>
	<group name="Land_Medical_Tent_Shower" pos="5184.879883 75.419998 8956.759766" rpy="-1.500000 0.600000 -149.401001" a="-120.599"/>
	<group name="Land_Medical_Tent_Shower" pos="5169.109863 75.599998 8927.610352" rpy="0.300000 0.800000 -8.999717" a="98.9997"/>
	<group name="Land_Medical_Tent_Big" pos="4970.500000 48.219700 8085.500000" rpy="0.000000 0.000000 -135.675995" a="-134.324"/>
	<group name="Land_Medical_Tent_Big" pos="5001.209961 48.299999 8085.189941" rpy="0.000000 0.000000 0.000000" a="90"/>
	<group name="Land_Medical_Tent_Big" pos="6793.479980 15.025000 11279.299805" rpy="0.091360 -0.075640 26.999794" a="63.0002"/>
	<group name="Land_Medical_Tent_Big" pos="6789.310059 15.000000 11270.900391" rpy="0.210231 0.133232 26.999893" a="63.0001"/>
	<group name="Land_Medical_Tent_Big" pos="6770.259766 15.080000 11291.099609" rpy="0.000000 0.000000 -152.999954" a="-117"/>
	<group name="Land_Medical_Tent_Shower" pos="6763.819824 16.650000 11283.700195" rpy="0.233010 -0.131744 26.999893" a="63.0001"/>
...
```
### mapgroupproto.xml
The last action to take is adding the relative spawnpoints for each new object. These are the point for loot to spawn in.
If the used objects are currently not part of the map (like Namalsk), you simply have to copy/paste the data from the Chernarus or Livonia file.
Remember, that Namalsk uses different category names than Chernarus or Livonia.
```xml
	<group name="Land_Medical_Tent_Shower" lootmax="4">			<!-- lootmax controls the number of items -->
		<usage name="Medic" />
		<container name="lootFloor" >
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<category name="weapons" />				<!-- delete that line, if you do not want weapons to spawn in -->
			<category name="explosives" />				<!-- delete that line, if you do not want explosives to spawn in -->
			<tag name="medic_tent" />				<!-- THAT IS THE REFERENCE TO THE MEDICAL TENT -->
			<tag name="shelves" />					<!-- shelves does not exist on Namalsk! -->
			<point pos="0.895633 -1.529320 -1.835329" range="0.168750" height="0.421875" />
			<point pos="1.277878 -1.514824 -0.455658" range="0.100000" height="0.250000" />
			<point pos="0.775118 -1.529320 0.380147" range="0.306250" height="0.765625" />
			<point pos="0.337254 -1.529320 -2.234220" range="0.395020" height="0.132553" />
			<point pos="0.449405 -1.529320 2.401438" range="0.506836" height="1.267090" />
			<point pos="1.533569 -1.503838 2.144874" range="0.100000" height="0.250000" />
		</container>
	</group>
	<group name="Land_Medical_Tent_Big" lootmax="8">			<!-- lootmax controls the number of items -->
		<usage name="Medic" />
		<container name="lootFloor">
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<tag name="medic_tent" />
			<point pos="0.878961 0.008423 2.423510" range="1.052892" height="2.000015" />
			<point pos="-2.109011 0.006996 2.902564" range="1.064976" height="2.000008" />
			<point pos="2.306444 0.034348 -4.022240" range="0.588774" height="1.887747" />
			<point pos="-2.594043 0.007942 -1.565960" range="0.704102" height="1.760254" />
			<point pos="1.771812 0.020363 0.493978" range="0.725098" height="1.812744" />
			<point pos="1.503654 0.018127 -1.789303" range="1.130121" height="2.000000" />
		</container>
		<container name="lootshelves" lootmax="6">			<!-- lootmax controls the number of items -->
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<category name="books" />
			<tag name="shelves" />					<!-- shelves does not exist on Namalsk! -->
			<tag name="medic_tent" />
			<point pos="1.910018 0.722397 3.717247" range="0.237500" height="0.593750" />
			<point pos="2.943820 1.016510 4.603766" range="0.237500" height="0.593750" />
			<point pos="2.450612 1.016510 4.175817" range="0.271875" height="0.679688" />
			<point pos="-0.903013 1.016510 1.451418" range="0.203125" height="0.507813" />
			<point pos="-2.385782 0.722397 1.227147" range="0.203125" height="0.507813" />
			<point pos="0.345196 0.482315 -4.685581" range="0.134375" height="0.264999" />
			<point pos="-0.469727 0.860893 -4.790687" range="0.134375" height="0.264999" />
			<point pos="-1.374149 0.862373 -4.644001" range="0.134375" height="0.265007" />
			<point pos="-1.399362 0.107498 -4.634909" range="0.134375" height="0.260010" />
			<point pos="-0.943328 1.240356 -4.663788" range="0.100000" height="0.250000" />
			<point pos="-0.874001 1.016510 -2.567032" range="0.203125" height="0.507813" />
			<point pos="2.658795 0.862427 -4.660295" range="0.134375" height="0.265007" />
			<point pos="2.694934 0.107246 -4.627802" range="0.134375" height="0.260002" />
			<point pos="2.347996 1.016510 -2.831473" range="0.271875" height="0.679688" />
			<point pos="2.918595 1.016510 -1.072354" range="0.203125" height="0.507813" />
			<point pos="2.933502 1.016510 -1.672846" range="0.203125" height="0.507813" />
			<point pos="2.480503 0.722397 -0.527704" range="0.203125" height="0.507813" />
			<point pos="-2.411317 0.722397 -2.843950" range="0.203125" height="0.507813" />
			<point pos="-1.631707 0.722397 -2.817230" range="0.203125" height="0.507813" />
			<point pos="-2.040739 1.028168 0.220865" range="0.203125" height="0.507782" />
			<point pos="-1.474229 0.722397 1.206495" range="0.100000" height="0.250000" />
		</container>
		<container name="lootweapons" lootmax="2">
			<category name="weapons" />				<!-- delete that line, if you do not want weapons to spawn in -->
			<category name="explosives" />				<!-- delete that line, if you do not want explosives to spawn in -->
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<category name="books" />
			<tag name="shelves" />					<!-- shelves does not exist on Namalsk! -->
			<tag name="medic_tent" />
			<point pos="-1.171777 1.016510 1.977780" range="0.237500" height="0.593750" />
			<point pos="-0.992395 0.480705 -4.598229" range="0.100000" height="0.250000" />
			<point pos="0.726908 0.860680 -4.633949" range="0.100000" height="0.250000" />
			<point pos="0.332947 1.242317 -4.713015" range="0.100000" height="0.250000" />
			<point pos="-0.143931 0.106758 -4.771693" range="0.134375" height="0.260002" />
			<point pos="-0.927929 1.016510 -3.103087" range="0.168750" height="0.421875" />
			<point pos="-0.696853 0.007942 -1.023209" range="1.199951" height="2.000000" />
			<point pos="3.077715 0.480370 -4.522451" range="0.100000" height="0.250000" />
			<point pos="1.968083 1.016510 -3.261031" range="0.237500" height="0.593750" />
			<point pos="1.490574 0.722397 -0.639466" range="0.100000" height="0.250000" />
			<point pos="0.130665 0.007607 -3.332138" range="0.935200" height="2.000000" />
			<point pos="-1.798197 1.030388 0.705568" range="0.134375" height="0.335938" />
		</container>
	</group>
...
```
## Camping Site
1. Subscribe and load the workshop `@BuilderItems` to your server. The camping site uses some of the elements provided by that workshop.

2. Ensure the file **cfggameplay.json** exists in the mpmission folder.

3. Ensure the variable `enableCfgGameplayFile = 1;` is part of your **serverDZ.cfg** file.

4. One new file, and three file extensions are necessary for the custom site:

4.1. Create the `json`-file defining the objects and their locations.

4.2. The **cfggameplay.json**-file must be extended to load that object-file.

4.3. The relative spawn points for loot to spawn in has to be added to the **mapgroupsspos.xml**

4.4. If wanted: Zombie spawn point(s) to be added in the file **zombies_territories.xml**

### Camping_Site2.json - The json-file

1. Call that file **Camping_Site2.json**

2. Store it in the folder `custom_locations`:
```json
{
	"Objects": [
			{
				"name": "StaticObj_Wall_Tin6_2_4",
				"pos": [5783.5078125,35.66862106323242,10223.5908203125],
				"ypr": [-126.00006103515625,0.0,-0.0],
				"scale": 1.0},
			{
				"name": "StaticObj_Wall_Tin6_1_4",
				"pos": [5785.8994140625,35.42119216918945,10220.435546875],
				"ypr": [-126.00006103515625,0.0,-0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5788.546875,35.189632415771487,10216.794921875],
				"ypr": [54.379703521728519,0.0,0.0],
				"scale": 0.9999999403953552},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5787.96533203125,35.15116500854492,10213.375],
				"ypr": [144.80628967285157,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5783.99951171875,35.182682037353519,10210.5693359375],
				"ypr": [144.80628967285157,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5779.9609375,36.106197357177737,10207.640625],
				"ypr": [-36.395233154296878,0.0,0.0],
				"scale": 0.9999964237213135},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5775.97021484375,36.099998474121097,10204.7001953125],
				"ypr": [-35.53189468383789,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5771.85986328125,36.189998626708987,10201.7001953125],
				"ypr": [-34.077293395996097,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5768.08984375,36.33829879760742,10202.099609375],
				"ypr": [46.841400146484378,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_vilvar2_4_2",
				"pos": [5778.65087890625,35.17509841918945,10230.029296875],
				"ypr": [-126.02698516845703,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_Wall_Tin6_2_4",
				"pos": [5776.35009765625,35.5673942565918,10233.3154296875],
				"ypr": [-125.51763153076172,-0.0,-0.0],
				"scale": 0.9999984502792358},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5762.3291015625,35.1409797668457,10231.1865234375],
				"ypr": [130.01930236816407,0.0,0.0],
				"scale": 0.9999988675117493},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5764.8544921875,35.15266799926758,10234.1923828125],
				"ypr": [130.01930236816407,0.0,0.0],
				"scale": 0.9999988079071045},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5767.4091796875,35.143741607666019,10237.25],
				"ypr": [130.01930236816407,0.0,0.0],
				"scale": 0.9999988079071045},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5759.72412109375,35.14467239379883,10228.15625],
				"ypr": [130.01930236816407,0.0,0.0],
				"scale": 0.9999988079071045},
			{
				"name": "StaticObj_Wall_Tin6_1_4",
				"pos": [5773.92431640625,35.48499298095703,10236.5654296875],
				"ypr": [-126.40503692626953,0.0,-0.0],
				"scale": 0.9999967217445374},
			{
				"name": "bldr_wall_vilvar2_4_2",
				"pos": [5770.6962890625,35.1253662109375,10238.44921875],
				"ypr": [-172.9547576904297,0.0,0.0],
				"scale": 0.9999988079071045},
			{
				"name": "bldr_Wall_Tin6_2_4",
				"pos": [5757.0400390625,35.61360168457031,10225.2001953125],
				"ypr": [136.5229949951172,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5764.87158203125,36.3234748840332,10205.8955078125],
				"ypr": [53.27960205078125,0.0,0.0],
				"scale": 0.9999947547912598},
			{
				"name": "bldr_wall_fen1_5",
				"pos": [5757.2998046875,35.040000915527347,10216.099609375],
				"ypr": [49.045501708984378,0.0,0.0],
				"scale": 0.9999999403953552},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5754.1923828125,35.16634750366211,10219.333984375],
				"ypr": [44.178680419921878,0.0,0.0],
				"scale": 0.9999969005584717},
			{
				"name": "bldr_wall_tin_4_2",
				"pos": [5754.07763671875,35.18032455444336,10222.3564453125],
				"ypr": [130.01930236816407,0.0,0.0],
				"scale": 0.9999988079071045},
			{
				"name": "StaticObj_Wall_Fen4_Pole",
				"pos": [5755.66015625,34.849998474121097,10218.0],
				"ypr": [0.0,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_prop_Barrel_Yellow",
				"pos": [5758.5498046875,36.02000045776367,10214.0],
				"ypr": [0.0,-6.999999046325684,-1.5],
				"scale": 1.0},
			{
				"name": "bldr_prop_BarrelHoles_Red",
				"pos": [5762.31982421875,36.637001037597659,10208.099609375],
				"ypr": [0.0,0.0,0.0],
				"scale": 1.0},
			{
				"name": "Land_Misc_Well_Pump_Blue",
				"pos": [5771.5,35.702945709228519,10217.7998046875],
				"ypr": [0.0,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_prop_Barrel_Yellow",
				"pos": [5763.2099609375,36.7515983581543,10208.099609375],
				"ypr": [135.0,0.0,0.0],
				"scale": 1.0},
			{
				"name": "bldr_prop_BarrelHoles_Yellow",
				"pos": [5762.7490234375,35.318115234375,10208.7900390625],
				"ypr": [53.999996185302737,0.0,0.0],
				"scale": 0.9999999403953552},
			{
				"name": "BarrelHoles_Blue",
				"pos": [5759.2001953125,36.099998474121097,10213.599609375],
				"ypr": [0.0,-5.699999809265137,0.09999996423721314],
				"scale": 1.0},
			{
				"name": "bldr_Misc_WoodenCrate_5x",
				"pos": [5769.890625,37.42432403564453,10201.5400390625],
				"ypr": [53.99998474121094,-0.0,-0.0],
				"scale": 1.0},
			{
				"name": "bldr_Misc_WoodenCrate_3x",
				"pos": [5768.84423828125,37.30574035644531,10203.134765625],
				"ypr": [-20.556045532226564,-0.0,-0.0],
				"scale": 1.0},
			{
				"name": "StaticObj_Garbage_Pile5",
				"pos": [5777.62939453125,35.114227294921878,10239.1416015625],
				"ypr": [-7.641700744628906,-0.0,-0.0],
				"scale": 0.9999990463256836},
			{
				"name": "Land_Wreck_Uaz_DE",
				"pos": [5770.47216796875,35.6115608215332,10237.189453125],
				"ypr": [-82.05207824707031,0.0,0.0],
				"scale": 0.9999979734420776},
			{
				"name": "bldr_misc_drainage",
				"pos": [5774.564453125,35.88395690917969,10212.0283203125],
				"ypr": [0.0,-0.0,-0.0],
				"scale": 0.9999992847442627},
			{
				"name": "bldr_misc_pallets3",
				"pos": [5762.05126953125,37.607723236083987,10206.404296875],
				"ypr": [53.999969482421878,-0.0,-0.0],
				"scale": 0.9999992251396179},
			{
				"name": "bldr_misc_tirepile",
				"pos": [5766.90185546875,40.958595275878909,10204.60546875],
				"ypr": [8.999993324279786,-0.0,-0.0],
				"scale": 0.9999992847442627},
			{
				"name": "land_ala_warehouse_small",
				"pos": [5770.25390625,36.934600830078128,10229.31640625],
				"ypr": [-36.999332427978519,0.0,0.0],
				"scale": 0.9999983310699463},
			{
				"name": "land_misc_barel_fire_3",
				"pos": [5769.47802734375,35.2464599609375,10227.6494140625],
				"ypr": [0.0,-0.0,-0.0],
				"scale": 0.9999992847442627},
			{
				"name": "Land_Slum_House3",
				"pos": [5769.14013671875,37.963924407958987,10208.900390625],
				"ypr": [53.9998893737793,0.0,0.0],
				"scale": 1.0},
			{
				"name": "land_camp_house_winter",
				"pos": [5779.89990234375,37.234222412109378,10217.0],
				"ypr": [139.220947265625,0.0,0.0],
				"scale": 0.9999998807907105},
			{
				"name": "Land_Wall_FenForest_Gate",
				"pos": [5780.30615234375,35.66441345214844,10227.84765625],
				"ypr": [53.999969482421878,-0.0,-0.0],
				"scale": 0.9999996423721314},
			{
				"name": "StaticObj_Wall_FenForest_5_D",
				"pos": [5781.83740234375,35.620609283447269,10224.9541015625],
				"ypr": [-125.99992370605469,0.0,-0.0],
				"scale": 0.9999995827674866},
			{
				"name": "land_camp_house_winter",
				"pos": [5764.16015625,37.900001525878909,10220.099609375],
				"ypr": [-48.20259475708008,0.0,0.0],
				"scale": 0.9999814033508301
		}
	]
}
```
### cfggameplay.json - launch the json-file
Add the location and filename of the object file (`json`) to the **cfggameplay.xml**:
```xml
		"objectSpawnersArr": ["custom_locations/Camping_Site2.json"],
```
### mapgroupsspos.xml - loot to spawn in
Add the following snipet to your **mapgrouppos.xml**-file:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<map>
	<group name="StaticObj_Wall_Tin6_2_4" pos="5783.507813 35.668621 10223.590820" rpy="-0.000000 0.000000 -126.000061" a="-144"/>
	<group name="StaticObj_Wall_Tin6_1_4" pos="5785.899414 35.421192 10220.435547" rpy="-0.000000 0.000000 -126.000061" a="-144"/>
	<group name="bldr_wall_fen1_5" pos="5788.546875 35.189632 10216.794922" rpy="0.000000 0.000000 54.379704" a="35.6203"/>
	<group name="bldr_wall_fen1_5" pos="5787.965332 35.151165 10213.375000" rpy="0.000000 0.000000 144.806290" a="-54.8063"/>
	<group name="bldr_wall_fen1_5" pos="5783.999512 35.182682 10210.569336" rpy="0.000000 0.000000 144.806290" a="-54.8063"/>
	<group name="bldr_wall_fen1_5" pos="5779.960938 36.106197 10207.640625" rpy="0.000000 0.000000 -36.395233" a="126.395"/>
	<group name="bldr_wall_fen1_5" pos="5775.970215 36.099998 10204.700195" rpy="0.000000 0.000000 -35.531895" a="125.532"/>
	<group name="bldr_wall_fen1_5" pos="5771.859863 36.189999 10201.700195" rpy="0.000000 0.000000 -34.077293" a="124.077"/>
	<group name="bldr_wall_fen1_5" pos="5768.089844 36.338299 10202.099609" rpy="0.000000 0.000000 46.841400" a="43.1586"/>
	<group name="bldr_wall_vilvar2_4_2" pos="5778.650879 35.175098 10230.029297" rpy="0.000000 0.000000 -126.026985" a="-143.973"/>
	<group name="bldr_Wall_Tin6_2_4" pos="5776.350098 35.567394 10233.315430" rpy="-0.000000 -0.000000 -125.517632" a="-144.482"/>
	<group name="bldr_wall_tin_4_2" pos="5762.329102 35.140980 10231.186523" rpy="0.000000 0.000000 130.019302" a="-40.0193"/>
	<group name="bldr_wall_tin_4_2" pos="5764.854492 35.152668 10234.192383" rpy="0.000000 0.000000 130.019302" a="-40.0193"/>
	<group name="bldr_wall_tin_4_2" pos="5767.409180 35.143742 10237.250000" rpy="0.000000 0.000000 130.019302" a="-40.0193"/>
	<group name="bldr_wall_tin_4_2" pos="5759.724121 35.144672 10228.156250" rpy="0.000000 0.000000 130.019302" a="-40.0193"/>
	<group name="StaticObj_Wall_Tin6_1_4" pos="5773.924316 35.484993 10236.565430" rpy="-0.000000 0.000000 -126.405037" a="-143.595"/>
	<group name="bldr_wall_vilvar2_4_2" pos="5770.696289 35.125366 10238.449219" rpy="0.000000 0.000000 -172.954758" a="-97.0452"/>
	<group name="bldr_Wall_Tin6_2_4" pos="5757.040039 35.613602 10225.200195" rpy="0.000000 0.000000 136.522995" a="-46.523"/>
	<group name="bldr_wall_fen1_5" pos="5764.871582 36.323475 10205.895508" rpy="0.000000 0.000000 53.279602" a="36.7204"/>
	<group name="bldr_wall_fen1_5" pos="5757.299805 35.040001 10216.099609" rpy="0.000000 0.000000 49.045502" a="40.9545"/>
	<group name="bldr_wall_tin_4_2" pos="5754.192383 35.166348 10219.333984" rpy="0.000000 0.000000 44.178680" a="45.8213"/>
	<group name="bldr_wall_tin_4_2" pos="5754.077637 35.180325 10222.356445" rpy="0.000000 0.000000 130.019302" a="-40.0193"/>
	<group name="StaticObj_Wall_Fen4_Pole" pos="5755.660156 34.849998 10218.000000" rpy="0.000000 0.000000 0.000000" a="90"/>
	<group name="bldr_prop_Barrel_Yellow" pos="5758.549805 36.020000 10214.000000" rpy="-1.500000 -6.999999 0.000000" a="90"/>
	<group name="bldr_prop_BarrelHoles_Red" pos="5762.319824 36.637001 10208.099609" rpy="0.000000 0.000000 0.000000" a="90"/>
	<group name="Land_Misc_Well_Pump_Blue" pos="5771.500000 35.702946 10217.799805" rpy="0.000000 0.000000 0.000000" a="90"/>
	<group name="bldr_prop_Barrel_Yellow" pos="5763.209961 36.751598 10208.099609" rpy="0.000000 0.000000 135.000000" a="-45"/>
	<group name="bldr_prop_BarrelHoles_Yellow" pos="5762.749023 35.318115 10208.790039" rpy="0.000000 0.000000 53.999996" a="36"/>
	<group name="bldr_Misc_WoodenCrate_5x" pos="5769.890625 37.424324 10201.540039" rpy="-0.000000 -0.000000 53.999985" a="36"/>
	<group name="bldr_Misc_WoodenCrate_3x" pos="5768.844238 37.305740 10203.134766" rpy="-0.000000 -0.000000 -20.556046" a="110.556"/>
	<group name="StaticObj_Garbage_Pile5" pos="5777.629395 35.114227 10239.141602" rpy="-0.000000 -0.000000 -7.641701" a="97.6417"/>
	<group name="Land_Wreck_Uaz_DE" pos="5770.472168 35.611561 10237.189453" rpy="0.000000 0.000000 -82.052078" a="172.052"/>
	<group name="bldr_misc_drainage" pos="5774.564453 35.883957 10212.028320" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="bldr_misc_pallets3" pos="5762.051270 37.607723 10206.404297" rpy="-0.000000 -0.000000 53.999969" a="36"/>
	<group name="bldr_misc_tirepile" pos="5766.901855 40.958595 10204.605469" rpy="-0.000000 -0.000000 8.999993" a="81"/>
	<group name="land_ala_warehouse_small" pos="5770.253906 36.934601 10229.316406" rpy="0.000000 0.000000 -36.999332" a="126.999"/>
	<group name="land_misc_barel_fire_3" pos="5769.478027 35.246460 10227.649414" rpy="-0.000000 -0.000000 0.000000" a="90"/>
	<group name="Land_Slum_House3" pos="5769.140137 37.963924 10208.900391" rpy="0.000000 0.000000 53.999889" a="36.0001"/>
	<group name="land_camp_house_winter" pos="5779.899902 37.234222 10217.000000" rpy="0.000000 0.000000 139.220947" a="-49.2209"/>
	<group name="Land_Wall_FenForest_Gate" pos="5780.306152 35.664413 10227.847656" rpy="-0.000000 -0.000000 53.999969" a="36"/>
	<group name="StaticObj_Wall_FenForest_5_D" pos="5781.837402 35.620609 10224.954102" rpy="-0.000000 0.000000 -125.999924" a="-144"/>
	<group name="land_camp_house_winter" pos="5764.160156 37.900002 10220.099609" rpy="0.000000 0.000000 -48.202595" a="138.203"/>
</map>
```
### zombies_territories.xml - The new spawnlocation(s) for Zombies
Add the following `xml`-snipet/line to your zombies_territories.xml file located in the folder `mpmissions/hardcore.namalsk/env`:
```xml
		<zone name="InfectedCivil" smin="4" smax="8" dmin="4" dmax="6" x="5774.14" z="10221.3" r="100"/>
```
## Medical items in school, city of Vorkuta
Since there are only a few medical facilities on Namalsk, I think spawning medical elements in the school would be a nice idea. I would prefer it if this were only possible in the school's chemistry room - but, currently, I don't have the knowledge about that. If necessary, this can be implemented using a container; compare the following code snipet:
```xml
...
<!-- mapgroupproto.xml Chernarus -->
	<group name="Land_City_School" lootmax="40">
		<container name="Storage" lootmax="35">
			<category name="tools" />
			<category name="food" />
			<category name="containers" />
			<category name="clothes" />
			<category name="bags" />
			<tag name="civilian" />
...
    <group name="Land_Medical_Tent_Big" 
...
    <group name="Land_Medical_Tent_Shower"
...
```
### container for object 'school'
The coordinates of the one and only school (city of Vorkuta) on Namalsk are configured in **mapgrouppos.xml**. The reference name is `Land_City_School`.
```xml
...
	<group name="Land_City_School" pos="6816.391113 20.800653 11227.292969" rpy="-0.033754 -0.065874 117.130318" a="-27.130329" />
...
```
The file **mapgroupproto.xml** are defined two containers (Namalsk; on Chernarus three containers are defined):
```xml
...
	<group name="Land_City_School" lootmax="40">
		<container name="Storage" lootmax="35">
			<category name="tools" />
			<category name="food" />
			<category name="containers" />
			<category name="clothes" />
			<category name="bags" />
			<tag name="civilian" />
...
		<container name="Weapons" lootmax="5">
			<category name="rifles" />
			<category name="pistols" />
			<category name="weapons" />
			<tag name="civilian" />
...
```
In each container the relative spawn points are defined.
So, it should be possible to create an own container only for the chemical room of the school to spawn in items.
This container should look like:
```xml
		<container name="Storage" lootmax="35">
			<category name="tools" />
			<category name="containers" />
			<category name="clothes" />
			<category name="bags" />
			<tag name="medical" />


		<usage name="Medic" />
		<container name="lootFloor" lootmax="15">
			<category name="tools" />
			<category name="clothes" />
			<tag name=“medical“ />
...
```
For medical items the following values are used in the file **types.xml**:
```xml
		<usage />
		<value />
		<category name="tools" />
		<tag name="medical" />
```


# Adding loot to the existing dry toilets (and a few new ones)

I added a few new dry and camping toilets to Namalsk using the DayZEditor, and the DZEditorLoader to get these objects onto the map.

To get loot spawning at the dry toilets (like on Chernarus) I have just copied/pasted the mapgroupproto-entry from Chernarus with small modifications to the tag names:
```xml
	<group name="Land_Misc_Toilet_Dry" lootmax="1">
		<tag name="civilian" />
		<tag name="farm" />
		<container name="lootshelves" lootmax="1">
			<category name="weapons" />
			<category name="tools" />
			<point pos="0.217285 -0.786583 -0.442139" range="0.287598" height="0.718994" />
			<point pos="0.731445 -0.786583 -0.531250" range="0.157715" height="0.394287" />
			<point pos="0.176758 -0.786583 0.495117" range="0.168750" height="0.421875" />
			<point pos="0.758789 -0.786583 0.352051" range="0.130371" height="0.325928" />
			<point pos="-0.323731 -1.401756 0.502685" range="0.243652" height="0.609131" />
			<point pos="-0.384277 -1.401756 -0.443848" range="0.285889" height="0.714722" />
		</container>
	</group>
```
I found these three dry_toilets on Namalsk, which I added to the mapgroupspos.xml, to:

	6441.56 24.63 10994.5 
	6371.33 24.5324 11000 
	4486.69 16.5455 11017.9 

Add the location of the existing (3?) dry_toilets to the file mapgrouppos.xml:
```xml
	<group name="Land_Misc_Toilet_Dry" pos="6441.560059 24.629999 10994.500000" rpy="0.000000 0.000000 56.308903" a="33.6911"/>
	<group name="Land_Misc_Toilet_Dry" pos="6371.299316 24.495001 11000.005859" rpy="2.000000 1.999998 -59.168594" a="149.169"/>
	<group name="Land_Misc_Toilet_Dry" pos="4486.687500 16.570000 11017.843750" rpy="0.000000 0.000000 10.828899" a="79.1711"/>
```
![image](https://user-images.githubusercontent.com/1233021/218123430-ae4ff87a-9e2d-46f7-833e-d12c7a6b4053.png)

I have added a few more dry_toilets:
```xml
	<group name="Land_Misc_Toilet_Dry" pos="4270.675781 5.797167 4761.210938" rpy="-0.033601 -0.202213 -144.000031" a="-126"/>
	<group name="Land_Misc_Toilet_Dry" pos="4350.464355 5.793169 4768.320313" rpy="0.090542 0.014341 80.999825" a="9.00018"/>
	<group name="Land_Misc_Toilet_Dry" pos="5008.939453 5.391568 6092.577637" rpy="-0.014341 0.090544 -98.999878" a="-171"/>
	<group name="Land_Misc_Toilet_Dry" pos="4897.153320 42.570034 6168.226563" rpy="-0.000000 -0.000000 89.999931" a="6.86646e-05"/>
	<group name="Land_Misc_Toilet_Dry" pos="4801.529297 42.449635 6291.475586" rpy="0.274712 2.651816 0.000017" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="5003.792480 48.618057 6558.174805" rpy="-1.189898 -2.595821 2.249229" a="87.7508"/>
	<group name="Land_Misc_Toilet_Dry" pos="4936.802734 47.340534 6684.605957" rpy="3.292556 2.828638 179.999893" a="-89.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="4079.389893 375.399994 6664.399902" rpy="0.000000 0.000000 -153.691986" a="-116.308"/>
	<group name="Land_Misc_Toilet_Dry" pos="3378.671631 218.065414 6693.336914" rpy="-0.000000 -0.000000 17.999821" a="72.0002"/>
	<group name="Land_Misc_Toilet_Dry" pos="4916.369629 46.801666 8198.630859" rpy="0.000000 0.000000 -89.999954" a="180"/>
	<group name="Land_Misc_Toilet_Dry" pos="5777.561035 25.346195 9784.894531" rpy="-0.000000 0.000000 -116.999962" a="-153"/>
	<group name="Land_Misc_Toilet_Dry" pos="5550.192383 34.918339 10359.809570" rpy="-0.000000 0.000000 170.999863" a="-80.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="6257.119141 18.394838 11786.907227" rpy="-0.000000 0.000000 -171.000122" a="-98.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="7588.641602 36.921822 11316.230469" rpy="-0.000000 0.000000 -125.999992" a="-144"/>
```

![image](https://user-images.githubusercontent.com/1233021/218123324-eb7c6cca-e8d2-40d8-8d60-c7a0207ec89e.png)

# How to add the dynamic event "Bonfire" to Namalsk

1. copy/paste Bonfire-type from Chernarus to Namalsk **types.xml**
```xml
	<type name="Bonfire">
		<nominal>0</nominal>
		<lifetime>3</lifetime>
		<restock>0</restock>
		<min>0</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
	</type>
```
2. copy/paste StaticBonfire **events.xml** from Chernarus or Livonia/Enoch to Namalsk

   **Remark:** The secondary must be ZmbM_FirefighterNormal, which is the firefighter Z on Namalsk. That one is called "InfectedFirefighter" on Chernarus and Enoch.

```xml	
	<event name="StaticBonfire">
		<nominal>5</nominal>								<!-- 5 events -->
		<min>0</min>
		<max>0</max>
		<lifetime>86400</lifetime>							<!-- 24hrs -->
		<restock>0</restock>
		<saferadius>100</saferadius>
		<distanceradius>5</distanceradius>
		<cleanupradius>2500</cleanupradius>
		<secondary>ZmbM_FirefighterNormal</secondary>					<!-- On Enoch annd Chernarus: InfectedFirefighter -->
		<flags deletable="0" init_random="0" remove_damaged="1"/>
		<position>fixed</position>
		<limit>child</limit>
		<active>1</active> 								<!-- set to 1 to active the dyn event -->
		<children>
			<child lootmax="8" lootmin="4" max="5" min="5" type="Bonfire"/>		<!-- max & min have to be equal to nominal! -->
		</children>
	</event>
```

3. copy/paste local spawn location for Bonfire from/to mapgroupproto.xml

   **Remark:** You have to adapt the configuration to Namalsk requirements, like my choises below:

```xml	
	<group name="Bonfire" lootmax="5">
		<container name="Floor" lootmax="5">
			<category name="containers" />
			<tag name="seasonalevent" />
			<point pos="2.876667 0.5 3.211807" range="1.65" height="1.5" flags="32" />
			<point pos="2.496737 0.5 -3.174454" range="1.65" height="1.5" flags="32" />
			<point pos="-3.760472 0.5 3.067368" range="1.65" height="1.5" flags="32" />
			<point pos="-2.757211 0.5 -2.885785" range="1.65" height="1.5" flags="32" />
			<point pos="-3.068999 0.5 0.274213" range="1.65" height="1.5" flags="32" />
			<point pos="3.068931 0.5 0.468461" range="1.65" height="1.5" flags="32" />
			<point pos="0.829929 0.5 3.131861" range="1.65" height="1.5" flags="32" />
			<point pos="0.975612 0.5 -3.178558" range="1.65" height="1.5" flags="32" />
		</container>
	</group>
```
4. create Bonfire locations in cfgeventspawns.xml
```xml
	<event name="StaticBonfire">								<!--  event will be triggert via the event.xml  -->
		<zone smin="3" smax="5" dmin="3" dmax="5" r="55" />
		<pos x="1214.244385" z="11837.542969" a="-1.0" />
		<pos x="2870.648682" z="6359.111328" a="-1.0" />
		<pos x="3208.972656" z="5975.039063" a="-1.0" />
		<pos x="3455.905273" z="6682.13623" a="-1.0" />
		<pos x="3566.197998" z="8886.884766" a="-1.0" />
		<pos x="3957.675293" z="7551.757324" a="-1.0" />
		<pos x="3959.859131" z="9384.238281" a="-1.0" />
		<pos x="4021.057861" z="5789.468262" a="-1.0" />
		<pos x="4141.02002" z="7382.759766" a="-1.0" />
		<pos x="4208.385742" z="6609.20166" a="-1.0" />
		<pos x="4222.47168" z="8966.384766" a="-1.0" />
		<pos x="4342.939453" z="4766.740234" a="-1.0" />
		<pos x="4835.844238" z="6182.922363" a="-1.0" />
		<pos x="5030.77002" z="6087.620117" a="-1.0" />
		<pos x="5270.981934" z="7188.873047" a="-1.0" />
		<pos x="5569.025879" z="11039.063477" a="-1.0" />
		<pos x="5665.252441" z="10364.305664" a="-1.0" />
		<pos x="5701.300781" z="5426.05957" a="-1.0" />
		<pos x="5723.777832" z="9809.483398" a="-1.0" />
		<pos x="5784.551758" z="10767.363281" a="-1.0" />
		<pos x="6003.200684" z="6590.395996" a="-1.0" />
		<pos x="6155.844727" z="9901.024414" a="-1.0" />
		<pos x="6172.786133" z="5736.286133" a="-1.0" />
		<pos x="6259.963379" z="10913.365234" a="-1.0" />
		<pos x="6292.108887" z="9537.189453" a="-1.0" />
		<pos x="6319.359375" z="9344.091797" a="-1.0" />
		<pos x="6344.641602" z="10619.891602" a="-1.0" />
		<pos x="6395.230469" z="10972.512695" a="-1.0" />
		<pos x="6462.338867" z="9276.811523" a="-1.0" />
		<pos x="6505.767578" z="10723.350586" a="-1.0" />
		<pos x="6605.958984" z="9604.052734" a="-1.0" />
		<pos x="6629.711914" z="11163.710938" a="-1.0" />
		<pos x="6723.701172" z="11042.864258" a="-1.0" />
		<pos x="6764.432617" z="11283.739258" a="-1.0" />
		<pos x="6830.745605" z="11272.827148" a="-1.0" />
		<pos x="6908.296875" z="7533.358887" a="-1.0" />
		<pos x="6926.12793" z="11425.833984" a="-1.0" />
		<pos x="7020.910645" z="5838.20459" a="-1.0" />
		<pos x="7059.309082" z="6242.832031" a="-1.0" />
		<pos x="7137.861816" z="10778.030273" a="-1.0" />
		<pos x="7191.839844" z="10339.584961" a="-1.0" />
		<pos x="7200.448242" z="10852.646484" a="-1.0" />
		<pos x="7251.20459" z="7041.25" a="-1.0" />
		<pos x="7347.081543" z="7968.860352" a="-1.0" />
		<pos x="7606.805176" z="11249.032227" a="-1.0" />
		<pos x="7644.913574" z="8727.550781" a="-1.0" />
		<pos x="7656.600098" z="7416.930176" a="-1.0" />
		<pos x="7704.791016" z="5805.944336" a="-1.0" />
		<pos x="7890.509766" z="7736.169922" a="-1.0" />
		<pos x="7923.38623" z="10702.111328" a="-1.0" />
		<pos x="8054.018555" z="11215.198242" a="-1.0" />
		<pos x="8074.849121" z="10858.814453" a="-1.0" />
		<pos x="8317.514648" z="10712.849609" a="-1.0" />
		<pos x="8425.958008" z="10327.09375" a="-1.0" />
		<pos x="8574.466797" z="10599.115234" a="-1.0" />
		<pos x="9049.914063" z="10159.124023" a="-1.0" />
	</event>
```
