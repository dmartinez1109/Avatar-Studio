# Windows and OBS setup

## Verify the download

Download `AvatarStudio-1.0-FREE-Originals-Windows.zip` from [Releases](https://github.com/dmartinez1109/Avatar-Studio/releases). In the folder containing the ZIP, open PowerShell and run

```powershell
Get-FileHash -Algorithm SHA256 ".\AvatarStudio-1.0-FREE-Originals-Windows.zip" | Select-Object -ExpandProperty Hash
```

Compare all 64 characters with [SHA256SUMS.txt](SHA256SUMS.txt), ignoring capitalization. If they differ, stop and download a fresh copy. A matching hash confirms the file matches this release. The Windows executable is unsigned.

## Start Avatar Studio

1. Back up any existing settings and close earlier copies. Extract the ZIP into a new folder using **Extract All**.
2. Start `AvatarStudio-FREE.exe`. Keep the dashboard and avatar windows open. Reopen the setup wizard from **Preferences → Setup guide**.
3. In **Avatars → All avatars**, choose a live avatar. In **Microphone**, choose your input and run **Automatic setup**. Stay quiet for four seconds and speak normally for six.
4. Use **Test mic**. Check that the mouth moves with speech and closes during pauses. In **Camera**, turn off **Lock position** if enabled, then choose **Fit** to reset the framing.

## Capture the avatar in OBS

1. Under **Sources**, add **Game Capture** and choose **Capture specific window**.
2. Select `[AvatarStudio-Avatar.exe] Avatar Studio – Avatar`. The app opens this window for you. Only the Free launcher is in the ZIP.
3. Enable **Allow Transparency**, disable **Capture Cursor** and position the source above the game.
4. Make sure your microphone is in the OBS mixer once. Avatar animation does not add an audio track.
5. Record a short test. Speak, pause, then open **Try Premium**. Confirm that the recording shows only your Free avatar and that audio is in sync.

## Troubleshooting

- **Missing window** — Choose **Dashboard → Open window**, then select the target again in OBS.
- **Mouth stays still** — Check the input meter, microphone selection and **Lip sync**. Repeat **Automatic setup**.
- **Controls visible on stream** — Check for active Display Capture sources and select only the avatar window.
- **Need more help?** See the [user guide](USER-GUIDE.txt) or [report an issue](https://github.com/dmartinez1109/Avatar-Studio/issues/new?template=bug_report.yml).
