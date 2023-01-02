# All about installing and setting up Chernarus 

## Basic roleout
There is mainly nothing to do to setup a Chernarus Plus server.

Nitrado, for example, provides all files needed preinstalled, and Nitrado keeps these up to date (which may trouble you, because some files might be overwritten when Bohemia Interactive (BI) launches updates for DayZ. (I ran in a lot of trouble with the 1.15 update - all my files have been overwritten :-()

### Folder structure
```
dayzstandalone/
		addons
		appcache
		battleye
		bliss
		config
		docs
		dta
		keys
		logs
		mpmissions/
		 	  dayzOffline.chernarusplus/
						   db/
						   env/
			  dayzOffline.enoch/
				  	   db/
					   env/
		steamapps
```

#### /keys

That folder holds all bikeys needed to verify workshops to be loaded. Missing or old/wrong keys will lead to the workshop will not be loaded by the server.

#### /config

A lot of workshops have additional config files (xml or json), which will be stored in that folder, or in specific, workshops- or designer-related subfolders. Some workshop designers are not very good in setting up their c-files, so that you sometimes will find something like /config/config/ - that is, because the designer has configured a wrong path in his/here c-file ;-) That is no issue, but makes the folder structure a bit illegible.

The designer of a workshop describes the structure of the specifig xml or json file, mostly on their workshop page on Steam, or in a readme-file.

You will find additional log files in that folder, because the folder config is by default the folder for standard log files, such as the `ADM` files, the `RPT` files (start to shutdown), and the **server.log** (a sequential filled file - check the growing length of it over the time).

#### /mpmissions

The folder ´mpmissions´ holds all the so called mission file folders, for each map a specific folder.
Preinstalled are /dayzOffline.chernarusplus and /dayzOffline.chernarusplus.

Each of these mission folders is holding the following initial folders:

##### /db

Details about the containing files below per mission/map.

##### /env

Details about the containing files below per mission/map.

##### /storage_1
After the first start the folder /storage_1 will be created, which holds the game/status files (what is where, etc.). That is the folder to be deleted for a server wipe!

### Preinstalled files

#### dayzsetting.xml

That files holds the basic configuration values. Nothing to talk about, nothing to change in that file.

```xml
<config version="1.0">
	<video noshadergen="1" screenwidth="1520" screenheight="892" posX="355" posY="97" ratio3D="1" vsync="0" fullscreen="0" gamma="0" contrast="0" brightness="0" texturefilter="2" maxaniso="16" texturedetail="0" modeldetail="0" shadow="3" shadowcascades="4" omnishadow="0" llevel="2" windowmode="1" fsaa="8" atoc="15" rvterrainshaders="3" stabilizecascades="1" />
	<render geometricdetail="2" postprocess="5" reflections="0" waterdetail="1" terraindetail="1" terrainsalpha="1" />
	<controls>
		<mousespeed horizontal="100" vertical="100" />
	</controls>
	<workbench>
		<launchbar>
			<executable path="DayZIntDX11.exe" parameters="-noPause -window -x=1280 -y=720" icon="Icons/myIcon.png" tooltip="Launch game" />
			<executable path="DataExporterApp_d.exe" parameters="" icon="" tooltip="Launch data exporter" />
		</launchbar>
	</workbench>
	<jobsystem globalqueue="4096" threadqueue="1024">
		<pc maxcores="2" reservedcores="1" />
		<ps4 threadcount="4" />
		<xb1 threadcount="4" />
	</jobsystem>
</config>
```

#### serverDZ.cfg

That file has to be adapted for your specific DayZ server.
Most of the data will be added/changed by the server provider (Nitrado).

You will find much more information on https://community.bistudio.com/wiki/DayZ:Server_Configuration#Server_Configurations - I will only give you an overview, and lead you to the most important parameters to be configured by you.

```xml
hostname = "EXAMPLE NAME";				// Your server's name
password = "";						// Password to connect to the server
passwordAdmin = "";					// Password to become a server admin

enableWhitelist = 0;					// Enable/disable whitelist (value 0-1)

maxPlayers = 60;					// Maximum amount of players - mostly preset by the hoster

verifySignatures = 2;

forceSameBuild = 1;

disableVoN = 0;						// Enable/disable voice over network (value 0-1) - mostly preset by the hoster
vonCodecQuality = 20;					// Voice over network codec quality, the higher the better (values 0-30) - preset by the hoster

disable3rdPerson = 0;					// Toggles the 3rd person view for players (value 0-1)
disableCrosshair = 0;					// Toggles the cross-hair (value 0-1)

serverTime = "SystemTime";				// Initial in-game time of the server. 
							// "SystemTime" means the local time of the machine. 
							// Another possibility is to set the time to some value in "YYYY/MM/DD/HH/MM" format, 
							// e.g "2015/4/8/17/23".

serverTimeAcceleration = 1;				// Accelerated Time - The numerical value being a multiplier (0.1-64). 
							// Thus, in case it is set to 24, time would move 24 times faster than normal. 
							// An entire day would pass in one hour.

serverNightTimeAcceleration = 1;			// Accelerated Nigh Time - The numerical value being a multiplier (0.1-64) 
							// and also multiplied by serverTimeAcceleration value.
							// Thus, in case it is set to 4 and serverTimeAcceleration is set to 2, 
							// night time would move 8 times faster than normal.
							// An entire night would pass in 3 hours.

serverTimePersistent = 0;				// Persistent Time (value 0-1)// The actual server time is saved to storage, 
							//so when active, the next server start will use the saved time value.

guaranteedUpdates = 1;

loginQueueConcurrentPlayers = 5;			// The number of players concurrently processed during the login process. 
							// Should prevent massive performance drop during connection when a lot of people 
							// are connecting at the same time.
loginQueueMaxPlayers = 500;				// The maximum number of players that can wait in login queue

instanceId = 1;						// mostly preset by the hoster

storageAutoFix = 1;					// mostly preset by the hoster(value 0-1)


class Missions
{
	class DayZ
	{
		template = "dayzOffline.chernarusplus"; // Your mission files are located under ... That folder name has to be accurate!
	};
};
```

#### mpmission files

The root of the mission folder (e.g. /dayzOffline.chernarusplus) allways holds the same files and folders:

Read on https://community.bistudio.com/wiki/DayZ:Central_Economy_setup_for_custom_terrains for more detailed information.
I will describe some of the files in that guide - check the table of contents below.

## Chernarus Plus w/ DayZ Expansion