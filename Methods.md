# Methods
`dAudio` has a very small amount of standard and useful methods:

## play()
Starts playing from the beginning or resumes the playback if you have paused before.
```javascript
audio.play();
```

## pause()
Pauses the playback at the current time if it is playing.
```javascript
audio.pause();
```

## stop()
Stops the sound and resets the current time to the beginning. Same action if the sound is playing or paused.
```javascript
audio.stop();
```

## playPause()
Toggles between `play()` and `pause()` methods.
```javascript
audio.playPause();
```