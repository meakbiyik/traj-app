# TrajApp

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

[MITNC-1.0](LICENSE) applies only to contributions solely owned by Eren Akbiyik. Other contributors retain their existing terms. Separately licensed material remains under its own terms. Earlier grants are unaffected.

A Tauri-React desktop app to manually re-label the noisy GPS data in GoPro videos.

The GoPro GPS data is often noisy and inaccurate. This app allows you to manually re-label the GPS data by clicking on the map and dragging the points around, with the relevant video frame visible. The app will then interpolate the GPS data between the points you clicked on.

![An example view from the app](res/app.png)

## Development

```bash
npm run tauri dev
```

## Build

```bash
npm run tauri build
```
