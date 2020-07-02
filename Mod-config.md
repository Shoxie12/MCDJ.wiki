# Mod configuration explanation:

### There is a 5 options in config:

* MCDJRootFolderName (default = “.mcdj”)
<br>This option changes the name of mcdj’s root folder. **Should not be empty!**

* MCDJPath (default = “”)
<br>This option changes the path of mcdj root folder. 
<br>By default it’s blank, and mcdj folder will be located in Minecraft root folder. 
<br>examples: 'mods' = /.minecraft/mods/; 'misc/folder = /.minecraft/misc/folder
<br>**Warning**: DO NOT set absolute path!

* ShotcutRequied (default = “true”)
<br>This option tell mcdj to create shotcut to steaming folder or not.

* VanilaRecordsEnabled (default = “true”)
<br>This option allow music generator to produce vanilla records

* HeadlessMode (default = “false”)
<br>This option prevent mcdj from creating music discs, but sounds will be registered as usually. 
<br>To play your music you can use the playsound command. 
<br>Example: /playsound mcdj:*trackname* record *playername*
<br>The track name are same as .ogg file name