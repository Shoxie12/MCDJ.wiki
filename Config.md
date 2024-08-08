# Mod configuration explanation:

### There is a 8 options in config:

* MCDJPath (default = “”)
<br>This option changes the path of mcdj root folder. 
<br>By default it’s blank, and mcdj folder will be located in Minecraft root folder. 
<br>examples: 'mods' = /.minecraft/mods/; 'misc/folder = /.minecraft/misc/folder
<br>**Warning**: DO NOT set absolute path!

* NoDiscsMode (default = false)
<br>This option prevent mcdj from creating music discs, but soundevents will be registered as usually. 
<br>To play your music you can use the playsound command. 
<br>Example: /playsound mcdj:*trackname* record *playername*
<br>The track name are same as .ogg file name

* SpawnInDungeon (default = true)
<br>If enabled, sealed records will spawn in dungeons

* EnableMG (default = true)
<br>Sets behavior of Music generator. If disabled then music generator will simply not work at all.

* FFmpegMaxThreads (default = 10)
<br>Sets maximum FFmpeg active instances at the time. 
<br>If you have a lot of audiofiles to convert, this option describes max amount of parallel <br>threads. More threads = faster convertig 
<br>Increasing this to higher values may cause lags. If you have low end PC, you probably <br>want decrease this value.

* DropFromCreeper (default = true)
<br>Random disc will be dropped from creeper

* DropFromZombie (default = true)
<br>Gives a small chance to get sealed records dropped from zombies

* ShowTrackNumber (default = false)
<br>Adds an unique number for every track before name. Makes much easiler to find specific track on music generator

~~* RootFolderName (default = “.mcdj”)~~
~~<br>This option changes the name of mcdj’s root folder. **Should not be empty!**~~

~~* Shortcut(default = “true”)~~
~~<br>Let MCDJ create shortcut called \"Music\" to streaming folder in .minecraft~~

~~* HiresDiscTextures (default = “false”)~~
~~<br>Enables high resolution disc texture (recommended for use with album arts)~~

~~* AlbumArt (default = “false”)~~
~~<br>Draws album art on top of the disc if possible~~

~~* LegacyMusicGenerator (default = “false”)~~
~~<br>Returns an old Music Generator, that give you the random music disc ~~
~~<br>when you use the blank disc on it.~~