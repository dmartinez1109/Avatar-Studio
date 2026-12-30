# Verify Avatar Studio for Windows

These checks apply to [v1.0-choco](https://github.com/dmartinez1109/Avatar-Studio/releases/tag/v1.0-choco) only. Under **Assets**, choose **AvatarStudio-LipSync-Update-Windows.zip** (91,200,549 bytes). The ZIP contains the unsigned Windows app, Readme.txt and Mic-check.txt.

## Check your copy before opening it

Open the folder containing the ZIP, right-click an empty area and select **Open in Terminal**. In PowerShell, run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AvatarStudio-LipSync-Update-Windows.zip' | Select-Object -ExpandProperty Hash
```

Compare all 64 characters with the ZIP value below. Capitalization doesn't matter. If they differ, stop and download the file again from the release page.

| File | SHA-256 |
| --- | --- |
| [ZIP scan report](https://www.virustotal.com/gui/file/b5597fb3911826694528e82cd15b6418c45fde0aa22ec9f57a5bc8ea94d59c4c) | `B5597FB3911826694528E82CD15B6418C45FDE0AA22EC9F57A5BC8EA94D59C4C` |
| [AvatarStudio-FREE.exe scan report](https://www.virustotal.com/gui/file/cf8679d2f3dc41f3aad6da53d23f4f3ba336341bbe7b27c285677b8c9bb6c1b9) | `CF8679D2F3DC41F3AAD6DA53D23F4F3BA336341BBE7B27C285677B8C9BB6C1B9` |

## Scan results on December 30, 2026

**Wait to run the app while the two EXE detections remain unresolved.** We asked both vendors to review their findings.

| File | Local Microsoft Defender scan | VirusTotal |
| --- | --- | --- |
| Windows ZIP | No threats found | 0 of 60 vendors flagged it |
| Extracted AvatarStudio-FREE.exe | No threats found | 2 of 69 vendors flagged it |

Gridinsoft (no cloud) reported `Trojan.Heur!.0225202F`. Trapmine reported `Malicious.high.ml.score`. We haven’t confirmed whether these are false positives. The ZIP and the extracted EXE have separate reports. The ZIP result does not clear the EXE.

A matching hash confirms that your file matches the published copy. It cannot establish that the app is safe. Keep Windows security protections enabled.

## Microphone, photos and settings

- Your selected microphone drives mouth movement. The four-second replay keeps movement and microphone levels in memory. Close the app when you're done using the mic.
- Settings and imported photos are saved locally. Back up `%APPDATA%\AvatarStudioFreePublic` before upgrading. Custom avatar exports and backups may include your photos. Review them before sharing.
- The separate avatar window communicates locally on this PC. Optional tracking and automatic update checks are off by default. A configured update check contacts the selected server.

These notes come from reviewing readable scripts in this release. The review did not cover every compiled component or monitor the running app.

[Windows and OBS setup](CHOCO-SETUP.md) · [Report an issue](https://github.com/dmartinez1109/Avatar-Studio/issues). Leave private photos and personal details out of public reports.
