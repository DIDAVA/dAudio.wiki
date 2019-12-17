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
This is the first state during the construction and happens only one time. If you need this state to provide some information for your application, you have to provide the callback in constructor like below:
```javascript
const audio = new dAudio({
  oninit: () => { /* your script */ }
});
```
