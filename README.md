# Kulô

<p>
  <a href="https://evitto.github.io/Kulo/"><img src="kulo-button.svg" alt="Open Kulô" width="140" height="44"></a>
  <a href="https://evitto.github.io/Kulo/boil-lab/"><img src="boil-lab-button.svg" alt="Open Boil Lab" width="160" height="44"></a>
  <a href="https://paypal.me/EzraelVitto"><img src="kulo-donate.svg" alt="Donate with PayPal" width="112" height="44"></a>
</p>

A minimalist vector animation app for the browser, centred on boiling lines. *Kulô* is Filipino for "boil".

## What it does
Vector drawing and node editing, fills, vector layers, frame-by-frame timeline, onion skin, playback, and export to GIF, WebM, PNG and project file.

**Boiling** redraws a stroke through a short cycle of noise-deformed versions. Strength, wave size, redraw rate, number of drawings, unevenness, line jump and blobs are set per stroke. Nodes are never moved.

## Boil lab
A separate page for trying boiling and brush settings, in `boil-lab/`. It is not part of the app. Brush animation settings there are proposals, not Kulô features.

## Run
Serve the folder over HTTP (`python3 -m http.server`) and open it. Installable as a PWA.

## Limitations
- Early port: some unused movie, raster, audio and video code from Takure is still in `kulo-core.js` and `index.html`.
- Projects with non-vector layers are not opened and are left unchanged.
- Only tested in headless Chromium, for startup.

## Credits
Derived from [Takure](https://github.com/evitto/Takure). MIT license, see `LICENSE`.
