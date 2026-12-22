# DeskCast + RadioCast releases

This repository distributes the combined Windows x64 installer and release notes for DeskCast and RadioCast. It does not contain application source code.

## Download

Open the [latest release](https://github.com/mozansauce/Cast-Releases/releases/latest) and download the versioned `Setup.exe` asset. The initial releases are previews and are not Authenticode-signed; review Windows security dialogs before installing. Close both apps before updating. The installer preserves settings and installs both compatible versions together.

## Updates

New configured installations use the shared signed update channel automatically. Open **Settings → Updates** in either app to check manually. The updater verifies the Ed25519 publisher signature, installer length and SHA-256 digest before launching a downloaded update. The `latest.json` asset is used by the updater, not a separate installer.

See the notes attached to each release for changes and verification limitations.
