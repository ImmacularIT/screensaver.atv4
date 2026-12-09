# screensaver.atv4

## Apple Aerial screensavers for Kodi 19 (Matrix) and later

### 3.0.6 certificate installer fix

Kodi 21.2's default CA file contains UTF-8 certificate names, including NetLock Arany (Class Gold) Főtanúsítvány at the exact location of the reported ASCII decoding error. The installer now loads PEM files directly through OpenSSL, preserves every original byte, verifies the combined trust anchors equal the original anchors plus the fingerprint-verified Apple root, and avoids adding a duplicate root. Install 3.0.6 over 3.0.5 and retry the same certificate configuration action.

### 3.0.5 certificate repair for Kodi 21.2 (Omega)

A Shield log confirmed cURL error 60 and Python certificate issuer verification failure at sylvan.apple.com. The included Apple Root CA matches Apple's published SHA-256 fingerprint. Python uses this root only for HTTPS requests to sylvan.apple.com and rejects cross-host or insecure redirects. Other hosts retain their normal trust handling.

For video streaming, open Aerial settings > General Settings > Apple HTTPS certificate > Configure Apple certificate for Kodi streaming. Read and accept the explicit warning if desired. Setup first performs a verified TLS handshake with sylvan.apple.com; if it fails, it makes no configuration changes. It then copies Kodi's built-in CA bundle, adds the verified Apple root, saves the result under userdata/aerial-cacerts.pem, and configures network/catrustfile in advancedsettings.xml. This extends trust across Kodi, not the Android OS. A pre-existing unrelated custom CA bundle is not overwritten. Existing XML is backed up and settings preserved. Fully exit and restart Kodi. Preview Aerial. To undo, select Remove Apple certificate configuration and restart, or manually remove the aerial-cacerts.pem catrustfile entry. Backups are in userdata.

The root is a private Apple trust anchor; Kodi-wide configuration is opt-in. No TLS verification is disabled. See resources/certs/README.txt for certificate provenance. Actual streaming and the old manifest's availability still require a device test.

### 3.0.4 repair for Kodi 21.2 (Omega)

The original 124-scene catalog is unchanged. The add-on now preserves HTTPS URLs, keeps certificate verification enabled, and falls back to the bundled catalog if the optional Apple refresh fails. The refresh still uses the original tvOS 15 endpoint over HTTPS; the endpoint's current availability is unverified.

