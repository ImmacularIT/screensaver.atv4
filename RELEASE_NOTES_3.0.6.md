## Aerial 3.0.6 — Stable HTTPS playback repair

Confirmed working on NVIDIA SHIELD Android TV 11 with Kodi 21.2 Omega by the fork maintainer on December 9, 2026.

- Restores secure streaming with Apple Root CA trust and no certificate verification bypass.
- Fixes the UTF-8 CA bundle installation error encountered on Kodi 21.2.
- Preserves the existing trust store, settings, 124 scenes and 586 video URLs.
- Adds opt-in, reversible certificate configuration, download recovery, playback failure handling and catalog fallback.
- 24 regression tests, an exact Kodi 21.2 CA bundle integration test and a live Apple TLS handshake.

### Install

Download the **screensaver.atv4-3.0.6.zip** asset below, then choose Add-ons → Install from zip file in Kodi. Install over the old version.

For certificate errors, open Aerial settings → Apple HTTPS certificate → Configure Apple certificate for Kodi streaming. Accept the warning only if you wish to extend Kodi-wide CA trust, confirm success, fully quit and restart Kodi, then preview Aerial. If already configured and working, no repeat setup is needed.

[Full certificate setup, troubleshooting and removal instructions](https://github.com/ImmacularIT/screensaver.atv4/blob/v3.0.6/README.md#apple-https-certificate-setup-kodi-212--nvidia-shield).

This is a release of the ImmacularIT fork, not a submission to the official Kodi repository. Other platforms and every URL/format have not been individually verified.
