# Convert PAA to PNG
https://paa.gruppe-adler.de/ (1 to multiple files at the same time!)

# DZSAlauncher

Server claim: https://dayzsalauncher.com/#/user/claimserver
Rename the server to the claim-name shown, restart the server, enter the IP and query-port (not the Rcon-port).
Afterward, rename the server again to the original name.

![image](https://user-images.githubusercontent.com/1233021/209944470-2bf6c739-9459-418e-9bdd-677528dcbef0.png)

![image](https://user-images.githubusercontent.com/1233021/209944496-0ec55423-2e1b-425b-a7e4-6d77ab2c0f8a.png)

![image](https://user-images.githubusercontent.com/1233021/209944499-d4de39d1-d187-480a-b922-d964bd9cb55b.png)

![image](https://user-images.githubusercontent.com/1233021/209944509-4c240693-57d3-428d-b54c-d3ab0f71f7cd.png)

# Cloud CFtools
Setup:
1. Stop your server.

2. Setup your RCON password:

![image](https://user-images.githubusercontent.com/1233021/209944577-0bbd61b9-4960-42ac-81f3-e47ac053713a.png)

![image](https://user-images.githubusercontent.com/1233021/209944590-c333841b-f3cf-4ceb-ab4b-04a14214edfc.png)

![image](https://user-images.githubusercontent.com/1233021/209944597-ff0b7622-db3e-4496-aaed-80261c0ffa1f.png)

Battleye creates a server-specific version of the BEserver_x64.cfg – in that case BEServer_x64_active_15ed.cfg. The folder holding these files is dayzstandalone/battleye

3. Start your server

4. Use [Cloud CFtools](https://app.cftools.cloud/dashboard) (free eddition) to connect to the DayZ server.

5. Execute any RCON Commands you desire.

# OmegaManager – nur für lokal gehostete Server!!!

Der OmegaManager ist eine Software zur Automatisierung Ihres DayZ-Servererlebnisses. Es stellt Ihren Server automatisch bereit, führt ihn aus, überwacht ihn, startet ihn neu und aktualisiert ihn.

https://wiki.cftools.de/display/CFTOOL/OmegaManager

## Installation:

Die setup.exe in ein Verzeichnis (/OmegaManager) verschieben und dort ausführen. Hier werden in Zukunft alle log files etc gespeichert!
Es wird zum Abschluss des ersten Installationsdurchlaufs ein Text-Dokument geöffnet, in das einige Daten eingetragen werden müssen:
* Steam-User Name
* API key
* Kennwort

![image](https://user-images.githubusercontent.com/1233021/209944756-779527c2-3752-47ac-8c6c-f308d2259cca.png)

Die Datei speichern und schließen.

Danach muss ein zweiter Installationsdurchlauf ausgeführt werden.

C++ und DirectX werden installiert, was zu einer Fehlermeldung führen kann, wenn z.B. C++ bereits installiert ist!

# PboProject by Mikero

**Read the documentation first!!!** 
The PboProject needs other DLLs to be downloaded!

https://mikero.bytex.digital/Downloads

This tool also requires:
* depbo.dll
* deogg.dll
* makepbo.exe
* rapify.exe

![image](https://user-images.githubusercontent.com/1233021/209944912-7a3ef619-57a5-4714-aa39-b6d9a48ff060.png)

# pbo manager

PBO Manager x.1.4 beta, https://native-network.net/downloads/file/6-pbo-manager-v1-4-beta/

# DayZ Editor ([2250764298](https://steamcommunity.com/sharedfiles/filedetails/?id=2250764298))

Mit dem DayZ Editor können – anders als mit [VPPAdmintools](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@VPPAdminTools_(1828439124)) – vorhandene Objekte gelöscht und damit ersetzt werden (Vgl. [@Streetlighing](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@StreetLighting_(1861070364))) – auch ganze Oberflächen (Brushing) ausgetauscht werden.
Es sollten nur Objekte verwendet werden, die statisch sind (Gebäude, Wände, Untergründe), womit ich meine: Keine Waffen, Kleidungsstücke – außer vbldr-flagged (diese sind nur Dekorationsobjekte)!
Der DayZ Editor ist ein Workshop, der – wie gewohnt – „installiert“ werden muss.
Über den [Day Editor Loader](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@DayZ_Editor_Loader) können Objekte gespawnt, aber auch gelöscht werden!! Aufpassen, denn nutzbare Objekte (sagen wir ein Beil) kann auch aufgenommen werden! Zur Schau stellen solltest du somit nur nicht-nutzbare Objekte, sonst sind sie schnell weg 😉

* [Github-Link](https://github.com/InclementDab/DayZ-Editor/wiki)

* [Discord Channel](https://steamcommunity.com/linkfilter/?url=https://discord.gg/z65nVkU)

* [Tutorial on Youtube](https://youtu.be/uAytoN0lntY)	

## Voraussetzungen
* @DabsFramework ([2545327648](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648))

* @[CF/Community Framework](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@CF_(1559212036))

* @BuilderItems ([1565871491](https://steamcommunity.com/sharedfiles/filedetails/?id=1565871491))


* Ich verwende zusätzlich die Mods [@FBF](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@FBF/Forever_Lights_and_Campfires_() und [@Streelighting](https://github.com/GarageMan/Setting-up-a-DayZ-server/wiki/_new#_@StreetLighting_(1861070364)_1), da diese rein statische Elemente enthalten.

Namalsk, Banov, Deer Isle, etc: Load the mod (Namalsk: only the isle!) and all mods listed above!

## Empfohlene weitere Workshops:

* @BuildingsMegaModPack [2307297070](https://steamcommunity.com/sharedfiles/filedetails/?id=2307297070) – Starlv hat noch [viel mehr Workshops](https://steamcommunity.com/profiles/76561198119313776/myworkshopfiles/?appid=221100)!!

* @DayZ-Expansion [2116151222](https://steamcommunity.com/sharedfiles/filedetails/?id=2116151222) (last update: 18.10.2022, v1.19)
Adds tons of new content and additional mechanics

==> Von diesem Framework können auch nur Teile installiert/genutzt werden, so z.B. der Expansion-Market