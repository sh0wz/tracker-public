# Changelog

Release notes will appear here starting with the first product release.

## Unreleased

- Added offline first-time firmware installation for the LCDWIKI ES3C28P, with automatic bootloader entry and a manual fallback. The Companion detects existing Tracker firmware and asks for confirmation before replacing factory firmware.
- Added microSD folder setup with retry or skip during installation and an optional Fabrary catalog import after the Tracker starts.
- Added **Erase Internal Flash** under **Tracker Firmware**, with confirmation and a device identity check.
- Added microSD status to the artwork upload panel and help tooltips to the firmware installer. Dialogs open centered on the Companion window in Windows.
- Updated the desktop layout with a persistent USB status bar, Tracker-style artwork previews, clearer firmware and microSD summaries, and aligned project cards in About.
- The Tracker shows USB activity during first-time setup and retries touchscreen initialization if the first attempt fails.
