# Installing custom NetLogo Sound Extension

This sound extension directly replaces the sound extension bundled with NetLogo.  You will access its functionality, and that of the original sound extension, by adding this first line to your NetLogo code:

```netlogo
extensions [ sound ]
```
## Installing Sound Extension

**These directions assume you have installed NetLogo 6.1.0 on your Desktop.**  Be sure you got the 6.1.0 version, NOT 6.1.1.  Also, the entire "NetLogo 6.1.0" folder must be dragged onto your Desktop, not just the one application.

1. Download [sound.jar](http://cognlp.org/tmp/sound.jar) 
Be sure to put `sound.jar` on your Desktop.

2. Copy sound.jar, replacing it in your NetLogo installation where extensions are kept.

### Mac OS X

If you know how to show hidden files, you can simply drag and drop using the Finder.  If not, I recommend you use the Terminal application.

Open a terminal using Finder > Applications > Utilities. Type the following.


```console
cd
curl -O http://cognlp.org/tmp/sound.jar
cp sound.jar Desktop/NetLogo\ 6.1.0/extensions/.bundled/sound/sound.jar
```

### Windows 10

Once you locate your NetLogo install folder, copy sound.jar into its extensions subfolder.  For example, if the install folder is called `netlogo`,  copy `sound.jar` to 
`netlogo\app\extensions\.bundled\sound\sound.jar`

### Linux

Once you locate your NetLogo install folder, copy sound.jar into its extensions subfolder.  For example, if the install folder is called `NetLogo_6.1.0`, copy `sound.jar` to 
`NetLogo_6.1.0/app/extensions/.bundled/sound/sound.jar`

## Testing your installation

 Within NetLogo you can test the installation by downloading [testmusic.nlogo](http://cognlp.org/tmp/testmusic.nlogo) and opening it.  Hit the _init_ button to create a basic rhythm and `play` to hear it.  Note that most functionality requires you to develop your own program.

NOTE: Documentation on the program is found at [https://github.com/seanderson/sound/wiki](https://github.com/seanderson/sound/wiki)

## Improving Midi sounds

Your midi sounds may not be so great.  Get a file of better sounds at [http://cognlp.org/tmp/soundbank-emg.sf2](http://cognlp.org/tmp/soundbank-emg.sf2), about 140MB. and copy it to your Desktop.

### MAC OS X

First, see the directions above to find your user name (hereafter USERID).

Copy `soundbank-emg.sf2` to /Users/YOURID/.gervill/soundbank-emg.sf2.  If the `.gervill` folder doesn't exist, then make it then copy the soundbank file there.

You will probably want this command typed from a terminal, assuming the new sounds file is in your Downloads directory

```console
mkdir /Users/USERID/.gervill
/bin/cp -f /Users/USERID/Downloads/soundbank-emg.sf2  /Users/USERID/.gervill/soundbank-emg.sf2
```

### Windows 10

The standard Midi sounds seem to be just fine.

### Linux

Copy `soundbank-emg.sf2` to `~/.gervill/`, creating the directory if necessary.

You must stop and re-run NetLogo before the new sounds will be used.

