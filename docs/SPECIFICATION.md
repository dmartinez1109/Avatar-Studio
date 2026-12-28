# Avatar Studio — Product specification

## Goal
Let streamers present an animated face driven by their microphone through a dedicated avatar window compatible with OBS on Windows 64-bit.

## Free edition — acceptance criteria

- A fresh launch requires no account or subscription. Microphone starts off.
- The user can choose from 159 free avatars, search, favorite, upload a permitted local image, or restore a hidden face.
- With voice input selected, speech drives the mouth. Pauses close the mouth. Blinking and reactions remain available. After a device reconnect the user can recover microphone input.
- Eight core live reactions are available. The app offers simple and advanced controls and a compact dashboard.
- The separate avatar window supports transparent OBS capture. Changes committed via Go live affect it, while private previews leave it unchanged.
- The 14 premium character demos and additional paid actions are clearly labeled and remain in the control window. No checkout or paid live entitlement is available.
- Existing compatible local settings migrate safely and backups are available. A user can test the mic and avatar before streaming.

## Owner edition

Keep the Owner package and application source in a separate private development location. Do not attach them to the public download repository. The current offline edition split is a preview restriction, not robust copy protection.

## Validation and release

- Run automated regression checks for layout, avatar selection, microphone signal response, premium restrictions, and version handling.
- Test a clean installation and an upgrade on Windows 64-bit. Capture the separate avatar window with OBS while recording actual speech and gameplay.
- Verify transparent capture and audio sync, microphone reconnect, application restart, and privacy of previews.
- Review rights for media and branding before distributing the app. Confirm package checksums and note signing status.
- Use semantic versions: 1.0.1 for fixes, 1.1.0 for new compatible features, and 2.0.0 for breaking changes.
- Keep changes, known issues, and validation results in the release notes.

## Feedback

GitHub Issues will collect bug reports and feature ideas. Avoid posting personal photos, private recordings or backups in issue attachments. In 1.0.1, Home and Settings > Help provide three discoverable buttons that open the official report, suggestion and issue-list pages. The app must not submit diagnostic data or private information automatically. Posting requires signing in to GitHub in the browser. A prominent Join Discord button on Home and shortcuts in the sidebar and Help open the official community invite without transmitting app data.
