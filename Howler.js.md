### Howler:

[Link to docs](https://github.com/goldfire/howler.js)

Stores sounds as `Howl` objects, which store various details about the sound.

Example:
```
var sound = new Howl({
  src: ['sound.mp3']
});
```

These parameters are things like volume, mute status (true or false), playback speed or event listeners to call functions when a sound is played, ends or is muted etc.

For the `src` parameter it searches from the root directory of the project, so if the sound files are stored in a folder called "audio" you give it `['audio/sound.mp3']`

##### Useful Methods:

`play();` : Plays the sound.

`mute(boolean);` : Sets the muted status to true or false. Call without args to toggle mute.