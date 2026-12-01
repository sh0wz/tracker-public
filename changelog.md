# Changelog

## Companion PC 0.11.0

Includes Tracker firmware **0.36.6**.

### Added

- Added a **Support on Buy Me a Coffee** button to **About** for donations to the Tracker project.

### Changed

- Replaced the links in **About** with icon buttons for Shopee, Instagram, email, and project documentation.
- The buttons in **About Van Der Play** and **Support the Project** sit side by side when space allows and stack on the left in narrower windows.
- The Companion opens maximized to give the **Maintenance** controls and **About** buttons more room.

## Companion PC 0.10.0

Includes Tracker firmware **0.36.6**.

### Added

- Added offline first-time firmware installation for the LCDWIKI ES3C28P, with automatic bootloader entry and a manual fallback. The Companion detects existing Tracker firmware and asks for confirmation before replacing factory firmware.
- Added microSD folder setup with retry or skip during installation and an optional Fabrary catalog import after the Tracker starts.
- Added **Erase Internal Flash** under **Tracker Firmware**, with confirmation and a device identity check.
- Added release notes from this changelog to the Companion's **Changelog** tab.

### Changed

- Moved the display name setting to **Maintenance → Device Settings** and added a contact email link to **About**.
- Added a compact USB status bar, clearer firmware and microSD summaries, and a Tracker-style artwork preview with the hero's name and title.
- **Import Matches** is always visible. It becomes available after a successful check and is disabled again after import. The result shows how many new matches were imported.

### Fixed

- **Read Tracker** stops after a USB error and shows how to reconnect or install firmware on a new board.
- The firmware installer stays centered over the Companion window. Help icons open above the action buttons.
- The Tracker shows USB activity during first-time setup and retries touchscreen initialization if the first attempt fails.
