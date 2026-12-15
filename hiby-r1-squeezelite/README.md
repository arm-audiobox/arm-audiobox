# HiBy R1 Squeezelite

A small portable music player for local listening, LMS streaming at home, and access to your LMS library through WireGuard when away from home.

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

This firmware project adds Squeezelite integration to the player’s familiar interface, with track information, album artwork, library browsing, queue controls over Wi-Fi, and optional WireGuard access to an LMS server at home.

The list above describes my original goals. It is not a claim that every item has been verified: battery life, 2 TB card compatibility, analogue line-out behaviour, DAC operation, and gapless playback still need dedicated validation with this firmware.

## Version covered by this README

**`hiby_r1-squeezelite-dev2.1-vpn`** — development firmware for the **HiBy R1 only**.

This document covers **dev2.1-vpn**, including the WireGuard updates for profile selection, LMS hostnames, and custom HTTP ports.

- [Download firmware](hiby_r1-squeezelite-dev2.1-vpn-LMS-voreingestellt/hiby_r1-squeezelite-dev2.1-vpn.zip)
- [Download source code](hiby_r1-squeezelite-dev2.1-vpn-LMS-voreingestellt/hiby_r1-squeezelite-dev2.1-vpn-Quellcode.tar.gz)
- [Build and test report](hiby_r1-squeezelite-dev2.1-vpn-LMS-voreingestellt/hiby_r1-squeezelite-dev2.1-vpn-BUILD-REPORT.json)

- [Checksums](hiby_r1-squeezelite-dev2.1-vpn-LMS-voreingestellt/SHA256SUMS)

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
- **WireGuard VPN** with client-profile import and manual connect/disconnect.
- LMS hostnames or IPv4 addresses with optional HTTP ports.
- Separate original-player mode, accessed through a reboot.
- Green HiBy boot logo with a Matrix background and **“powered by squeezelite”**.

PCM, FLAC, MP3, and Ogg Vorbis are supported directly by the bundled Squeezelite client. Other formats require suitable server-side transcoding.

## Firmware installation

### Before you begin

You need a **HiBy R1**, a microSD card, and the firmware ZIP linked above. Charge the battery to **more than 30%** and back up any important files and settings.

### Install the update

1. Download and extract **`hiby_r1-squeezelite-dev2.1-vpn.zip`**.
2. Locate the included **`r1.upt`** file.
3. Copy `r1.upt` to the **root directory** of the microSD card, not into a folder.
4. Keep the filename exactly **`r1.upt`**. The ZIP package name and the update filename are different.
5. Insert the card into the R1.
6. Open **Settings → System → Firmware update → Update from SD card**. Menu labels may vary with the installed version and language.
7. Confirm the update and wait for installation and the restart to finish. Do not remove the card or interrupt power during the update.
8. Check the firmware information: it should show **`hiby_r1-squeezelite-dev2.1-vpn`**.

### First Squeezelite setup

1. Connect the R1 to Wi-Fi.
2. Make sure your LMS server is running and reachable from that network.
3. Open **Wireless → Squeezelite**.
4. Check the server address. The default hostname is **`lms.lan`**, with HTTP port **9000**. Use your own server’s hostname or IPv4 address if needed, for example `192.168.1.10`. The VPN page also accepts an optional HTTP port, for example `lms.lan:9000` or `192.168.1.10:9001`.
5. Enable **Squeezelite**. LMS should list a player named **HiBy R1**.
6. Select music using the LMS menu on the R1 or your usual LMS controller.
7. Open **Now playing** for the normal playback view, artwork, and queue controls.

Start listening at a comfortable, low volume. The player’s hardware volume and LMS software volume both affect the output.

## WireGuard: access your LMS away from home

The R1 needs an internet connection through Wi-Fi, for example a phone hotspot. WireGuard then connects it to your home network so it can reach the LMS server.

### Prepare the server and profile

1. Set up a WireGuard server on your home gateway, such as a **UniFi Dream Machine**.
2. Create a dedicated client profile for the R1 and export it as a **`.conf`** file.
3. Ensure the profile’s **AllowedIPs** includes the home IPv4 address of your LMS. The gateway must permit access from the VPN to that server.
4. If you want to use a hostname such as `lms.lan`, include a reachable home DNS server in the profile. That DNS server must know the hostname, and its IPv4 address must also be covered by AllowedIPs.
5. Copy the `.conf` file to the microSD card. The filename and folder are freely selectable.

