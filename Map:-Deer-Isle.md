All about installing and configuring Deer Isle

https://deerisle-wiki.jimdosite.com/
https://deerisle-wiki.jimdosite.com/mapinfo-und-reallifelocations/
https://github.com/CypherMediaGIT/DayZCommunityOfflineMode-DeerIsle-Edition

Files: https://github.com/CypherMediaGIT/DayZCommunityOfflineMode-DeerIsle-Edition

It seems to be the server files have been not updated sind Dayz 1.18...

## Spawn tiers

![image](https://user-images.githubusercontent.com/1233021/219866501-cbdea36e-a385-4c14-a6b3-9590130ee15b.png)

## Required workshops

* [CF, Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036)



## Roadsigns for Deer Isle
https://steamcommunity.com/sharedfiles/filedetails/?id=2681401910

You can either independently place road signs using the DayZEditor, or you simply take the preconfigured json file 

Change:
`mpmissions\dayzOffline.deerisle\cfggameplay.json`
```json
	"WorldsData":
	{
		"lightingConfig": 1,
		"objectSpawnersArr": ["wgb_znaki"]
	},
```
Do not forget to enable `enableCfgGameplayFile = 1;` in the file `serverDZ.cfg` ;-)

Store the file `wgb_znaki.json` in the directory `mpmissions\dayzOffline\`.

## Winter on Deer Isle
https://steamcommunity.com/sharedfiles/filedetails/?id=1891132304

Requires: 
* Deer Isle

* Winter Chernarus

* Winter Livonia.

This mod overrides Deer Isle's Sat Map, surfaces, and vegetation.

All weather effects, assets retextures, etc. are handled by Winter Chernarus & Winter Livonia.

## DayZED - A Deer Isle database editor
John McLane: "DayZED is a tool which I coded for myselfe while modding on the map - to make some things just easier and quicker. Its main purpose is to do massive database changes at once with just a few clicks -> Aka "Loot Editor" of the `typex.xml`. All other functions/tools within it are very basic and not recommended for "pro editing". DayZED only offers tools which i needed at a special point while modding Deerisle - which i am willing to share. I just added stuff what I've needed. 
Its available ONLY for Deerisle-Patreons."
Source: https://www.patreon.com/deerisle

