All about installing and configuring Deer Isle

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