If all Apple streams fail, enable Kodi debug logging, preview Aerial, and inspect kodi.log for the [Aerial] messages and curl error 60 (certificate trust), HTTP 404/403, or timeouts. First check the device clock and update the OS/Kodi trusted CA store. On Kodi 21.2 a custom CA bundle can be configured through the documented network/catrustfile advanced setting if needed. See [Kodi SSL certificates](https://kodi.wiki/view/SSL_certificates), [advancedsettings.xml](https://kodi.wiki/view/Advancedsettings.xml#network), and [Apple Public PKI](https://www.apple.com/certificateauthority/public/). Preserve the existing CA bundle and add only a verified official root matching the actual server chain; do not disable certificate checks. Python downloads also depend on Python's trusted CA store. No trust store is modified without explicit opt-in.

For initial testing, disable the optional Apple catalog refresh and local-files-only mode, use 1080p H.264, and preview the screensaver. Then test HEVC, 4K and HDR separately. If streaming still fails, report the platform, Kodi version and relevant debug log. Do not post passwords or private media paths.

Live Apple connectivity and playback on a real Kodi 21.2 device have not yet been verified. This is a repair candidate, not a confirmed device-tested release.

To build an installable ZIP from this checkout, run `python tools/build_zip.py`. The output is `dist/screensaver.atv4-3.0.6.zip`. Run `python -m unittest discover -s tests -v` for offline regression tests.


This addon adds the Apple Aerial screensavers to Kodi Entertainment Center. It can be installed via the Kodi official repository.

## Plugin Features

- JSON-based video playlist fetching and playback
  - Custom JSON by default to include all scenes Apple ever published
  - Configurable to download the latest Apple JSON on each run
- Display Power Management Signaling (DPMS) configurable
  - When the display is supposed to go to sleep, pause/stop the Aerials video and turn the display off or put it into standby via HDMI CEC
- Choose from playback of:
  - HEVC H.265 or AVC H.264 codec (H.264 default)
  - 4K or 1080p resolution (1080p default)
  - High Dynamic Range (HDR) Dolby Vision or Standard Dynamic Range (SDR default)
- Filtering of videos by location/scene
- Offline caching of selected video quality
  - Download location by location or all at once
  - Full offline mode to prevent all network calls, using only local videos and JSON
  - Checksum validation to prevent unnecessary re-downloading of cached videos
- Custom JSON file count and gigabytes per quality level:
  - H.264 1080P SDR: 122 files, 39.4GB
  - H.265 1080P SDR: 116 files, 24.5GB
  - H.265 1080P HDR: 116 files, 37.8GB
  - H.265 4K SDR: 116 files, 48.9GB
  - H.265 4K HDR: 116 files, 75.3GB

## Aerials History
- When the Apple TV first came out with Aerials screensavers, Apple published a [V1 JSON manifest](http://a1.phobos.apple.com/us/r1000/000/Features/atv/AutumnResources/videos/entries.json) with all the different videos. Locations featured San Francisco, New York, China, Hong Kong, Greenland, Dubai, Los Angeles, and others. They were published in 1080p H.264 format
  - This JSON also included a `timeOfDay` key indicating if the video was shot during the day or night 
  - Later on, Apple changed the URL to a [V2 JSON manifest](http://a1.v2.phobos.apple.com.edgesuite.net/us/r1000/000/Features/atv/AutumnResources/videos/entries.json). As of March 2021, V1 and V2 contents are identical
- Later on in October 2018, Apple published a large refresh of Aerials in 4K resolution with HDR color space and in a more modern H.265 "HEVC" codec. 
  - While this included re-colored, extended versions of some of the original set of videos, it also retired others.
- Through the rest of 2018 and up until the beginning of 2020, Apple continued to release new 4K HDR Aerials scenes. 20+ underwater vistas, new scenes from existing locations, and globe-spanning shots from the International Space Station are all now included.
- At some point, Apple started vending the JSON manifest at a [new URL](https://sylvan.apple.com/Aerials/resources.tar) and bundled into a tarball `resources.tar`. (Thanks to the [other](https://github.com/JohnCoates/Aerial/issues/463#issuecomment-423128752) big Aerials project for this)
  - As part of this update, Apple removed the `timeOfDay` key so this plugin's filtering based on time of day is no longer possible without manually adding JSON keys for each scene
  - The new JSON contained new URLs for the original videos, possibly behind a Content Delivery Network (CDN). For example, a Greenland video's URL changed from http://a1.phobos.apple.com/us/r1000/000/Features/atv/AutumnResources/videos/comp_GL_G004_C010_v03_6Mbps.mov to http://a1.v2.phobos.apple.com.edgesuite.net/us/r1000/000/Features/atv/AutumnResources/videos/comp_GL_G004_C010_v03_6Mbps.mov (adding `.v2` and `.edgesuite.net`)
- [Benjamin Mayo](https://github.com/benjaminmayo) published a [Google Doc](https://docs.google.com/spreadsheets/d/1bboTohF06r-fafrImTExAPqM9m6h2m2lgJyAkQuYVJI/edit?usp=sharing) with a historical record of all the Aerials videos and links to all their different variants (H264, HDR, 4K, etc.) and also hosts a [website](https://bzamayo.com/watch-all-the-apple-tv-aerial-video-screensavers) for streaming all the different options
  - Videos added to Apple's catalog after January 2020 don't seem to be reflected here, as of January 2022
- Apple started appending the tvOS version number to the URL of the tarball, so as of 2022-01-01 and tvOS 15 [this URL](https://sylvan.apple.com/Aerials/resources-15.tar) is the link to get the latest `entries.json`

# Screenshots

![Screenshot1](https://raw.githubusercontent.com/enen92/screensaver.atv4/master/resources/screenshots/screenshot-01.jpg)

![Screenshot2](https://raw.githubusercontent.com/enen92/screensaver.atv4/master/resources/screenshots/screenshot-02.jpg)

![Screenshot3](https://raw.githubusercontent.com/enen92/screensaver.atv4/master/resources/screenshots/screenshot-03.jpg)

![Screenshot4](https://raw.githubusercontent.com/enen92/screensaver.atv4/master/resources/screenshots/screenshot-04.jpg)

