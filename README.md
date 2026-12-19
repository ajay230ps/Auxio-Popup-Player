# Auxio Popup Player

A lightweight, standalone translucent popup audio player for Android. Designed to play audio files opened directly from file managers or other apps—without launching a full music library or cluttering your app drawer.

Built on top of **Media3 (ExoPlayer)** and Auxio's custom **FFmpeg** decoder extension, it plays lossless and high-res formats right out of the box.

---

## Features

- **Instant Popup Overlay:** Opens as a floating Material 3 card over your current app; tap outside to dismiss.
- **No App Drawer Clutter:** Registers only as an audio file handler (`ACTION_VIEW`) so it stays out of your launcher and appears only when opening audio files.
- **Lossless & Extended Codec Support:**
  - **ALAC & FLAC** decoded natively via Media3's FFmpeg extension.
  - **MP3, AAC, OGG, Opus, WAV, MKA** and hardware-accelerated formats (including **AC3/EAC3** where supported by the device).
- **Background Playback Toggle:** Tap the headphones button to keep audio playing in the background via a foreground `MediaSession` notification with artwork, seekbar, lock screen, and headset controls.
- **Metadata & Cover Art:** Reads embedded cover art and tags (title, artist, album) with automatic fallback to the filename.
- **Adaptive Phone & Tablet Layout:** Full-width on phones and tablet portrait; centered at 50% width in tablet landscape.
- **System Theme:** Automatically follows Android's Light and Dark mode with a fixed Pixel Blue accent.

---

## Usage

1. Install the APK (`com.ajay.auxiopopup`).
2. Open any audio file from your file manager (or any app that sends audio intents).
3. Choose **Auxio Popup Player** from the *"Open with"* chooser (and optionally set it as your default handler).
4. Tap the **headphones icon** if you want playback to continue after closing the popup.

> **Note:** Because there is no launcher icon, manage permissions or uninstall the app via **Settings → Apps → Auxio Popup Player**.

---

## Building

This project uses the vendored Media3 + FFmpeg submodule (`OxygenCobalt/media`).

```bash
git submodule update --init --recursive
./gradlew :popup:assembleRelease
```

You can also trigger signed Release or Debug builds directly from the **Actions** tab on GitHub.

---

## Credits & License

- Built upon the music player and Media3/FFmpeg setup from [Auxio](https://github.com/OxygenCobalt/Auxio) by [OxygenCobalt](https://github.com/OxygenCobalt).
- Licensed under the **GNU General Public License v3.0 (GPLv3)** — see the [LICENSE](LICENSE) file for details.