### Import and connect on the R1

1. Connect the R1 to Wi-Fi and **stop Squeezelite**.
2. Open **Wireless → Squeezelite → WireGuard VPN**.
3. Select **Import profile**. Browse the microSD card and select your `.conf` file. A fixed `WireGuard/r1.conf` filename is no longer required.
4. Check the LMS address. **`lms.lan`** is preset; you can also enter a hostname or IPv4 address with an optional HTTP port, such as `lms.lan:9000` or `192.168.1.10:9000`.
5. Select **Connect VPN**. Wait for **Connected**: “Waiting for handshake” only means that the interface has been configured, not that the VPN peer has replied.
6. Return to the Squeezelite page, enable the player, and select music as usual.

To disconnect, stop Squeezelite first and then select **Disconnect VPN**. The previous LMS address is restored unless you changed it in the meantime. Connection startup is manual after a reboot; the imported profile remains saved.

### Connection details

- The optional port is the **LMS HTTP port**, normally **9000**, used for control requests, artwork, and queue access. Squeezelite uses the normal **SlimProto port 3483** separately.
- The client supports **one interface and one peer**, using IPv4. This page configures access to the LMS; it is not a general full-tunnel VPN.
- A dedicated host route directs LMS traffic through the tunnel. The normal Wi-Fi default route and system DNS configuration remain unchanged.
- For LMS hostname lookup, a suitable IPv4 DNS server from the profile is queried through the tunnel. Without one, the existing system resolver is used. If lookup fails, try the LMS IPv4 address directly.
- Profile hooks such as `PostUp` and `PreDown` are rejected rather than executed.
- The profile is stored privately on the device. It contains credentials, so remove the microSD copy when it is no longer needed. No personal VPN keys are included in the firmware download.

## Languages

The interface supports **English, German, Czech, Russian, Ukrainian, Simplified Chinese, Japanese, Spanish, Brazilian Portuguese, Italian, Dutch, French, Norwegian, and Polish**.

By default, it follows the language selected on the R1. Choose a separate language under **Wireless → Squeezelite → Language**, or select **Automatic** to follow the device again. LMS menu text and music metadata remain supplied by the server.

## Version history

### Consolidated releases

| Version | Changes |
| --- | --- |
| **dev2.1-vpn** | Added WireGuard modules matching the existing R1 kernel, profile import, and manual VPN connection. Follow-up updates added a microSD profile browser, corrected the `wg` tool for the older kernel, supported LMS hostnames and custom HTTP ports, and preset `lms.lan`. |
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

## What was tested for dev2.1-vpn?

The archived dev2.1 build passed package-integrity checks, a MIPS program-start check with the packaged system libraries, and automated tests for LMS menus, queue selection, shuffle/repeat, and player lifecycle handling.

Language checks covered all fourteen languages, automatic selection, saved overrides, and queue labels. Playback-view and control-centre simulator tests passed in English, German, French, and Japanese.

For the WireGuard updates, loading and unloading the kernel modules and read-only use of the corrected `wg` tool were tested on a physical R1. A handshake with a Dream Machine, DNS lookup of the LMS hostname, and HTTP access to LMS were also verified through the VPN interface.

The linked WireGuard build’s test record does **not** establish successful audio playback over VPN or operation from an external hotspot. Its complete firmware image had not been flashed at the point that report was produced. Tests in the home Wi-Fi do not replace a test from another network.

### Limitations

- Specialised LMS plugin dialogs are not all supported.
- LMS authentication is not implemented or validated in this interface. Custom HTTP ports are supported by the VPN address field.
- The VPN client configures IPv4; IPv6 addresses and networks are not brought up.
- A stream URL pointing to a different private host may require additional routing not configured by this page.
- Bluetooth/USB output and multiroom synchronisation have not been comprehensively validated.
- The audio client uses ALSA directly; the integrated player’s software sound effects are not applied to LMS audio.
- Battery life, gapless transitions, card capacity, and the hardware functions in the original wish list still require dedicated testing.

## Source code and licences

The source archive includes the modified player and Squeezelite sources, WireGuard sources, the relevant GPL kernel source tree, build scripts, configurations, tests, and licence files. Each third-party component retains its own licence; see the files included with the downloads.
