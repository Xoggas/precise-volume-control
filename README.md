# YouTube Music Precise Volume Control

A Chrome extension for finer volume control on [YouTube Music](https://music.youtube.com). Middle-click the volume icon to shrink the volume slider's range from 100 units to 10, so the whole slider covers volumes 0 to 10 and quiet levels are easy to set precisely. Middle-click again to switch back to 100.

## How it works

The extension injects a content script (`scripts/content.js`) into `https://music.youtube.com/*`. The script listens for a middle click on the player's volume button and toggles the `max` and `aria-valuemax` attributes of `#volume-slider` between `100` and `10`.

## Installation

The extension is not published in the Chrome Web Store. Load it unpacked:

1. Clone or download this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the repository folder (the one containing `manifest.json`).
4. Open or reload YouTube Music.

It is a Manifest V3 extension and requests no permissions.

## Structure

```text
manifest.json        Extension manifest (MV3, version 1.0)
scripts/content.js   Content script that toggles the slider range
images/              Extension icons (16, 32, 48, 128 px)
```

## License

[MIT](LICENSE)
