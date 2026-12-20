# U-NEXT for Fushi

Experimental Aniyomi-compatible video extension project for Fushi.

## Status

This repository is being initialized. Playback integration is **not yet implemented**.

The project will only implement capabilities that U-NEXT explicitly permits for third-party clients. A paid U-NEXT subscription alone does not grant permission to extract protected streams or bypass platform controls.

## Integration boundary

- Allowed direction: public/partner-authorized catalog and metadata access, and an officially documented playback handoff or licensed integration.
- Not allowed: DRM/Widevine circumvention, extracting private session or playback tokens, spoofing the official app, bypassing regional/device restrictions, or redistributing protected media.
- If U-NEXT requires its official app for playback and offers no authorized third-party playback interface, this extension will provide only permitted discovery/metadata and link users to the official app/site.

## Planned work

1. Confirm the current Fushi/An yomi extension API and supported video-source interfaces.
2. Identify U-NEXT's published third-party/partner integration terms and technical documentation.
3. Implement only documented, permitted functionality.
4. Add automated build and release workflows after the source compiles against the supported API.
5. Document limitations and test steps.

## Build

Build instructions will be added once the extension module and its compatible upstream API version are established.
