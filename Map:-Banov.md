# How to install and setup mission Banov

Easy to do, just follow the steps below.

Read the documentation about Banov on [Github](https://github.com/KubeloLive/Banov), and register for their [Discord](https://discord.gg/dayz-banov-638061185106837504) server.

Check out Scalespeeder's video on [Youtube](https://youtu.be/nDo7fBfiQ-g).

## Server preparation

1. Download the mission files from [Github](https://github.com/KubeloLive/Banov)

<img width="1000px"
     src="https://user-images.githubusercontent.com/1233021/210233867-82e0e62f-8159-4f2b-a393-2a8f9e62207c.png" />

2. and extract the content to your mission folder `empty.banov`:

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210234203-0c100f42-dc94-4338-96dd-1a219ba0d562.png" />

3. Edit the serverDZ.cfg file:
```
class Missions
{
	class DayZ
	{
		template="empty.banov";
	};
};
```

4. Use the starting parameter `@Banov;` on your server.

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210232902-23c492fa-1ff1-4383-b25e-7999059980ae.png" />

### Error in events.xml file

The config lines for the event "Sedan02" is using a configuration which causes an xml pharsing error.
Remove that line, and the error will be gone ;-)

'Unknown value of position element when parsing event VehicleSedan02'

``<position>child</position>``

I have no idea what that parameter is used for, but due to no other vehicle event is using that parameter it seems to me not needed.
## Client and server preparations

1. On Steam subscribe to the DayZ workshop Banov ([2415195639](https://steamcommunity.com/sharedfiles/filedetails/?id=2415195639))

2. Copy/Paste the workshop to your server

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210233238-d935285b-e0d4-46b3-a7a9-743050a50f33.png" />
==> Copy / Paste ==>
<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210233307-12039c97-a5a0-4943-82e1-e1d73fc62393.png" />

 - Copy the key `BANOV.bikey` to the folder **keys**

# Tier areas on Banov

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/fc43f35f-143e-4f2a-8aa9-c1d63c79f175)

# Banov specific tags, flags, categories

## user name =
	TownVillage
	TownVillageOfficeSchool
	Tier12
	Tier23
	Tier34
	Tier123
	Tier234
	Tier12345

## category name =
	tools	
	containers	
	clothes	
	vehiclesparts	
	food	
	weapons	
	books	
	
## tag name =
	floor	
	shelves	
	ground	
	civilian

## usage name =
	Military	
	Police	
	Medic	
	Firefighter	
	Industrial	
	Farm	
	Coast	
	Town	
	Village	
	Hunting	
	Office	
	School	
	Prison	
	Lunapark	
	SeasonalEvent	
	ContaminatedArea	
	Historical	
	Underground
# Workshops, recommended
## Singularity Canon Emmisive
That is a nice workshop provided by AsorryCanadian, adding coloured singularity guns.

https://steamcommunity.com/sharedfiles/filedetails/?id=2911838455

The original non-emmisive Canon is un-touched. You will have to edit your Types/Trader files.

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/213763024-da2bf3ea-7150-45e6-b042-30ee5033f035.png" />

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/213763159-a24acbd3-b896-432d-96be-0189987a0ec7.png" />

```xml
	<type name="SingularityCannon_RedEmmisive">
		<nominal>0</nominal>
		<lifetime>28800</lifetime>
		<restock>0</restock>
		<min>0</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="1"/>
		<category name="weapons"/>
		<usage name="Military"/>
	</type>
	<type name="SingularityCannon_BlueEmmisive">
		<nominal>0</nominal>
		<lifetime>28800</lifetime>
		<restock>0</restock>
		<min>0</min>
		<quantmin>-1</quantmin>
		<quantmax>-1</quantmax>
		<cost>100</cost>
		<flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="1"/>
		<category name="weapons"/>
		<usage name="Military"/>
	</type>
```
## Add more Zombies (SpawnerBubaku)
Use the workshop [SpawnerBubaku](https://steamcommunity.com/sharedfiles/filedetails/?id=2482312670) with the json file posted in the workshop’s comments ([G-Drive](https://drive.google.com/file/d/1TyDGkUA4OS6b8vy0wRV0_2ac9uw0fny_/view?usp=sharing)).

The configuration file is related to Stalker Mutants, which is not an open-source workshop. I exchanged all the Stalker-entries with Mutants from the following workshop: [XZone_STALKER_Mutants](https://steamcommunity.com/sharedfiles/filedetails/?id=2525642572)

I am using only a few of these mutants on our Banov server.
Due to these mutants only spawn in controlled by SpawnerBubaku we do not need entries in the `events.xml`, etc. 

Download our [example files](https://github.com/GarageMan/Setting-up-a-DayZ-server/tree/main/DayZ_Files/XZone%20STALKER%20Mutants)

## Make Zombies harder
To make the Zombies in harder in general, I am using the workshop [PvZmod Customizable Zombies](https://steamcommunity.com/sharedfiles/filedetails/?id=2051775667.)

## Winter on Banov
Subscribe to the Steam workshops, and copy/paste the content AND keys to your server.

1. @Winter_Banov ([2599190826](https://steamcommunity.com/sharedfiles/filedetails/?id=2599190826)), 

2. @WinterChernarus**V2** ([2981609048](https://steamcommunity.com/sharedfiles/filedetails/?id=2981609048)), and 

3. @WinterLivonia ([1984446692](https://steamcommunity.com/sharedfiles/filedetails/?id=1984446692)).


I have added **ColdChernarus** and **Namalsk_Survival** (plus the `types_dzn.xml` from **Namalsk (hardcore)** with some light modifications for the use on non-Namalsk servers).

**IMPORTANT**: I recommend commenting out the beginning of the EVR event with a "//". EVR storms don't work as intended on Chernarus since the assets from Namalsk are not present.

I am using the original Namalsk `init.c` instead of the Banov version, and set the game date to mid of December (fixed).

Add the static date to your `init.c`:

```c
// init.c
...
	if ( month < 12 )
	{
		year = 2011;
		month = 12;
		day = 21;
		GetGame().GetWorld().SetDate( year, month, day, hour, minute );
	}
...
class CustomMission: MissionServer
{
	
	override void OnInit()
	{
		super.OnInit();

		if ( m_EventManagerServer )
		{
			m_EventManagerServer.OnInitServer( true, 550, 1000, 2 );
			m_EventManagerServer.RegisterEvent( Aurora, 0.85 );
			m_EventManagerServer.RegisterEvent( Blizzard, 0.8 );
			m_EventManagerServer.RegisterEvent( ExtremeCold, 0.4 );
			m_EventManagerServer.RegisterEvent( Snowfall, 0.7 );
			m_EventManagerServer.RegisterEvent( HeavyFog, 0.5 );
		}
	}
...
```
I changed the temperatur-settings in **cfggameplay.json**:

```json
		"environmentMinTemps": [-10, -14, -9, 4, 9, 14, 18, 17, 12, 3, -12, -16],
		"environmentMaxTemps": [0, -2, 5, 14, 19, 24, 26, 30, 21, 12, 2, -1]
```

### @ColdChernarus ([2328820510)](https://steamcommunity.com/sharedfiles/filedetails/?id=2328820510)

If you're hosting a server with WinterChernarusV2 & NamalskSurvival you need to switch the 1s to 0s in the file `WinterChernarus.json`:

```json
// WinterChernarus.json

{
    "Force winter months": 0,
    "Use modded body temperature": 0
}
```
Read more in the [workshop’s comments on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2328820510).

### Additional winter-related workshops
[Cold Chernarus](https://steamcommunity.com/sharedfiles/filedetails/?id=2328820510)

[Namalsk Survival](https://steamcommunity.com/sharedfiles/filedetails/?id=2289461232)

[BloodyNightmare WinterCamoSets](https://steamcommunity.com/sharedfiles/filedetails/?id=2305428019)

[AdditionalFrozenFoodNamalsk](https://steamcommunity.com/sharedfiles/filedetails/?id=2392955057)

## Survivor Missions

The workshop [Survivor Mission](https://steamcommunity.com/sharedfiles/filedetails/?id=1988925918) enables you to setup missions, not only on Chernarus, but also on Banov etc.

You will find the Banov-specific files on the  [Banov Discord](https://discord.com/channels/638061185106837504/1152320150666739824).

THIS IS A SERVER-SIDE-ONLY workshop.
So, copy/paste the pbo not to a workshop folder (like `@SurvivorMissions`), but to the folder `addons`.

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/049ff737-7947-42b7-aecc-79086e4fb628)

DO NOT COPY/PASTE THE KEY TO THE KEY FOLDER!!! THIS IS A SERVER SIDE-ONLY MOD!!!

BUT!!! You have to modify a few files to get the missions running on the specific map (Banov in this case):

1. In the workhop directory, open the folder `serverfiles`.
2.1. Copy/paste the subfolder `SurvivorMissions` from the folder `profile` to your server's config folder (`config`)

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/c4d2b6d5-68ba-401a-a46b-e21b083b9fba)

2.2. In that new folder, rename the file `SurvivorStories.txt`in `SurvivorStories - original.txt` (for example).
2.3. Rename the file `SurvivorStories_banov.txt` into `SurvivorStories.txt`.

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/95ea4f48-0878-47ea-ace2-6765a1d086a0)

2.4 Open the file `MissionSettings.c` 

2.4.1 and change the path to the mission files:

```c
//This file was created to make a "Multi Server" setup possible. Change mission and map for this server if needed. 
//Modify between "$CurrentDir:\\mpmissions\\      and 		\\SurvivorMissionModule\\...
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\EventsWorldData.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Missions.h"
```

```c
//This file was created to make a "Multi Server" setup possible. Change mission and map for this server if needed. 
//Modify between "$CurrentDir:\\mpmissions\\      and 		\\SurvivorMissionModule\\...
#include "$CurrentDir:\\mpmissions\\empty.banov\\SurvivorMissionModule\\EventsWorldData.c"
#include "$CurrentDir:\\mpmissions\\empty.banov\\SurvivorMissionModule\\Missions\\Missions.h"
```

2.4.2. You have to change the following, to:

```c
	//Survivor Stories path (Do not change unless you are using a different folder name!) The second part of the file name gets added by SMM internally
	static string StoriesFilePath = "$profile:\\SurvivorMissions\\SurvivorStories_";
```

to set the correct SurvivorStories to be loaded:

```c
	//Survivor Stories path (Do not change unless you are using a different folder name!) The second part of the file name gets added by SMM internally
	static string StoriesFilePath = "$profile:\\SurvivorMissions\\SurvivorStories.txt";
```

3.1. Copy/Paste the content of the folder `mpmissions` to your server's mpmissions-folder (mpmissions/empty.banov).

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/90180213-6522-42bc-bd80-e107aade99ec)

3.2 In that new folder, change the filename `EventWorldData_banov.c` into `EventWorldData.c`

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/b615784c-0991-4183-9fe9-4834ee27805c)

3.3 Switch to the subfolder `Missions` in that folder on your server.

![image](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/72e025f2-85af-4ab3-b80a-544836e1dc04)

3.4. Open the file `Mission.h`:

```c
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Apartment.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\BearHunt.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Camp.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\CityMall.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\CityStore.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\FreePigs.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Ganja.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Graveyard.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Horde.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\PlaneCrash.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Psilos.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Shrooms.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\Transport.c"
#include "$CurrentDir:\\mpmissions\\SurvivorEvents.chernarusplus\\SurvivorMissionModule\\Missions\\UrbanMall.c"
```

Notice the folder `SurvivorEvents.chernarusplus`. These entries have to be changed to the name of your mission's folder:

```c
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Apartment.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\BearHunt.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Camp.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\CityMall.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\CityStore.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\FreePigs.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Ganja.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Graveyard.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Horde.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\PlaneCrash.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Psilos.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Shrooms.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\Transport.c"
#include "$CurrentDir:\mpmissions\\empty.banov\\SurvivorMissionModule\Missions\UrbanMall.c"
```

4. Save that file and restart your server.

5. For more instructions for the installation please refer the to [github](https://github.com/Bitverbieger/SurvivorMissions/tree/master), and check [joe davies' guideline on YouTube](https://youtu.be/3c9-WtIZDWI).

## Trader on Banov
We are using the "standard" [Trader (Dr. Jones)](https://steamcommunity.com/sharedfiles/filedetails/?id=1590841260).

The trader location it self will be loader by DayZEditorLoader as .dze files ([link to our files](https://github.com/GarageMan/Setting-up-a-DayZ-server/blob/main/DayZ_Files/Banov_Trader%20v2.zip))

[Our Trader files](https://github.com/GarageMan/Setting-up-a-DayZ-server/tree/main/DayZ_Files/Banov%20Trader)

![Banov Trader - Vehicle Parts and Tools](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/2cb11f92-ff69-41db-b378-5ebb51f6b6b9)
![Banov Trader - Food and Hunting Equipment](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/4df1d72e-1e91-41dc-b32e-80a9ea05c1f0)
![Banov Trader - Military Clothing](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/273b2746-a000-498a-963a-06988603cad2)
![Banov Trader - Weapons](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/b77bd0d3-4158-422d-8133-1616bed79e47)
![Banov Trader - Ammo](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/49a83b57-1199-4f5d-8d29-4d90979e3c0a)
![Banov Trader - Cars](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/c696cff5-8766-45cd-9d29-be948958177f)
![Banov Trader - Rare items](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/6467267b-d060-4fd1-ab2d-5b13dd6a8f56)
![Banov Trader - Civiilian Clothing](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/9531f7bd-a69b-4a1f-b4c9-c7440ee528a1)
![Banov Trader - Medic](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/1af7aba0-0d70-4b34-8a54-f37149eb7f33)
![Banov Trader - Airport](https://github.com/GarageMan/Setting-up-a-DayZ-server/assets/1233021/26c09f06-82d9-45be-89ef-42c20d94685c)

