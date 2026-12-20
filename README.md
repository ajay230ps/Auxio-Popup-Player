<p align="center">
  <img src="assets/auxio_popup_icon.svg" width="112" alt="Auxio Popup Player Icon" />
</p>

<h1 align="center">Auxio Popup Player</h1>

<p align="center">
  A lightweight, standalone translucent popup audio player for Android.<br/>
  Open audio files directly from file managers or other apps—without launching a full music library or cluttering your app drawer.<br/>
  Built on top of <strong>Media3 (ExoPlayer)</strong> and Auxio's custom <strong>FFmpeg</strong> decoder extension for lossless and high-res playback out of the box.
</p>

<p align="center">
  <a href="[https://github.com/ajay230ps/Auxio-Popup-Player/releases](https://github.com/ajay230ps/Auxio-Popup-Player/releases)"><img src="[https://img.shields.io/github/v/release/ajay230ps/Auxio-Popup-Player?label=Release](https://img.shields.io/github/v/release/ajay230ps/Auxio-Popup-Player?label=Release)" alt="Latest Release" /></a>
  <img src="[https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)" alt="Android" />
  <a href="LICENSE"><img src="[https://img.shields.io/badge/License-GPLv3-blue.svg](https://img.shields.io/badge/License-GPLv3-blue.svg)" alt="License: GPLv3" /></a>
</p>

---

## Screenshots

### Phone
<table>
  <tr>
    <th width="50%" align="center">Light</th>
    <th width="50%" align="center">Dark</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/auxiopopup_phone_light.jpg" width="240" alt="Phone Light"/></td>
    <td align="center"><img src="screenshots/auxiopopup_phone_dark.jpg" width="240" alt="Phone Dark"/></td>
  </tr>
  <tr>
    <th width="50%" align="center">Background Playback</th>
    <th width="50%" align="center">Notification</th>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/auxiopopup_phone_background_playback.jpg" width="240" alt="Background Playback"/></td>
    <td align="center"><img src="screenshots/auxiopopup_phone_background_notification.jpg" width="240" alt="Notification"/></td>
  </tr>
</table>

### Tablet
| Portrait | Landscape |
| :---: | :---: |
| <img src="screenshots/auxiopopup_tablet_portrait.jpg" width="260" alt="Tablet Portrait"/> | <img src="screenshots/auxiopopup_tablet_landscape.jpg" width="460" alt="Tablet Landscape"/> |

<details>
<summary><strong>Music Credits (Featured in Screenshots)</strong></summary>

- **Song:** Julius Dreisig & Zeus X Crona - Invisible [NCS Release]  
  Music provided by NoCopyrightSounds  
  Free Download/Stream: [https://ncs.io/invisible](https://ncs.io/invisible)

- **Song:** Amilo - Six Stars  
  Music provided by NoCopyrightSounds  
  Free Download/Stream: [https://ncs.io/sixstars](https://ncs.io/sixstars)

- **Song:** Lost Sky x Chris Linton - Fearless Pt. II [NCS Release]  
  Music provided by NoCopyrightSounds  
  Free Download/Stream: [https://ncs.io/fearless2](https://ncs.io/fearless2)

- **Song:** Lost Sky - Dreams [NCS Release]  
  Music provided by NoCopyrightSounds  
  Free Download/Stream: [https://ncs.io/dreams](https://ncs.io/dreams)

- **Song:** Rival x Cadmium - Seasons (feat. Harley Bird) [NCS Release]  
  Music provided by NoCopyrightSounds  
  Free Download/Stream: [https://ncs.io/seasons](https://ncs.io/seasons)

</details>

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

## Installation & Usage

1. Download the latest `Auxio-Popup-Player-v*.apk` from the [Releases](https://github.com/ajay230ps/Auxio-Popup-Player/releases) page and install it (`com.ajay.auxiopopup`).
2. Open any audio file from your file manager (or any app that sends audio intents).
3. Choose **Auxio Popup Player** from the *"Open with"* chooser (and optionally set it as your default handler).
4. Tap the **headphones icon** if you want playback to continue after closing the popup.

> **Note:** Because there is no launcher icon, manage permissions or uninstall the app via **Settings → Apps → Auxio Popup Player**.

---

## Building

Building locally requires **JDK 21** and `ninja-build` (on Linux) along with the vendored Media3 + FFmpeg repository ([`OxygenCobalt/media`](https://github.com/OxygenCobalt/media)).

```bash
git clone --recurse-submodules https://github.com/OxygenCobalt/media.git media
./gradlew :popup:assembleRelease
```

You can also trigger signed Release or Debug builds directly from the **Actions** tab on GitHub (release builds automatically generate a private Draft Release).

---

## Credits & Acknowledgments

> ### Huge thanks to [OxygenCobalt](https://github.com/OxygenCobalt) — creator of [Auxio](https://github.com/OxygenCobalt/Auxio)
>
> **Auxio Popup Player** exists entirely because of the incredible work behind **[Auxio](https://github.com/OxygenCobalt/Auxio)**.
>
> Auxio is my daily-driver music player, and this standalone popup player is built directly on top of its design language and Media3/FFmpeg playback foundation.
>
> Massive respect and gratitude to **[OxygenCobalt](https://github.com/OxygenCobalt)** for building and maintaining one of the best open-source music players on Android. If you haven't already, please check out and support the original **[Auxio repository](https://github.com/OxygenCobalt/Auxio)**!

---

## License

- Built upon the music player and Media3/FFmpeg setup from [Auxio](https://github.com/OxygenCobalt/Auxio) by [OxygenCobalt](https://github.com/OxygenCobalt).
- Licensed under the **GNU General Public License v3.0 (GPLv3)** — see the [LICENSE](LICENSE) file for details.

---

## Disclaimer

> [!NOTE]
> This project was **entirely vibe-coded** using **Claude AI** and **Gemini AI**. While it has been tested on Android phones and tablets, please review the code or test carefully before relying on it for anything critical.
