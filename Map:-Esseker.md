# Esseker (version as of writing: 0.58)

That workshop will, unfortunately, no longer be developed. Obviously, the designer's server had been hacked and the data been encrypted, so that only a copy of an older version is available (as far, as I understand).

A copy of the repo has been saved by InclementDab.

1. Download the mission files from InclementDab's [Github](https://github.com/InclementDab/Esseker-Server)  and copy/paste it to your server's mission folder `mpmissions\dayzOffline.esseker`

2.1 Subscribe and download the workshop **@Esseker** ([2462896799](https://steamcommunity.com/sharedfiles/filedetails/?id=2462896799))

2.2 Copy the workshopfiles to your server

![image](https://user-images.githubusercontent.com/1233021/210323818-a426fbce-74a9-4150-bc36-fd36a329d6bf.png)

2.3 Copy the key `Esseker0_58.bikey` to your server

3. Edit the **serverDZ.cfg** file to start the Esseker mission:
```
class Missions
{
	class DayZ
	{
		template="dayzOffline.esseker";
	};
};
```

4. Add the starting paramenter `@Esseker;` to your server's start parameters.

![image](https://user-images.githubusercontent.com/1233021/210322510-23d2192d-6ddb-4d6c-baf4-492b42b79f04.png)

5. If needed, change/adapt parameters/values in the file **globals.xml**

6. If needed, change the file **init.c**

[DayZ Esseker Discord](https://discord.gg/JkwBa9796T) --- [DayZ Esseker Github](https://github.com/InclementDab/Esseker-Server) --- [Esseker Workshop on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2462896799)