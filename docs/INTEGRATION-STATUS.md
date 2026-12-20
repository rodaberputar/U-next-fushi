# U-NEXT integration feasibility

Research date: 2026-12-20

## Findings confirmed from public U-NEXT help pages

- U-NEXT says smartphone/tablet viewing requires the official U-NEXT app: https://help.unext.jp/guide/detail/original-app
- U-NEXT's official download feature is documented for iPhone/iPad and Android app users, and requires the app: https://help.unext.jp/guide/detail/what-is-download-function
- U-NEXT publishes a supported-device list, including PCs and selected connected devices: https://help.unext.jp/guide/detail/supported-devices
- U-NEXT documents browser-based viewing for certain live streams only on listed browsers/devices: https://help.unext.jp/guide/detail/supported-devices-of-live-distribution

These help pages do **not** document a public third-party playback SDK, content API, or a license-server integration for independent players. That is a statement about the documentation found in this research, not proof that no private partner program exists.

## Fushi integration target

Fushi's documented online-video extension path is the Aniyomi extension ecosystem hosted through its Mihon runtime. A source is packaged as an Aniyomi-compatible APK and uses the anime-source API. Fushi routes resolved video URLs and required request headers to its existing media_kit/libmpv player.

Upstream architecture references:
- https://github.com/hajisensai/Fushi/blob/develop/docs/agent/online-sources.md
- https://github.com/hajisensai/Fushi/blob/develop/docs/specs/2026-09-19-video-extension-design.md

## Current conclusion

**Internal playback is blocked pending explicit U-NEXT authorization and technical documentation.** The public help material currently found directs mobile users to the official app and does not provide the third-party playback/DRM contract that Fushi would need.

A normal Aniyomi source can describe catalog entries and resolve ordinary media URLs. That does not make it a lawful or technically sufficient integration for protected U-NEXT streams. A Widevine-capable player alone is insufficient: the service must authorize the client and provide the supported DRM/license configuration.

## What would unblock implementation

At least one of the following, provided by U-NEXT or an authorized partner:

1. Written permission for a third-party client to access the relevant catalog and playback service.
2. Published API/SDK documentation and credentials intended for that client.
3. The approved DRM system requirements: license endpoint, client/device registration, robustness/security requirements, request authentication, and supported platform list.
4. Confirmation whether playback in Fushi's embedded player is permitted, or whether only official-app/browser handoff is allowed.

Until then, do not implement:
- reverse-engineered private APIs or undocumented playback endpoints;
- automated sign-in or cookie/session harvesting;
- app/device impersonation;
- DRM decryption, license spoofing, or protected stream extraction;
- region/device restriction circumvention.

## Safe fallback

If U-NEXT confirms there is no third-party playback path, the project can still evaluate a minimal source that exposes only information available through permitted public interfaces and opens the official U-NEXT page/app for playback. Even catalog scraping must be checked against U-NEXT's terms before implementation.

## Next engineering steps

- Keep the extension module unimplemented until the official integration gate is satisfied.
- Pin the Fushi-compatible Aniyomi API revision and reproduce the upstream build workflow.
- Once authorization exists, implement only the approved methods and test against Fushi on Android / Windows / macOS.
