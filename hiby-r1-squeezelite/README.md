# HiBy R1 Squeezelite

A small portable music player for local listening, LMS streaming at home, and control of your LMS music library.

## Why this project?

Here’s a new project of mine: turning an affordable, ready-made audio player into a portable Squeezelite player.

I wanted something dedicated to music, with physical buttons I could use without taking it out of my pocket. My wish list was:

- A price below **€100**.
- The best possible audio resolution within that budget.
- An analogue headphone output and analogue line output.
- DAC functionality.
- Physical buttons for pocket operation.
- As few distractions as possible.
- A small, handy form factor.
- At least **12 hours of battery life**.
- A microSD slot supporting cards up to **2 TB**.
- A hackable operating system.
- Gapless playback.
- **Squeezelite support for my LMS at home**.

I settled on the **HiBy R1 for €69**.

This firmware project adds Squeezelite integration to the player’s familiar interface, with track information, album artwork, library browsing, and queue controls over Wi-Fi.

The list above describes my original goals. It is not a claim that every item has been verified: battery life, 2 TB card compatibility, analogue line-out behaviour, DAC operation, and gapless playback still need dedicated validation with this firmware.

## Version covered by this README

**`hiby_r1-squeezelite-dev2.1`** — development firmware for the **HiBy R1 only**.

This document describes the standard dev2.1 release, including its features, installation, and version history up to that point.

- [Download firmware](hiby_r1-squeezelite-dev2.1.zip)

## Features

- Squeezelite player registered in LMS as **HiBy R1**.
- Browse the music library using menus supplied by LMS, retaining the server’s ordering.
- Track title, artist, album, elapsed time, duration, and technical details where supplied by LMS.
- Album covers and radio artwork in the normal playback view.
- Elapsed-time display and a **Live** indicator for streams without a known duration.
- LMS queue with direct track selection, shuffle, and repeat controls.
- Playback information and transport controls in the pull-down control centre.
- Physical transport-button support.
- Fourteen interface languages, following the device language automatically unless overridden.
- Separate original-player mode, accessed through a reboot.
- Green HiBy boot logo with a Matrix background and **“powered by squeezelite”**.

PCM, FLAC, MP3, and Ogg Vorbis are supported directly by the bundled Squeezelite client. Other formats require suitable server-side transcoding.

## Firmware installation

### Before you begin

You need a **HiBy R1**, a microSD card, and the firmware ZIP linked above. Charge the battery to **more than 30%** and back up any important files and settings.

### Install the update

1. Download and extract **`hiby_r1-squeezelite-dev2.1.zip`**.
2. Locate the included **`r1.upt`** file.
3. Copy `r1.upt` to the **root directory** of the microSD card, not into a folder.
4. Keep the filename exactly **`r1.upt`**. The ZIP package name and the update filename are different.
5. Insert the card into the R1.
6. Open **Settings → System → Firmware update → Update from SD card**. Menu labels may vary with the installed version and language.
7. Confirm the update and wait for installation and the restart to finish. Do not remove the card or interrupt power during the update.
8. Check the firmware information: it should show **`hiby_r1-squeezelite-dev2.1`**.

### First Squeezelite setup

1. Connect the R1 to Wi-Fi.
2. Make sure your LMS server is running and reachable from that network.
3. Open **Wireless → Squeezelite**.
4. Check the server address. The default hostname is **`lms.lan`**, with HTTP port **9000**. Use your own server’s hostname or IPv4 address if needed, for example `192.168.1.10`. This release uses HTTP port **9000**; custom HTTP ports are not supported by this interface.
5. Enable **Squeezelite**. LMS should list a player named **HiBy R1**.
6. Select music using the LMS menu on the R1 or your usual LMS controller.
7. Open **Now playing** for the normal playback view, artwork, and queue controls.

Start listening at a comfortable, low volume. The player’s hardware volume and LMS software volume both affect the output.

## Languages

The interface supports **English, German, Czech, Russian, Ukrainian, Simplified Chinese, Japanese, Spanish, Brazilian Portuguese, Italian, Dutch, French, Norwegian, and Polish**.

By default, it follows the language selected on the R1. Choose a separate language under **Wireless → Squeezelite → Language**, or select **Automatic** to follow the device again. LMS menu text and music metadata remain supplied by the server.

## Version history

### Consolidated releases

| Version | Changes |
| --- | --- |
| **dev2.1** | Added LMS metadata, artwork, time, playback controls, shuffle, and repeat to the pull-down control centre. |
| **dev2.0** | Combined the earlier queue, artwork, playback-view, and Matrix-logo work with automatic language selection and all fourteen interface languages. |
| **dev1.1** | Added all fourteen languages, automatic device-language following, and a separately saved language override. Based on the initial dev1 feature set. |
| **dev1** | Initial Squeezelite integration with start/stop, LMS discovery as a player, server-driven library browsing, metadata, transport controls, and physical-button support. The renamed package also received the green Matrix boot logo. |

### Early prototype labels

Before the consolidated releases, intermediate builds used the short labels below. These are historical prototype labels, not later releases. Their features were brought together in dev2.0 and are included in dev2.1.

| Prototype | Main addition |
| --- | --- |
| **dev2** | Separate original-player mode alongside the integrated player. |
| **dev3** | LMS title, time, track details, and transport controls in the normal playback view. |
| **dev4** | Album artwork and elapsed-time display for radio streams. |
| **dev5** | LMS queue selection, shuffle, repeat, and Matrix boot artwork. |

## What was tested for dev2.1?

The archived dev2.1 build passed package-integrity checks, a MIPS program-start check with the packaged system libraries, and automated tests for LMS menus, queue selection, shuffle/repeat, and player lifecycle handling.

Language checks covered all fourteen languages, automatic selection, saved overrides, and queue labels. Playback-view and control-centre simulator tests passed in English, German, French, and Japanese.

The dev2.1 build report records **no physical-device boot or audio test for this release**. These software and simulator checks do not establish long-term playback stability, battery life, or acoustic performance.

### Limitations

- Specialised LMS plugin dialogs are not all supported.
- LMS authentication and HTTP ports other than 9000 are not implemented or validated in this interface.
- Bluetooth/USB output and multiroom synchronisation have not been comprehensively validated.
- The audio client uses ALSA directly; the integrated player’s software sound effects are not applied to LMS audio.
- Battery life, gapless transitions, card capacity, and the hardware functions in the original wish list still require dedicated testing.

## Source code and licences

The source archive includes the modified player and Squeezelite sources, build scripts, tests, and licence files. Each third-party component retains its own licence; see the files included with the downloads.
