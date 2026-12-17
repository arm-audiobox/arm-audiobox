# HiBy R1 Squeezelite

Portable local playback, LMS streaming, WireGuard access to your home LMS, direct TIDAL/Qobuz integration, and AirPlay reception.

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

## Languages

The interface supports **English, German, Czech, Russian, Ukrainian, Simplified Chinese, Japanese, Spanish, Brazilian Portuguese, Italian, Dutch, French, Norwegian, and Polish**.

By default, it follows the language selected on the R1. Choose a separate language under **Streaming → Squeezelite → Language**, or select **Automatic** to follow the device again. LMS menu text and music metadata remain supplied by the server.


## Latest release — dev2.8-coverfix

**`hiby_r1-squeezelite-dev2.8-coverfix.zip` — HiBy R1 only.**

- [Firmware ZIP](hiby_r1-squeezelite-dev2.8-coverfix.zip)

### New in dev2.8-coverfix

- Dashboard Coverfix

### New in dev2.8

- Enlarged the LMS address field to a minimum height of **76 pixels**, with a **32-pixel font**.
- Retains the other functions of the cleaned dev2.7.

### Retained from dev2.7

- **macOS Music artwork:** PNG covers are now accepted alongside JPEG covers.
- **Sender identification:** the status reads **Connected from** followed by the sender hostname, or its IP address when no hostname is available. Name lookup runs in the background.
- **Stable receiver identity:** select **HiBy R1-XXXXXX** on the sender. The suffix comes from the R1 Wi-Fi hardware address and stays the same across receiver restarts and firmware updates. The tested R1 appears as **HiBy R1-191D19**.
- **iPhone reconnection:** a fresh receiver identity avoided the old entry that the test iPhone would no longer connect to. The installed update was tested with audible iPhone playback. An old cached **HiBy R1** entry may remain visible on the iPhone; use the new entry.
- Retains the iPhone play/pause-symbol and elapsed-time fixes from dev2.6. WireGuard remains included; Tailscale is absent from the current release.

## Version history — newest first

| Version | Changes |
| --- | --- |
| **dev2.8-coverfix** | Dashboard Coverfix. |
| **dev2.8** | Enlarged the LMS address field (32-pixel font, 76-pixel minimum height). |
| **dev2.7** | Added macOS Music PNG covers, **Connected from** with hostname/IP fallback, and stable device-specific AirPlay receiver names. Confirmed iPhone audio with the installed update. |
| **dev2.6** | Corrected the AirPlay play/pause icon and elapsed-time clock using the iPhone playback-state messages. |
| **dev2.5** | Added AirPlay previous, play/pause and next controls, including system-assigned physical transport actions. |
| **dev2.4** | Added AirPlay covers, title/artist/album, elapsed and total time, optional album track position, audio-format information and measured AirPlay transport bitrate. |
| **dev2.3** | Moved Squeezelite and its settings from **Wireless** to **Streaming**. |
| **dev2.2** | Added direct TIDAL and Qobuz integration using privately supplied compatible app credentials, without LMS or a switch to the separate original-player mode. |
| **dev2.1-vpn** | Added WireGuard modules for kernel 4.4.94-sonix, profile import and manual VPN connection. Follow-up builds added profile browsing, the compatible wg tool, LMS hostnames/custom HTTP ports, and the preset lms.lan. |
| **dev2.1** | Added LMS metadata, artwork, time, playback controls, shuffle and repeat to the pull-down control centre. |
| **dev2.0** | Combined the earlier playback-view, artwork, queue and Matrix-logo work with automatic language selection and all fourteen languages. |
| **dev1.1** | Added fourteen languages, automatic selection from the R1 language, and a separately saved language override. |
| **dev1** | Initial Squeezelite integration: player start/stop, server-driven LMS browsing, metadata, transport controls and physical-button support. The renamed package received the green Matrix boot logo. |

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
- AirPlay reception with cover, title, artist, album, elapsed time and sender hostname/IP.
- AirPlay previous, play/pause and next controls; physical buttons follow their system assignments.
- Direct TIDAL and Qobuz integration using separately supplied private app credentials.
- **WireGuard VPN** with client-profile import and manual connect/disconnect.
- LMS hostnames or IPv4 addresses with optional HTTP ports.
- Separate original-player mode, accessed through a reboot.
- Green HiBy boot logo with a Matrix background and **“powered by squeezelite”**.

PCM, FLAC, MP3, and Ogg Vorbis are supported directly by the bundled Squeezelite client. Other formats require suitable server-side transcoding.

## Firmware installation

### Before you begin

