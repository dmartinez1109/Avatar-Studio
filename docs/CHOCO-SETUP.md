# Set up Avatar Studio Choco on Windows

[Download Choco for 64-bit Windows](https://github.com/dmartinez1109/Avatar-Studio/releases/tag/v1.0-choco). Under **Assets**, select `AvatarStudio-LipSync-Update-Windows.zip`.

## Start the app

1. If you’re upgrading, close Avatar Studio and copy `%APPDATA%\AvatarStudioFreePublic` to a safe place. Choco reuses your settings.
2. Right-click the ZIP file, choose **Extract All** and open the extracted folder.
3. Run `AvatarStudio-FREE.exe`. In **Avatars**, choose a free avatar. Keep the separate avatar window open for OBS.

Premium previews are temporary and watermarked. They leave your live avatar unchanged.

## Make your avatar talk

1. Open **Microphone**, turn it on and select your input. Enable **Lip sync**.
2. Click **Automatic setup**. Stay quiet for four seconds, then speak normally for six.
3. Click **Test mic**. Speak for four seconds, then pause for two. Watch the meter as you speak and check that the mouth closes during the pause.

**Test lip sync** and **Test speech** simulate speech. Use **Test mic** to check your own voice.

## Show your avatar in OBS

1. Under **Sources**, click **+** and choose **Game Capture**.
2. Choose **Capture specific window**, then select `[AvatarStudio-Avatar.exe] Avatar Studio – Avatar`.
3. Turn on **Allow Transparency** and turn off **Capture Cursor**. Move the avatar source above your game.
4. Speak and watch the microphone meter in the **Audio Mixer**. If your mic is missing, add **Audio Input Capture** and select it.
5. Record a short clip. Check that you can hear your voice and see your avatar without the Studio controls.

## Quick fixes

- **Missing microphone?** Connect it, click **Refresh** in **Microphone** and select it again.
- **Meter moves but the mouth stays closed?** Exit any preview, resume movement, check **Lip sync** and raise **Mouth movement** above zero.
- **Avatar missing in OBS?** Choose **Dashboard > Open window**, then reselect the avatar window in Game Capture. Check the OBS preview even if Studio says OBS is running.
- **Private edits visible on stream?** Check whether Display Capture is showing the whole desktop. Capture only the separate avatar window for your avatar source.

[Back to Avatar Studio](../README.md)
