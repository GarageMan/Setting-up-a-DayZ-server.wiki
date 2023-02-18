Independent of the server you are running, a  trader is allways a nice extension.

With a litte effort you can create your custom trader, or more than one trader per map (like a blackmarket trader, a car dealer, etc.)

The basis for each trader is (my recommendation) [Dr. Jones Trader workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1590841260).

Check these videos on Youtube for further information on trader building:

* [Dr. J0nes](https://youtu.be/WiYCyqA6vn4)

* [DonSibleyGames](https://youtu.be/bDPoQ8BeGlg)

* [TheGamingChief](https://youtu.be/EKiq-ZJLGFI)

Some tips on custom objects: https://github.com/Arkensor/DayZCommunityOfflineMode/wiki/Add-custom-objects-to-your-server-or-mission

You have to do 3 basic things:

1. Install the workshop "Trader"
2. Design the trader location(s)
3. Define the trader catalogues (Which trader/person sells which objects/items at which prices?)

# 1. Install the trader on your server.
Copy&paste the workshop to your server. Do not forget to copy&paste the key.

Copy&paste the folder `/Trader` from the directory `/ServerProfileFolder` in the workshop to your server's profil folder:

![image](https://user-images.githubusercontent.com/1233021/219882627-54851b68-c444-40c4-a394-b954e1f972d7.png)

That folder contains the configuration files.

# 2. Design the trader location(s) 
## Design the trader environment
There can be more than one trader location, each of it with at least on trading person.

Use the DayZ Editor to create a trader location by putting together different items/objects from the standard library (prefix `Land_`), or by adding workshops like:

* [BuilderItems](https://steamcommunity.com/sharedfiles/filedetails/?id=1565871491), prefix is `bldr_`

* [StreetLighting](https://steamcommunity.com/sharedfiles/filedetails/?id=1861070364)

* [Forever Lights and Campfires](https://steamcommunity.com/sharedfiles/filedetails/?id=1890912719)

* [VanillaRoad Parts Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=2353800408)

* [Arrakis Trader Signs](https://steamcommunity.com/sharedfiles/filedetails/?id=2515252984)

* etc.

## Trader location and trader objects (the environment)
Each trader location consits of at least one trading person.
Use the DayZ Editor to locate the position(s) of the trading "persons", and export that data as json. That data will be used later.

# 3. Define the trader catalogues (Which trader/person sells which objects/items at which prices?)

Each trader is represented by a bot, which can be interacted with in a defined radius.

## Add a currency

## Add a banking system (ATMs)

## Add the trader locations to VPPMap (if used)
```json
Example for VPPMapConfig.json

{
	"M_MARKER_NAME": "Trader Zone One",
	"M_ICON_PATH": "VanillaPPMap\\GUI\\Textures\\CustomMapIcons\\waypointeditor_CA.paa",
	"M_COLOR": [
				139,	
		0,
		0
	],
	"M_POSITION": [
		7661.38,
		0,
		2324.26
	],
	"M_ISACTIVE": 1,
	"M_IS_3D_ACTIVE": 1
},
```

## Remove trash from your trader locations
Players are allways leaving trash, e.g. paper from ammo packs. 
At least that paper can be "automatically" removed by setting the lifetime for paper from (standard) 7200 sec to e.g. 30 sec.
```xml
<!-- types.xml -->
...

	<type name="Paper">
		<nominal>0</nominal>
		<lifetime>7200</lifetime>	<!-- 7,200 secondes lifetime!! -->
		<restock>0</restock>
		<min>0</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
		<category name="tools"/>
	</type>
...
```

# Trader Plus

