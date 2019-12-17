## src
`dAudio` accepts two kind of sources, `Blob` or `URL`. The `src` property sets the new audio source or gets the current source file name/url. If your source is a audio file url, it will return the current source url and if your source is an audio file blob, it will return the file name.
```javascript
audio.src = 'http://www.example.com/audio.mp3'; // Sets the source to URL
let currentSource = audio.src; // Gets the current source's URL
```
You can set the source with an HTML file input as a blob:
```html
<input type="file" id="fileInput" accept="audio/*">
<script>
  document.querySelector('#fileInput').onchange = e => {
    if (e.target.files.length) audio.src = e.target.files[0]; // Sets the source to user selected file
    let currentFileName = audio.src; // Gets the source file name
  };
</script>
```
**Note:** Audio streams are not supported by `dAudio`. If you need stream playback please check the [eAudio](https://www.github.com/DIDAVA/eAudio) project which supports online stream playback.