# Sound-Music Wiki

This documents the changes made to NetLogo's Sound Extension to support music composition.

Command descriptions are organized around tasks you are likely to perform.  You must begin your NetLogo program with "extensions [ sound ] in order to take advantage of these extentions.  Each of the following commands is called by preceding it by the extension name.  For example, call "init" by using "sound:init"

## Commands
### Initialization, Saving and Reloading


**init**

Initializes a music program to have four measures of 4 voices and a maximum of 16 rhythm tracks.



**import**
**reinit**

### Adding and deleting notes and measures

**paint-melody**

Turns on the ability to add notes to one of the voices.  Each voice has its own hue.  `paint-melody` should be run in a forever loop.  You can add notes by clicking, or clicking and dragging on patches in the world.  If a particular note has already been assigned to a voice at a particular time, the note can be moved to a different pitch, but it cannot be deleted.  Use `unpaint-melody` to delete notes.

### Adding and deleting drum voices

**rhythm _voiceID_ _rhythm-string_**

Configures the rhythm for one trace.  The _voicID_ must be an integer from 0-15.  The _rhytm-string_ is a string of 16 characters that determines the sound at each of 16 possible subdivisions of a measure.  The dash symbol reprsents no sound.  The numbers, from 0-9, yield a sound at different intensity.  For example, 
`sound:rhythm "9-------4-------"` would yield a loud sound on the first beat and a sound about half as loud on the third beat.  You must specify a string of exactly 16 characters.

**set-drum**

**delete-drum**


**unpaint-melody**

### Playing and looping

**play**

**set-scale**

**set-voice-waveform**

**set-voice-instrument**

**set-voice-duration**

**set-voice-loudness**

**set-drum-waveform**

**delete-voice**

**copy-voice**

**add-measures**

**load-midi**

**set-time**

**set-parameter**

