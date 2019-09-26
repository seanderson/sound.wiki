# Installing custom NetLogo Sound

** These directions assume you have installed NetLogo 6.1.0 on your
Desktop. **

1. Download [sound.jar](http://cognlp.org/tmp/sound.jar) 

2. Copy sound.jar, replacing it in your NetLogo installation.

### Mac OS X

```console
cp sound.jar ~/Desktop/NetLogo\ 6.1.0/extensions/.bundled/sound/sound.jar
```

### Windows 10

Once you locate your NetLogo install folder, copy sound.jar to it.  If the install folder is called netlogo, you would copy `sound.jar` to `netlogo\app\extensions\.bundled\sound\sound.jar`


## Install on Mac OS X

1. Install sound.jar

To install the new sound extension that includes music capabilities,
you need to copy sound.jar into the appropriate location in your
NetLogo installation.  If you have install NetLogo on your Desktop, it
is probably like this computer:


2. Run NetLogo (be sure it's the one in your Desktop)

## MAC OS X

In a terminal:

```console
open /Users/YOURID/Desktop/NetLogo\ 6.1.0/NetLogo\ 6.1.0.app
```
Change YOURID to your userid.

3. Within NetLogo you can test the installation by downloading [testmusic.nlogo](http://cognlp.org/tmp/testmusic.nlogo) and opening it.  Hit the _init_ button to create a basic rhythm and `play` to hear it.

NOTE: Documentation on the program is found at [https://github.com/seanderson/sound/wiki](https://github.com/seanderson/sound/wiki)

4. Your midi sounds may not be so great.  Get a file of better sounds at [http://cognlp.org/tmp/soundbank-emg.sf2](http://cognlp.org/tmp/soundbank-emg.sf2) and is about 140MB.

## MAC OS X
Simply copy this to /Users/YOURID/.gervill/soundbank-emg.sf2.

You will probably want this command, assuming the new sounds file is in your Downloads directory

```console
/bin/cp -f /Users/YOURID/Downloads/soundbank-emg.sf2  /Users/YOURID/.gervill/soundbank-emg.sf2
```

When you run NetLogo next time, this set of sounds should be used for midi.

5. If you create your own wav file (it must be at 44100 sample rate,
mono, and 16-bits) you can then create copies of the wav file at many
different pitches using the script soundInstall/runmake.sh

You need to provide 5 arguments:
runmake.sh wavfile output-root midi-num-of-wavfile lowest-midi-num-of-output highest-midi-num-of-output

This will make many files, which you should locate in a subdirectory (e.g. "wav").
This directory, containing this file must be in the same directory as your netlogo mode file (e.g., model1.nlogo).







