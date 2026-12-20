# U-NEXT for Fushi

Research and implementation workspace for a U-NEXT source that can integrate with Fushi's existing online-video extension system.

## Current status

- Repository initialized; technical feasibility is being evaluated.
- Fushi online video sources use the Mihon/ Ani yomi extension runtime (Aniyomi APK extensions), not a standalone Flutter plugin API.
- Fushi supports Android, Windows and macOS for this extension path; iOS and Linux do not host it.
- No U-NEXT playback implementation or working APK is available yet.

## Intended integration

The target, if U-NEXT permits it, is:

1. A Fushi-compatible Aniyomi video-source extension.
2. Catalog/search/detail functionality using documented and permitted interfaces.
3. Playback handed to Fushi's existing video player only when U-NEXT provides an authorized third-party playback route and the required DRM/license integration.

## Compliance boundary

A U-NEXT subscription does not by itself authorize third-party extraction or playback of protected streams.

This project will not:
- bypass Widevine or other DRM;
- extract, replay, or share private session/playback tokens;
- impersonate the official U-NEXT app or defeat device / regional restrictions;
- decrypt, download, or redistribute protected content outside U-NEXT's authorized flow.

If U-NEXT only authorizes playback in its official app and does not offer a partner integration for third-party players, this project will stop at permitted catalog metadata and/or an official-app handoff. It will not claim that Fushi can play protected U-NEXT video internally.

## Next gates

1. Verify current Fushi extension ABI and build conventions against upstream.
2. Locate U-NEXT's official partner/API/DRM integration documentation or obtain written confirmation from U-NEXT.
3. Implement only the documented surface.
4. Add CI builds and releases after the extension compiles and passes tests.

## Upstream references

- [Fushi](https://github.com/hajisensai/Fushi)
- [Fushi online-source architecture](https://github.com/hajisensai/Fushi/blob/develop/docs/agent/online-sources.md)
- [Fushi video-extension design](https://github.com/hajisensai/Fushi/blob/develop/docs/specs/2026-09-19-video-extension-design.md)
- [Aniyomi](https://github.com/aniyomiorg/aniyomi)

Build instructions will be added after the compatible upstream extension API revision is pinned.
