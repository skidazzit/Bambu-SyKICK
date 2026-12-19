# Bambu SyKICK v1.7.3 — 1.75 AMOLED

Hardware: Waveshare ESP32-S3 Touch AMOLED 1.75 (466×466).
The 2.8C LCD remains on its existing v1.6.2 firmware.

## Changes

- Fix cloud verification-code reuse and improve 2FA response handling.
- Track cloud REST authentication separately from the live MQTT connection.
- Remove cloud cover downloads and replace the optional cover page with Home Assistant cover art.
- Configure the Home Assistant server, image entity and access token in Web Config. Save and restart to apply.
- Check for cover changes during printing and after reconnecting without repeatedly downloading unchanged images.
- Retain the local MQTT printer connection and previous menu and battery improvements.

## Install

Use the [web installer](https://skidazzit.github.io/Bambu-SyKICK/flash/) and select Stable v1.7.3 (1.75 AMOLED). For an existing device, use the matching OTA update to retain settings; factory flashing may erase them.

- Full image: `printsphere_full-v1.7.3.bin`
- OTA image: `printsphere_ota-v1.7.3.bin`
- Rollback: archived v1.7.2 full and OTA images.

The owner confirmed that the tested branch (e636384) was working on their device. The release workflow builds the same source with the new version and checks the firmware images. The packaged release itself has not been tested on hardware.

## Attribution

Bambu SyKICK is a non-commercial derivative of PrintSphere by Cpt_Kirk. It is distributed under the Federation Non-Commercial License v1.1; see the included LICENSE.
