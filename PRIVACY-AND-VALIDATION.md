# Public-release privacy and validation notes

Package: **0.3.24**, prepared 22 December 2026.

## Privacy changes

- Removed installation-specific Wi-Fi MACs, AP UUID, hostname, operator callsign and saved SSID examples from distributed code and tests.
- Hardware identities are discovered during first-time setup and written only on the installing Pi. Source code no longer contains the original adapter identities.
- Uploads default to disabled and N0CALL; the placeholder cannot be enabled. Unit tests use synthetic station identities with mocked network operations.
- Removed the original flight serial/comparison narrative from the embedded guide. Retained only generic descriptions.
- Excluded configured NetworkManager profiles, hardware/settings JSON, credentials, SSH material, reception databases, CSV/GPX/JSONL flight exports, runtime logs, backups, private recordings, screenshots and remote-management software.
- Public default SSID/subnet, default receiving frequencies, upstream project URLs, GPL author attribution, synthetic test MACs and reserved fixture UUIDs remain intentionally.

The dashboard still displays the installing Pi's MAC addresses locally. This is useful for field troubleshooting; it does not mean those addresses were included in this download or sent as receiver positions to SondeHub. A configured device can contain private information and is not a redistribution source.

## Checks performed

- **135 offline regression tests passed**, covering receiver/scanner behavior, field UI, upload logic, Wi-Fi binding/forgetting, SDR recovery targeting, public hardware validation, AP activation rollback, setup identity generation and disabled-upload defaults.
- Python compilation and Bash syntax checks passed.
- Fresh package scanned for the original identifiers and common credential/key formats; only intended synthetic adapter/UUID values remain. Archive contents checked for runtime data and private artifacts.
- Source and documentation checksums are included in SHA256SUMS.

## Validation limits

The existing 0.3.10 receiver code has been exercised on the original field Pi. The new **public fresh-install workflow has not been run end-to-end on a Pi or a blank microSD**. Offline mocks do not verify Wi-Fi driver compatibility, USB power quality, decoder compilation on that hardware, phone rendering or live radio reception. Use a spare card and retain the known-working installation.

An intermittent SDR stall was mitigated by detection/recovery; its hardware cause has not been conclusively identified. This package does not promise arbitrary power-loss safety. Direct SondeHub weather uploads are removed; DFM/RS41 decoding and coordinates remain local. APRS-IS socket writes do not establish downstream map ingestion.

The release-signing public key and its fingerprint are intentionally public. Private signing keys/passwords are never included. Signed-channel publication requires a publisher signature; device enrollment and RF validation remain device-side checks.

Retention remains disabled by default. Enabled cleanup deletes eligible active database receptions and linked upload/validation payloads; it does not securely erase SD blocks or purge existing backups, notes or diagnostic logs. Power controls use the existing local-dashboard/CSRF model and a narrow root broker. Keep the dashboard on a trusted network.

Wi-Fi recovery inspects local current-boot journals, but stores/displays only fixed reasons and counters; it does not publish raw journal content. Recovery thresholds are fault evidence, not Internet connectivity or client count. Limits are scoped to the broker lifetime.

Upstream USB recovery in 0.3.23 is restricted to the installing device's configured upstream MAC and the public AE6000 USB model identifiers. No installation MAC, SSID, captured journal or credentials are embedded in distributed source. Locally observed working SSIDs are kept only in broker memory for authentication-failure filtering. No external connectivity probe is added. Hardware effectiveness of USB reset remains unverified.

0.3.23 adds a local-gateway-only neighbour probe; it does not contact external connectivity-test services. Recovery history holds at most 60 fixed records under the root-owned updater state directory. Runtime IP/MAC data is local dashboard information, not public source. CPU/temperature/power reads use bounded background sampling and do not provide calibrated USB supply or battery measurements.

The optional existing stock auto_rx UDP uploader can check the official upstream release endpoint from the Updates page. Only release metadata is requested during checks; station configuration is not sent to GitHub. Upgrading leaves the main receiver pipeline and its local history unchanged. Upstream package retrieval is separate from the signed PiSonde application channel.
