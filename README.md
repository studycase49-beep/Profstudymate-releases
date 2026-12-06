# ProfStudyMate downloads

App installers for ProfStudyMate by Profs Training Solutions.
Get the right one for your device at **https://profstrainingsolutions.com/download**.

| Folder | What | Manifest |
|---|---|---|
| `windows/` | Windows 10 & 11 installer | `windows/latest.json` (also the desktop auto-update feed) |
| `android/` | Android APK | `android/latest.json` |

To release a new version: add the new file, update that folder's `latest.json`, commit and push.
Android APKs are over GitHub's 100 MB file limit, so they are uploaded as **Release** assets (tag `android-vX.Y.Z`) and `android/latest.json` links to the release file.
The website links (`/download/windows`, `/download/android`) always point to what `latest.json` names.
