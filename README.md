# Free IPTV Player - Android TV

A lightweight IPTV player for Android TV, Google TV and TV boxes. It reads
standard M3U/M3U8 playlists, plays HLS and progressive streams, and works
entirely with a TV remote.

[![Download APK](https://img.shields.io/badge/Download-Latest%20APK-2ea44f?style=for-the-badge)](https://github.com/aamirpali/freeiptv-player-androidtv/releases/latest)
![Platform](https://img.shields.io/badge/Android-7.0%20to%2014-3DDC84)
![Architecture](https://img.shields.io/badge/ABI-Universal-blue)

---

## What you get

- Live IPTV channels from an M3U/M3U8 playlist
- HLS and normal video streams (`.m3u8`, `.mp4`, `.ts`, `.mkv`, `.webm`)
- Channel list, channel numbers and favourites
- Remote-only controls - no mouse or touchscreen needed
- Automatic update check on launch
- One APK for 32-bit and 64-bit ARM TVs, x86 boxes and emulators
- Works on Android 7.0 (Nougat) up to Android 14

## Requirements

| Item | Value |
|---|---|
| Android version | 7.0 or newer (API 24 - 34) |
| Device | Android TV, Google TV, TV box, phone or tablet |
| Internet | Required for streaming |
| Storage | About 4 MB free |
| Installation | Sideload (not on Play Store) |

## Install on Android TV

### Option 1 - USB drive (easiest)

1. On a PC, download the latest `FreeIPTV-Player-v*.apk` from
   [Releases](https://github.com/aamirpali/freeiptv-player-androidtv/releases/latest).
2. Copy the APK to a USB drive formatted as **FAT32**.
3. Plug the USB drive into the TV.
4. On the TV, open **Settings -> Security & restrictions -> Unknown sources**
   and allow your file manager (or **Downloader**) to install apps.
5. Open the file manager, select the APK and confirm **Install**.
6. Open **Free IPTV Player** from the Apps row on the home screen.

### Option 2 - Downloader app (no USB needed)

1. Install **Downloader** (by AFTVnews) from the Play Store on the TV.
2. Allow **Install unknown apps** for Downloader when asked.
3. Open Downloader and enter the release page address:
   `github.com/aamirpali/freeiptv-player-androidtv/releases/latest`
4. Download the APK and confirm the install.

### Option 3 - ADB (advanced)

With the TV connected over the network and ADB enabled:

```
adb install -r FreeIPTV-Player-v2.0.apk
```

> The app is signed with the same key on every release, so newer versions
> install over older ones without uninstalling.

## First launch

- The channel list loads from the built-in playlist and is saved locally for
  the next start.
- The last watched channel resumes automatically.
- Press **OK** on the remote to open the channel list.
- Use **Up / Down** to change channels.

## Remote controls

| Key | Action |
|---|---|
| Up / Down | Previous / next channel |
| Left / Right | Volume down / up |
| OK | Open the channel list |
| Number keys | Jump directly to a channel (for example `12`) |
| OK in the list | Play the selected channel |
| MENU (short press) | Add or remove the current channel from favourites |
| MENU (hold 0.75 s) or INFO | Check for updates |
| Back | Close the list, or exit the app |

Favourite channels are marked with a star in the list and stored on the device.

## Channel list

- Press **OK** to open the channel list.
- The list shows the channel number, name and group.
- Favourite channels are marked with a star.
- The list closes automatically after a channel is selected.

## Updates

The app checks the newest GitHub release a few seconds after launch. When a
newer version is available it downloads the APK and opens the system installer;
confirm with **OK** on the remote.

To check manually, hold **MENU** for about one second, or press **INFO**.

## Troubleshooting

| Problem | What to do |
|---|---|
| `App not installed` | Uninstall an older copy first, or free some storage |
| `Parse error` | The download is incomplete - download the APK again |
| No channels | Check the internet connection and reopen the app |
| Channel does not play | The stream may be offline or region-restricted - try another channel |
| Update screen does not appear | Allow **Install unknown apps** for Free IPTV Player |
| Remote keys do nothing | Make sure the TV remote is in TV mode, not mouse mode |

## Credits

- Repository:
  [github.com/aamirpali/freeiptv-player-androidtv](https://github.com/aamirpali/freeiptv-player-androidtv)
- Playback: [ExoPlayer](https://github.com/google/ExoPlayer)

## Disclaimer

This is an IPTV **client**. It does not host, store, index or distribute any TV
channels or media. It plays playlists supplied by the user. Users are
responsible for making sure they have the right to access the content they
load, and for following the laws of their country.

The app is provided "as is", without warranty of any kind.
