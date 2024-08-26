# RCON

If you need RCON-access to your DayZ server (e.g., CFtools), you have to have a file called `BEServer_x64.cfg` in the folder `battleye` (normally located under `profiles`, `config`, or in the root directory (depending on your server's configuration).

<img src="https://github.com/user-attachments/assets/ecad7573-a090-4a3c-a5cb-755ef0a3692c" width="600">
<br/><br/>

That folder contains at least the dll called `BSEServer_x64.dll`.

<img src="https://github.com/user-attachments/assets/6597d954-eb23-4072-a790-bb26cd617a46" width="600">
<br/><br/>

If the required file `BEServer_x64.cfg` does not exist, you have to create it:

```
RConPassword Your_choosen_RCON_Password
RestrictRCon 0
RConPort 12345
RConIP 192.168.169.123
```

Soure: [TheGamingChef on YT](https://www.youtube.com/watch?v=_S7wzEe6Kwg)

To test, or execute RCON connands, you may use the tool [MisCON](https://github.com/csprance/MisRCON/releases/tag/v3.0.4) by Chris Sprance, or [DaRT](https://github.com/DomiStyle/DaRT) by DomiStyle.

# Workshop Updater
`Do you own a game on a different platform than Steam (Like GOG or the Epic Games Store), and you always wanted to use mods from the Steam workshop? WorkshopDL allows you to download mods from the Steam workshop for free! It currently supports more than 1000+ games!`

[WorkshopDL](https://github.com/imwaitingnow/WorkshopDL) by imwaitingnow.

That workshop is a fork of https://github.com/fidget77/WorkshopDL by fidget77.

# Convert PAA to PNG
https://paa.gruppe-adler.de/ (1 to multiple files at the same time!)

# DaRT
DaRT (DayZ RCon Tool) is a graphical interface for the BattlEye RCon protocol.

Author: [DomiStyle](https://github.com/DomiStyle)

https://github.com/DomiStyle/DaRT

# Notepad++
My recommendation for an editor (XML, JSON, CPP, C, etc.) is the wellknown [Notepad++](https://notepad-plus-plus.org/downloads/).
It's free of charge, but you should consider a [donation](https://notepad-plus-plus.org/donate/)to the author Don Hu.

Notepad++ is my favorit tool for editing xml, json, etc. files.
It makes it very easy to find&replace complex patterns, like:

    Add after each Zombie-classname the following two lines: 
      <cargo preset="Zmb_brain" />
      <attachments preset="Zmb_headtorch" />

The search-pattern is: '	<type name="Zmb*(.*)'

The replacement-pattern is: '	<type name="Zmb\1\r\n		<cargo preset="Zmb_brain" />\r\n		<attachments preset="Zmb_headtorch" />'

<img src="https://github.com/user-attachments/assets/c339e526-44a4-4d9d-a4ef-4d19b5b3c43e" width="600">
<br/><br/>
<img src="https://github.com/user-attachments/assets/7250b2c1-c59f-4ff8-8449-b1e86e4367c2" width="600">
<br/><br/>
<img src="https://github.com/user-attachments/assets/79eadbc2-8706-428a-8c29-6df8a97ad2e3" width="600">
<br/><br/>
# XML and JSON Validator and Beautifier
My preferred validator and beautifier for XML and JSON is: https://jsonformatter.org/xml-formatter

# XML Sorter
A very nice project, which, unfortunately has been closed a while ago, but still very useful to sort the content of XML files, e.g. by the type name. 
[XML Formatter With Sorting](https://www.easycodeforall.com/xml-formatter)

# C Validator and Beaufier
Check this one: https://codebeautify.org/c-formatter-beautifier

# CSV editor
From time to time you may need to edit CVS files (
I would like to recommend that tiny tools (Windows, Mac, and Linux): https://www.moderncsv.com/

# DZSAlauncher

## Server claim: https://dayzsalauncher.com/#/user/claimserver
Rename the server to the claim-name shown, restart the server, enter the IP and query-port (not the Rcon-port).
Afterward, rename the server again to the original name.

<img src="https://user-images.githubusercontent.com/1233021/209944470-2bf6c739-9459-418e-9bdd-677528dcbef0.png" width="600">
<br/><br/>
<img src="https://user-images.githubusercontent.com/1233021/209944496-0ec55423-2e1b-425b-a7e4-6d77ab2c0f8a.png" width="600">
<br/><br/>
<img src="https://user-images.githubusercontent.com/1233021/209944499-d4de39d1-d187-480a-b922-d964bd9cb55b.png" width="600">
<br/><br/>
<img src="https://user-images.githubusercontent.com/1233021/209944509-4c240693-57d3-428d-b54c-d3ab0f71f7cd.png" width="600">
<br/><br/>
## Make your server visible in DZSAlauncher

If you are running a DayZ server on Nitrado, Unlimited Hosts, etc. you have to make the server visible on the DZSAlauncher.
To do so, open the website http://dzsalauncher.com and login at the upper right side (Login) with your Steam-account:

<img src="https://github.com/user-attachments/assets/dc6bd4ce-a29f-470f-a96b-7515c3351bdb" width="600">
<br/><br/>
Click on "Check Server", enter your server's IP address followed by the Steam Query Port:

<img src="https://github.com/user-attachments/assets/da178c36-b6f0-429a-bf4a-c4d60004b37d" width="600">
<br/><br/>
Press "Check Server". This will either show your server's status, or potentially missing mods.

<img src="https://github.com/user-attachments/assets/8eda455a-bc1c-47fd-881e-24175d61520f" width="600">
<br/><br/>

# Cloud CFtools

Setup:

1. Stop your server.

2. Setup your RCON password:

<img src="https://github.com/user-attachments/assets/c3f5a5fb-e86e-443d-a227-97c832a8668b" width="600">
<br/><br/>
<img src="https://user-images.githubusercontent.com/1233021/209944597-ff0b7622-db3e-4496-aaed-80261c0ffa1f.png" width="600">
<br/><br/>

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

<img src="https://user-images.githubusercontent.com/1233021/209944756-779527c2-3752-47ac-8c6c-f308d2259cca.png" width="600">
<br/><br/>
Die Datei speichern und schließen.

Danach muss ein zweiter Installationsdurchlauf ausgeführt werden.

C++ und DirectX werden installiert, was zu einer Fehlermeldung führen kann, wenn z.B. C++ bereits installiert ist!

# PboProject by Mikero

**Read the documentation first!!!** 

The PboProject needs other DLLs to be downloaded: https://mikero.bytex.digital/Downloads

Also required are:

* depbo.dll

* deogg.dll

* makepbo.exe

* rapify.exe

<img src="https://user-images.githubusercontent.com/1233021/209944912-7a3ef619-57a5-4714-aa39-b6d9a48ff060.png" width="600">
<br/><br/>
# pbo manager

PBO Manager x.1.4 beta, https://native-network.net/downloads/file/6-pbo-manager-v1-4-beta/

# DayZ Editor ([2250764298](https://steamcommunity.com/sharedfiles/filedetails/?id=2250764298))

DayZ Editor is a workshop, which has to be installed on the client side!

## Placing new objects, creating locations

Use only static object (buildings, wallls, grounds, trees, etc.). Note, that weapons, food, clothing mostly exist in two variants, the static one (not interactable) and the "usable" ones. For decoration, only use the static objects!

* [Github-Link](https://github.com/InclementDab/DayZ-Editor/wiki)

* [Discord Channel](https://steamcommunity.com/linkfilter/?url=https://discord.gg/z65nVkU)

* [Tutorial on Youtube](https://youtu.be/uAytoN0lntY)	

## Requirements
* [DabsFramework](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648)

* [CF/Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036)

* [BuilderItems](https://steamcommunity.com/sharedfiles/filedetails/?id=1565871491)

## Recommended workshops:
* I am using the additional mods [Forever_Lights_and_Campfires
](https://steamcommunity.com/sharedfiles/filedetails/?id=1890912719) and [StreetLighting](https://steamcommunity.com/sharedfiles/filedetails/?id=1861070364) with static objects.

* [BuildingsMegaModPack](https://steamcommunity.com/sharedfiles/filedetails/?id=2307297070)
  – Starlv provides a lot more [workshops](https://steamcommunity.com/profiles/76561198119313776/myworkshopfiles/?appid=221100)!!

## [DayZ Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135]

On the first run of that workshop the folder `EditorFiles` will be created in the current mission folder:

<img src="https://user-images.githubusercontent.com/1233021/219867762-5fb4f75c-26b2-4b43-b437-7282608e8771.png" width="600">
<br/><br/>
Copy&paste the `dze` files you wish to be "activated" into that folder, and restart the server. Do not forget to load workshops you may have used to build your dze files!

# BEC, Battleye Extended Control
BattlEye-Extended-Controls (BEC) is a program created by nuxil/Stian Mikalsen. This utility was created for ArmA 2 and ArmA 3 to take advantage of the Rcon protocol and provide tools for game server owners and administrators. BEC while originally made for ArmA 2 and ArmA 3 still works just fine for DayZ SA since the Rcon protocol has not changed much.

https://github.com/TheGamingChief/BattlEye-Extended-Controls

