# Vanilla Chernarus Plus

There is nothing to do, except taking care for the correct mission name in the file **serverDZ.cfg** refering to the mission folder:

```
class Missions
{
	class DayZ
	{
		template="dayzOffline.chernarusplus";
	};
};
```

Take a look at the file **globals.xml** for login and logoff timer (e.g.)
```xml
    <var name="TimeLogin" type="0" value="15"/>
    <var name="TimeLogout" type="0" value="15"/>
```

You can change values in the file **types.xml** for loot spawn, you can change the event setting in **events.xml**, etc.
But nothing of that is realy needed to start your Chernarus Plus server. It is all set up!

# Chernarus Plus w/ DayZ Expansion

You have to copy the server mission files, and five workshops.

The trader will be available (see below for the community files), the AIs running arround, the player missions ready to accept, etc. Nothing else has to be configured to run the Expansion on DayZ!

![image](https://user-images.githubusercontent.com/1233021/210232280-d23d64b9-ec21-43da-b748-5becb5b59321.png)

## General instructions

[Github](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki)

[Guide on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2430317812)

[Youtube Tutorial](https://www.youtube.com/watch?v=xwqJ0nIiYb0&ab_channel=TheWomberchomby)

## Mission files (server)

These are the files needed to run the Chernarus Plus Expansion on your server.
Copy the files from the github to a new folder called `expansion.chernarusplus` in the folder `mpmissions`.

[Download Mission Files](https://github.com/ExpansionModTeam/DayZ-Expansion-Missions) 

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210222892-e7361eb1-ddf6-4d55-ba59-58e1979801a4.png" />

<img width="750px"
     src="https://user-images.githubusercontent.com/1233021/210222943-1fecfd59-2e62-47d3-982e-b4d298f4f06a.png" />

(Your server folders content should look like the screenshots above.)

Edit the file **serverDZ.cfg** and set the correct mission name:

```
class Missions
{
	class DayZ
	{
		template="expansion.chernarusplus";
	};
};
```

## Required workshops (server, and the clients)

The following workshops are required to run DayZ Expansion on Chernarus Plus!

The clients will load these workshops when launched via the DayZ Launcher.

READ THE **README_TUTORIAL.txt** in the folder `DayZ-Expansion-Missions-master/` before starting!!!!

1. Subscribe to the five workshops listed below. The content of the workshops will be "installed" on your client in the folder 

<img width="1000px"
     src="https://user-images.githubusercontent.com/1233021/210229671-95628dd2-236c-422d-8cc6-3f81de9de763.png" />

(Your local folder content should look like the above screenshot.)

2. Allways copy/paste the key(s) from the workshops's key-folder to the server's key folder.

<img width="1000px"
     src="https://user-images.githubusercontent.com/1233021/210231967-f3e138d3-04ad-49c9-bf51-d756c453d5fa.png" />

(Your key folder content should look like the above screenshot.)

3. Copy/paste the workshops's name (like: `@CF` followed by a semicolon `;` to the starting parameters in your server configuration page of your hoster:

`@CF;@DF;@DayZ-Expansion-Bundle;@DayZ-Expansion-Licensed;@DayZ-Expansion-AI;`

<img width="1000px"
     src="https://user-images.githubusercontent.com/1233021/210231420-2f9a97ab-a74b-41c1-bf85-de997f195fc7.png" />

The at-sign (@) sould impress, that this is the name of a workshop. The folder allways has the same name (in my DayZ environment).

**@DayZ-Expansion-Licensed ([2116157322](https://steamcommunity.com/sharedfiles/filedetails/?id=2116157322))**

 - Key: Expansion.bikey

 - No more files to note.

**@DayZ-Expansion-Bundle ([2572331007](https://steamcommunity.com/sharedfiles/filedetails/?id=2572331007))**

 - Key: Expansion.bikey - that has not to be copied again.

 - No more files to note.

**@DayZ-Expansion-AI ([2792982069](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069))**

 - Key: Expansion.bikey - that has not to be copied again.

 - No more files to note.

**@CF ([1559212036](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036))**

 - Key: Jacob_Mango_V3.bikey

 - No more files to note.

**@DF ([2545327648](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648))**

 - Key: InclementDab.bikey

 - No more files to note.

<img width="500px"
     src="https://user-images.githubusercontent.com/1233021/210230590-d8c28a5b-8c02-4951-b417-fc253c68825f.png" />

(Your server folder content should look like the above screenshot.)

### Trader files

Download community market files from [Github](https://github.com/ExpansionModTeam/DayZ-Expansion-Missions)