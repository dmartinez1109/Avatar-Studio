# Avatar Studio • 

![Avatar Studio. One mic. 136 avatars.](images/avatar-studio.jpg)

**Stream in OBS without a webcam.** Pick one of 136 free avatars and talk into your microphone. Your avatar follows your voice in a separate window. No account or subscription required.

**[Download for Windows](https://github.com/dmartinez1109/Avatar-Studio/releases/tag/v1.0-choco)** · **[Watch the YouTube trailer](https://youtu.be/Q9catMypVjo)** · **[Browse 58 screenshots across all 11 tabs](docs/GALLERY.md)**

## Inside Avatar Studio

| [Choose an avatar](images/screens/avatars.png) | [Run your stream](images/screens/dashboard.png) |
| :--- | :--- |
| [![The light theme with the newest avatars at the top](images/screens/avatars.png)](images/screens/avatars.png) | [![The dashboard in dark mode](images/screens/dashboard.png)](images/screens/dashboard.png) |

- **Find a character fast.** The 20 newest free portraits appear first. New profiles start in light mode. Use the upper-right button to switch themes.
- **Tune movement.** For the 36 free portraits, open **Movement → Physics** and use **Test bounce** while adjusting the 12 sliders.
- **Try changes privately.** Both **Try body & face** and **Try wardrobe** start with your selected avatar. . The wardrobe preview adjusts brightness and saturation across the portrait.
- **React while you play.** Set shortcuts for expressions and actions, or use Compact mode to keep favorite controls in reach.

**[Explore every tab in the screenshot gallery →](docs/GALLERY.md)**

## Download and setup

**Download check · December 30, 2026** — Microsoft Defender found no threats in the ZIP or extracted EXE. On VirusTotal, 0 of 60 vendors flagged the ZIP and 2 of 69 flagged the EXE. We’ve requested a review of both detections. **Wait to run the app until they’re resolved.** [View scan reports, file hashes and privacy notes](docs/DOWNLOAD-TRUST.md).

[Download AvatarStudio-LipSync-Update-Windows.zip for 64-bit Windows](https://github.com/dmartinez1109/Avatar-Studio/releases/tag/v1.0-choco) under **Assets**. The Windows executable is unsigned. If you’re upgrading, close Avatar Studio and back up `%APPDATA%\AvatarStudioFreePublic` first.

## Your first stream

1. **Start Avatar Studio.** Right-click the ZIP, choose **Extract All** and run `AvatarStudio-FREE.exe`. Pick a character in **Avatars**.
2. **Connect your mic.** Open **Microphone**, choose your input and run **Automatic setup**. Enable **Lip sync** and set **Mouth movement** above zero. Use **Test mic** to check that the mouth opens when you speak and closes when you pause.
3. **Add the avatar to OBS.** Under **Sources**, click **+ → Game Capture → Capture specific window**. Choose `[AvatarStudio-Avatar.exe] Avatar Studio – Avatar`. Turn **Allow Transparency** on and **Capture Cursor** off.
4. **Check your recording.** Keep the avatar window open. Confirm your mic appears once in the OBS mixer and record a short clip. You should see only your avatar over the game and hear your voice.

[Full Windows and OBS instructions](docs/CHOCO-SETUP.md) · [Troubleshooting](docs/CHOCO-SETUP.md#quick-fixes)

## Help and updates

[Report a bug](https://github.com/dmartinez1109/Avatar-Studio/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/dmartinez1109/Avatar-Studio/issues/new?template=feature_request.yml) · [Join Discord](https://discord.gg/bkSNvPzRhR)

[Third-party notices](docs/THIRD-PARTY-NOTICES.txt)
