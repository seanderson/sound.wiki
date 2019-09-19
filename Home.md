# Sound-Music Wiki

This documents the changes made to NetLogo's Sound Extension to support music composition.

Command descriptions are organized around tasks you are likely to perform.  You must begin your NetLogo program with "extensions [ sound ] in order to take advantage of these extensions.  Each of the following commands is called by preceding it by the extension name.  For example, call "init" by using "sound:init"

## Commands

### Initialization, Saving and Reloading


**init _num-voices_**

Initializes a music program to have four measures of  `num-voices` voices and a maximum of 16 rhythm tracks.


**reinit**

To save a model, you should use `export-world`, which you can also call from the `File` pull-down menu.  To reload this same model, first run `import-world` and then you *must* also run `sound:reinit`.

### Adding and deleting notes and measures

**paint-melody**

Turns on the ability to add notes to one of the voices.  Each voice has its own hue.  `paint-melody` should be run in a forever loop.  You can add notes by clicking, or clicking and dragging on patches in the world.  If a particular note has already been assigned to a voice at a particular time, the note can be moved to a different pitch, but it cannot be deleted.  Use `unpaint-melody` to delete notes.

**unpaint-melody**

Turns on the ability to select notes for deletion.  Nodes are selected using clicks of the mouse.  You can simultaneously turn-on `paint-melody` and `unpaint-melody`, however the creation and deletion of notes is fast and can be hard to control.

### Adding and deleting drum voices

**rhythm _voiceID_ _rhythm-string_**

Configures the rhythm for one trace.  The _voiceID_ must be an integer from 0-15.  The _rhythm-string_ is a string of 16 characters that determines the sound at each of 16 possible subdivisions of a measure.  The dash symbol represents no sound.  The numbers, from 0-9, yield a sound at different intensity.  For example, 
`sound:rhythm "9-------4-------"` would yield a loud sound on the first beat and a sound about half as loud on the third beat.  You must specify a string of exactly 16 characters.

**set-drum _drum-voice_ _drum-name_**

Set the specified drum ID to the drum-name, a string.  Possible values of `drum-name` are specified in the [NetLogo sound extension documentation](https://github.com/seanderson/sound/blob/master/README.md#drum-names)


**delete-drum _drum-voice_ _begin-measure_ _end-measure_**

Deletes all notes for a drum voice for `begin-measure` to `end-measure`, inclusive.





### Playing and looping

**play**

Advances all voices and drums by the smallest time increment, currently corresponding to one sixteenth note. 
 If a note occurs for any voice, it is played immediately.

### Changing features of a voice

**set-scale _voiceID_ _tonic_ _scale-name_**
Set the scale used for the specified voice.  The tonic specifies the lowest note of the voice, which is also assumed to be the tonic. Use midi numbers to specify the tonic (e.g., A-440Hz is midi note number 69).
Possible _scale-name_ valued:
* "PENTATONIC": semitones 0, 2, 5, 7, and 9
* "PENTATONIC MINOR": semitones 0, 3, 5, 7 and 10
* "BLUES": semitones 0, 3, 4, 5, 7, and 10
* "MAJOR 7": semitones 0, 4, 7, and 11
* "MINOR 7": semitones 0, 3, 7, and 10 
* "WHOLE TONE": semitones 0, 2, 4, 6, 8, and 10


**set-voice-waveform** _voice-id_ _directory_ _wave-file_**

Set the voice to use `directory/wave-file` as the sound every time a note for this voice is played.



**set-voice-instrument _voice-id_ _instrument_**

Set the voice to use a specific Midi instrument. Values of `instrument` are strings as specified in the [NetLogo sound documentation.](https://github.com/seanderson/sound/blob/master/README.md#instrument-names)

**set-voice-duration _voice-id_ _duration_**

Set the duration of a voice in units of the smallest note type, a sixteenth note.

**set-voice-loudness _voice-id_ _loudness_**

Set loudness of voice.  The `loudness` can be any value 0 to 127 inclusive.

**set-drum-waveform _voice-id_ _directory_ _wave-file_**

Set the drum to use `directory/wave-file` as the sound for this drum's voice.

**delete-voice _voice-id_ _begin-measure_ _end-measure_**

Delete a voices notes from begin to end measures, inclusive.

**copy-voice _source-voice_ _source_measure_ _destination-voice_  _destination_measure_ _number-of-measures_ _semitone-change_**

Copy notes from one voice to another.  Copies `number-of-measures` starting from `source-measure` to `destination-measure`.  Offsets copies notes by `semitone-change`, which can be positive, negative, or zero.  Notes that exceed a voice's range are simply omitted.

**add-measures _num-measures_**

Adds the specified number of measures to the composition.  Does not change any existing notes or drums.


## Change Beats-Per-Minute or Patch size

**set-time `note-position`**

Set the time for all voices and drums to `note-position`, an integer that specifies a particular time value counting minimum note values from 0 upward to the number of measures multiplied by the number of notes per measure.

**set-parameter _parameter-name_ _parameter-value_**

Set the specified parameter's value.

Possible `parameter-name` values:
* `PATCHSIZE`: Governs the visual size of each note, and, consequently, the size of the world.
* `BPM`: Beats per minute determines the rate of playback
