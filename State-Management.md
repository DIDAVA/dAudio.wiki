# Providing Callbacks
`dAudio` object reports every step of it's functionality by changing the `state` property and calling the callback functions for each state change if provided by user. You have two ways to provide your callbacks.

#### Method 1
Provide your callbacks as an object to constructor argument:
```javascript
const audio = new dAudio({
  onload: () => { /* your script */ },
  onplay: () => { /* your script */ }
});
```
#### Method 2
Provide your callbacks after construction:
```javascript
const audio = new dAudio();
audio.onload = () => { /* your script */ };
audio.onplay = () => { /* your script */ }
```

# States
## init
This is the first state during the construction and happens only one time. If you need this state for your application, you have to provide the callback in constructor like below:
```javascript
const audio = new dAudio({
  oninit: () => { /* your script */ }
});
```

## load
`load` state comes up when `dAudio` starts to load an audio file.
```javascript
audio.onload = () => { /* your script */ };
```

## online
`online` state comes up when `dAudio` detects the source is a `URL` and needs to be downloaded.
```javascript
audio.ononline = () => { /* your script */ };
```

## offline
`offline` state comes up when `dAudio` detects the source is a `Blob`.
```javascript
audio.onoffline = () => { /* your script */ };
```

## decode
`decode` state comes up when `dAudio` starts to decode the audio file.
```javascript
audio.ondecode = () => { /* your script */ };
```

## remaster
`remaster` state comes up when `dAudio` starts to scan and analyze the audio file.
```javascript
audio.onremaster = () => { /* your script */ };
```

## ready
`ready` state comes up when `dAudio` is ready to play.
```javascript
audio.onready = () => { /* your script */ };
```

## autoplay
`autoplay` state comes up when `dAudio` checks for autoplay and autoplay is on.
```javascript
audio.onautoplay = () => { /* your script */ };
```

## play
`play` state comes up when `dAudio` starts playing.
```javascript
audio.onplay = () => { /* your script */ };
```

## pause
`pause` state comes up when `dAudio` pauses the playback.
```javascript
audio.onpause = () => { /* your script */ };
```

## stop
`stop` state comes up when `dAudio` stops the playback.
```javascript
audio.onstop = () => { /* your script */ };
```

## end
`end` state comes up when `dAudio` has reached to the end of audio file.
```javascript
audio.onstop = () => { /* your script */ };
```

## repeat
`repeat` state comes up when `dAudio` reached to the end and repeat status is on.
```javascript
audio.onrepeat = () => { /* your script */ };
```