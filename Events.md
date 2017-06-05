#### `youtubeHover_iframeAdded`
* Triggered on: `<body></body>`
* Triggered when the player iframe is added.
* Occurs whenever a YouTubeHover iframe is added onto the page on `mouseenter`.
* Triggered in: `content.js` in `addIframe()`.

<br>

#### `youtubeHover_iframeRemoved`

* Triggered on: `<body></body>`
* Triggered when the player iframe is removed.
* Can occur if the user removes mouse or if the skips finish before the mouse was removed.
* Triggered in: `content.js` in `removeIframe()`.

<br>

#### `youtubeHover_playerReady`

* Triggered on: `<body></body>`
* Triggered after an iframe is added and a Youtube Player object is created from the Iframe.
* Signals that the `YouTubeHovePlayer` object is ready for use.
* Triggered in: `controllers/default.js` in `YouTubeHover_onPlayerReady()`.


<br>

#### `finished-skipping`
* Triggered on: `<body></body>`
* Triggered if skips end before `mouseleave`.
* Triggered in: `controllers/skipIntervals.js`.


<br>

#### `youtubeHover_delayFinished`
* Triggered on: `<body></body>`
* Triggered when delay finishes after hovering over a thumbnail.
* Triggered in: `content.js`.
