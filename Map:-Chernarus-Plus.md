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


#### serverDZ.cfg

#### mpmission files

## Chernarus Plus w/ DayZ Expansion