You need a **HiBy R1**, a microSD card, and the firmware ZIP linked above. Charge the battery to **more than 30%** and back up any important files and settings.

### Install the update

1. Download and extract **`hiby_r1-squeezelite-dev2.8.zip`**.
2. Locate the included **`r1.upt`** file.
3. Copy `r1.upt` to the **root directory** of the microSD card, not into a folder.
4. Keep the filename exactly **`r1.upt`**. The ZIP package name and the update filename are different.
5. Insert the card into the R1.
6. Open **Settings → System → Firmware update → Update from SD card**. Menu labels may vary with the installed version and language.
7. Confirm the update and wait for installation and the restart to finish. Do not remove the card or interrupt power during the update.
8. Check the firmware information: it should show **`hiby_r1-squeezelite-dev2.8`**.

### First Squeezelite setup

1. Connect the R1 to Wi-Fi.
2. Make sure your LMS server is running and reachable from that network.
3. Open **Streaming → Squeezelite**.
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
2. Open **Streaming → Squeezelite → WireGuard VPN**.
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

## Direct TIDAL and Qobuz

Open the service in **Streaming**. These integrations run directly on the R1; they do not require LMS or a switch to the separate original-player mode.

Compatible app credentials must be supplied privately. You also need your own service account and subscription. Follow [Private service setup (PRIVATE-PROVIDERS-EN.md inside the firmware ZIP)](hiby_r1-squeezelite-dev2.8.zip). Personal app credentials, account sessions and VPN profiles are excluded from public downloads.

Earlier tests verified TIDAL app authorisation up to the pending-user-authorisation stage and a Qobuz catalog response. These checks do **not** establish complete TIDAL/Qobuz audio playback.

## AirPlay

1. Connect the sender and R1 to a network that permits communication between them.
2. Enable **Wireless → AirPlay** on the R1.
3. Select **HiBy R1-XXXXXX** in the sender's AirPlay output list and start music. On macOS, use the output selector in the Music app.

The page displays artwork, title, artist, album, elapsed/total time and format information when supplied by the sender. Optional track number/count refer to the album fields sent by the source; they are not a browsable iPhone queue.

**Previous**, **Play/Pause** and **Next** are available when the sender exposes remote controls. Physical buttons follow the actions already assigned in the R1 system settings. Playback-state messages keep the icon and elapsed clock in step with pause/resume.

The **≈ bitrate** is the measured AirPlay transport rate, not the bitrate or resolution of the original Apple Music file. The **Connected from** line prefers a reverse-DNS hostname and falls back to the sender IP.

The old generic receiver entry may remain cached on a sender. The new device-specific name avoids reusing that entry; it does not clear or repair the iPhone's internal AirPlay cache. When AirPlay is switched off, the receiver process exits and its network service is withdrawn. A cached row on the iPhone alone does not mean the R1 is still listening.

## Tests and current limits

The build report covers firmware integrity, the unchanged kernel, absence of Tailscale payloads, WireGuard/Squeezelite binary checks, MIPS/QEMU compatibility, protocol/metadata tests, and interface checks in all fourteen languages.

The latest hardware report records audible iPhone playback on the installed dev2.7 update, with cover, progress and sender hostname visible. The final connection showed enabled transport controls; those buttons were not pressed again in that final connection. Earlier tests exercised AirPlay touch/physical controls and the macOS Music pause/resume display on preceding revisions.

Earlier WireGuard tests verified module loading/unloading, a Dream Machine handshake, LMS DNS lookup and HTTP access. Those checks alone do not prove audio playback from an external hotspot. Simulator, emulator and home-network results are recorded separately from physical listening tests.

Known limits:

- Specialised LMS plugin dialogs are not all supported; LMS authentication is not implemented or validated in this interface.
- The WireGuard page configures one IPv4 peer for LMS access. Stream URLs pointing to other private hosts may need additional routing.
- Full TIDAL/Qobuz audio playback has not been established by the app-authentication/catalog tests.
- Bluetooth/USB output and multiroom synchronisation have not been comprehensively validated.
- The Squeezelite client uses ALSA directly; the integrated player's software sound effects are not applied to LMS audio.
- Battery life, gapless transitions, 2 TB card capacity, analogue line-out behaviour and DAC operation still need dedicated validation with this firmware.

The optional full GUI artwork test uses a private cover fixture, excluded from the source download. Set `R1_MAC_COVER=/path/to/your/mac-cover.png` when running `dev2.7/tests/test-ui.py` after building the host player.

## Source code and licences

The source archive contains the modified player and Squeezelite sources, WireGuard sources, relevant GPL kernel sources, build scripts, configurations, tests and licence files. Each third-party component retains its own licence.
