# Basics about the use of types.xml and cfgspawnabletypes.xml

Adding workshops aka mod to your DayZ server leads to adding items, which are defined in the file **types.xml**, the condition and potential attachments are defined in the file **cfgspawnabletypes.xml**

Follow the rule: Do not change these two files! It is not necessary.

Instead, you can create a set of two files per workshop, if needed, and load the content using the file **cfgeconomycore.xml**.

1. Create a separat folder for all the file sets, like `custom_types` in your mpmission folder.

2. Create the **types.xml** file for the specific mod (or just rename it)

2.1. Add the following lines at the start/end of the xml file.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<types>
...
</types>
```

3. Create the **spawnabletypes.xml** file for the specifit mod (if needed - not all mods need the spawnabletypes)

3.1. Add the following lines at the start/end of the xml file.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<spawnabletypes>
...
</spawnabletypes>
```

==> Set a prefix to both files to identify them as files for a specific workshop (like **mod_name_types.xml** and **mod_name_spawnabletypes.xml**).

4. Add the following snipet into the file **cfgeconomycore.xml** right at the end before `</economycore>`:

```xml
	<ce folder="custom_types">
		<file name="mod_name_types.xml" type="types" />
		<file name="mod_name_spawnabletypes.xml" type="spawnabletypes" />
	</ce>
```
![image](https://user-images.githubusercontent.com/1233021/210077493-ee62652a-781a-4662-b6d4-794914908f08.png)
