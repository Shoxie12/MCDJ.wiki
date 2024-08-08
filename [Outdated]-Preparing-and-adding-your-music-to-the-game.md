## You don't need to follow this instruction anymore for MP3 files. Please read how to create custom discs [here](https://github.com/Shoxie12/MCDJ/wiki/How-to-install-and-add-new-records)
### Use this instruction only if you want to convert audio in some other format or if you have problems with FFmpeg


## 1. Converting your music to ogg vorbis format

<br>**Warning**! I strongly recommend to use Audacity to convert your music to ogg format!
<br>If you use different converter, for example random online converter, Minecraft may NOT work with that file, even it was successfully registered in game.

Also note that every ogg file should be converterd to **mono**. <br>If you convert your music to stereo format, then it will play as ambient sound.
**<br>So if you don't like to listening to music from the jukebox everywhere, please convert it to mono**.

There is a simple steps how to convert your music into ogg: 
(This is going of Audacity 2.4.1 as of  6/24/2020).

1. Go to the Audacity website and download the version suited for your setup.
2. Open Audacity and drag your music that you want into the program.
3. Go to File->Export->Export as OGG
4. Save the file and move it to MCDJ music folder.
6. Done.

## 2. Adding ogg files to the game

~~<br>If you don’t set custom path in mod config~~, music folder should be located at “.minecraft\.mcdj\assets\mcdj\sounds\streaming”.
~~<br>You also can find a shortcut(or symlink if you’re on linux) called “Music” to this folder in minecraft root Directory.~~
<br>All you need to do is just put all your .ogg files into this folder. 

<br>Files with an invalid names will be renamed automatically. Non-English named files may get a randomly generated name, for example “rgdhtdjjt.ogg”.
<br>If your ogg file has a vorbis tags, you can don’t care about file names, because it affects only on item registry name. But if it hasn’t, song names in game will be same as music file name. 
<br>To avoid this problem, I’m recommend to set vorbis tags to your music files.

_**Requirements for File Name**_:
<br>There are a small number of characters that can be used in file names.
File names have to be at least 6 characters long.

Сorrect file name should only contain:
- lowercase English letters
- numbers
- dashes
- underscores.

## 3. Setting vorbis tags 

<br>Track names and ~~album arts~~ will be loaded directly from .ogg files, if those data present in file.
~~<br>If your ogg file has an album art picture, this picture will be also on top of music disc texture. If not, default music disc texture will be used.~~
<br>If there is no track or artist name tags present, song name in game will be get from current file name. The problem is some filenames can be unpredictable, that’s why better solution is using tags.

There is a two tags should contain data:
* track name
* artist name.

~~Album art are optional.~~