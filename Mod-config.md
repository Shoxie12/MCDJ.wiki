# Mod configuration explanation:

### There is a 5 options in config:

* MCDJRootFolderName (default = “.mcdj”)
<br>This option changes the name of mcdj’s root folder. **Should not be empty!**

* MCDJPath (default = “”)
<br>This option changes the path of mcdj root folder. 
<br>By default it’s blank, and mcdj folder will be located in Minecraft root folder. 
<br>examples: 'mods' = /.minecraft/mods/; 'misc/folder = /.minecraft/misc/folder
<br>**Warning**: DO NOT set absolute path!

* Shortcut(default = “true”)
<br>Let MCDJ create shortcut called \"Music\" to streaming folder in .minecraft

* HeadlessMode (default = “false”)
<br>This option prevent mcdj from creating music discs, but sounds will be registered as usually. 
<br>To play your music you can use the playsound command. 
<br>Example: /playsound mcdj:*trackname* record *playername*
<br>The track name are same as .ogg file name

* HiresDiscTextures (default = “false”)
<br>Enables high resolution disc texture (recommended for use with album arts)

* AlbumArt (default = “false”)
<br>Draws album art on top of the disc if possible

* LegacyMusicGenerator (default = “false”)
<br>Returns an old Music Generator, that give you the random music disc 
<br>when you use the blank disc on it.