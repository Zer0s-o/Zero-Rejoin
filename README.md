# Zero Rejoin

APK release channel + `version.json` for the in-app updater.
The app checks `version.json` every 10 s and installs `zero_rejoin.apk` when the
version is newer. A release tag `v<version>` means the update is mandatory;
`v<version>-optional` lets the user postpone it.
