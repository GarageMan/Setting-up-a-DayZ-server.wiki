All about installing and configuring Namalsk (hardcore)

# Adding loot to the existing dry toilets (and a few new ones)

I added a few new dry and camping toilets to Namalsk using the DayZEditor, and the DZEditorLoader to get these objects onto the map.

To get loot spawning at the dry toilets (like on Chernarus) I have just copied/pasted the mapgroupproto-entry from Chernarus with small modifications to the tag names:
```xml
	<group name="Land_Misc_Toilet_Dry" lootmax="1">
		<tag name="civilian" />
		<tag name="farm" />
		<container name="lootshelves" lootmax="1">
			<category name="weapons" />
			<category name="tools" />
			<point pos="0.217285 -0.786583 -0.442139" range="0.287598" height="0.718994" />
			<point pos="0.731445 -0.786583 -0.531250" range="0.157715" height="0.394287" />
			<point pos="0.176758 -0.786583 0.495117" range="0.168750" height="0.421875" />
			<point pos="0.758789 -0.786583 0.352051" range="0.130371" height="0.325928" />
			<point pos="-0.323731 -1.401756 0.502685" range="0.243652" height="0.609131" />
			<point pos="-0.384277 -1.401756 -0.443848" range="0.285889" height="0.714722" />
		</container>
	</group>
```
I found these three dry_toilets on Namalsk, which I added to the mapgroupspos.xml, to:

	6441.56 24.63 10994.5 
	6371.33 24.5324 11000 
	4486.69 16.5455 11017.9 

Add the location of the existing (3?) dry_toilets to the file mapgrouppos.xml:
```xml
	<group name="Land_Misc_Toilet_Dry" pos="6441.560059 24.629999 10994.500000" rpy="0.000000 0.000000 56.308903" a="33.6911"/>
	<group name="Land_Misc_Toilet_Dry" pos="6371.299316 24.495001 11000.005859" rpy="2.000000 1.999998 -59.168594" a="149.169"/>
	<group name="Land_Misc_Toilet_Dry" pos="4486.687500 16.570000 11017.843750" rpy="0.000000 0.000000 10.828899" a="79.1711"/>
```
![image](https://user-images.githubusercontent.com/1233021/218123430-ae4ff87a-9e2d-46f7-833e-d12c7a6b4053.png)

I have added a few more dry_toilets:
```xml
	<group name="Land_Misc_Toilet_Dry" pos="4270.675781 5.797167 4761.210938" rpy="-0.033601 -0.202213 -144.000031" a="-126"/>
	<group name="Land_Misc_Toilet_Dry" pos="4350.464355 5.793169 4768.320313" rpy="0.090542 0.014341 80.999825" a="9.00018"/>
	<group name="Land_Misc_Toilet_Dry" pos="5008.939453 5.391568 6092.577637" rpy="-0.014341 0.090544 -98.999878" a="-171"/>
	<group name="Land_Misc_Toilet_Dry" pos="4897.153320 42.570034 6168.226563" rpy="-0.000000 -0.000000 89.999931" a="6.86646e-05"/>
	<group name="Land_Misc_Toilet_Dry" pos="4801.529297 42.449635 6291.475586" rpy="0.274712 2.651816 0.000017" a="90"/>
	<group name="Land_Misc_Toilet_Dry" pos="5003.792480 48.618057 6558.174805" rpy="-1.189898 -2.595821 2.249229" a="87.7508"/>
	<group name="Land_Misc_Toilet_Dry" pos="4936.802734 47.340534 6684.605957" rpy="3.292556 2.828638 179.999893" a="-89.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="4079.389893 375.399994 6664.399902" rpy="0.000000 0.000000 -153.691986" a="-116.308"/>
	<group name="Land_Misc_Toilet_Dry" pos="3378.671631 218.065414 6693.336914" rpy="-0.000000 -0.000000 17.999821" a="72.0002"/>
	<group name="Land_Misc_Toilet_Dry" pos="4916.369629 46.801666 8198.630859" rpy="0.000000 0.000000 -89.999954" a="180"/>
	<group name="Land_Misc_Toilet_Dry" pos="5777.561035 25.346195 9784.894531" rpy="-0.000000 0.000000 -116.999962" a="-153"/>
	<group name="Land_Misc_Toilet_Dry" pos="5550.192383 34.918339 10359.809570" rpy="-0.000000 0.000000 170.999863" a="-80.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="6257.119141 18.394838 11786.907227" rpy="-0.000000 0.000000 -171.000122" a="-98.9999"/>
	<group name="Land_Misc_Toilet_Dry" pos="7588.641602 36.921822 11316.230469" rpy="-0.000000 0.000000 -125.999992" a="-144"/>
```

![image](https://user-images.githubusercontent.com/1233021/218123324-eb7c6cca-e8d2-40d8-8d60-c7a0207ec89e.png)


