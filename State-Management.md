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