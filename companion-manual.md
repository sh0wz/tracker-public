# Van Der Play Companion PC User Manual

Companion PC is the Windows app for the [Tracker](tracker-manual.md). Use it to set up a new board, update an installed Tracker, customize hero artwork, and save copies of matches. The executable includes the firmware, base hero catalog, and USB flashing tools. The screenshots show the current Windows interface with example data.

## Open and connect

1. Double-click the versioned **Companion PC** executable, such as **Companion PC - 0.10.0.exe**.
2. Connect the Tracker with a USB data cable and return it to Home.
3. If the port is missing, click **Refresh Ports**. Choose the Tracker's port in **USB Port**, then click **Read Tracker**.
4. When you finish, click **Disconnect** to end the Companion session before returning to play.

After a successful read, the USB bar shows the Tracker ID, firmware version, and microSD status. For a board with factory firmware or empty flash, select its COM port and go directly to [Install firmware on a new board](#install-firmware-on-a-new-board). If the port keeps disappearing, see [Troubleshooting](troubleshooting.md#the-usb-port-keeps-appearing-and-disappearing).

## Customize the Tracker

![Customization tab showing an artwork preview and the warning that no readable microSD card was detected](images/companion/customization.png)

### Change hero artwork

1. Use **Search heroes** above the catalog to search by hero name, class, or talent. Use the **Image** filter next to it to narrow the list by artwork status.
2. Select a hero to inspect their artwork in **On Tracker**. The hero name and title appear above the preview. Drag the divider to give the preview more room.
3. Click **Open Image…** and check the crop in **Upload Preview**. The preview shows the starting life and hero text in the Tracker's layout. The **ⓘ** next to **Open Image…** shows the artwork guidance and lets you copy the sample prompt.
4. Use **Ctrl** or **Shift** to select multiple heroes, then click **Upload to 1 hero** or the button showing the selected count. If the microSD card is unavailable, insert a FAT32 card and click **Read Tracker**. The first upload creates the Tracker's working folders under `/vdp` when needed.

## Import match history

1. Connect the Tracker and open **History**.
2. Above the **Matches** table, click **Check for Matches** next to **Delete Selected**. **Import Matches** is visible in the same row and becomes enabled when the Tracker reports saved matches.
3. Click **Import Matches**. Choose **No** to keep the originals on the Tracker or **Yes** to remove each original after the Companion verifies and saves its copy. Choose **Cancel** to stop before importing.
4. Review the result above the table. The Companion reports the number of newly imported matches, or **No new matches imported.** **Import Matches** stays disabled until you check for matches again.

![History tab after importing a match, with the result above the table, Import Matches disabled, and the Life Log on the right](images/companion/history.png)

### Read or delete imported matches

The **Matches** table shows the final score, winner, and game mode. Select a row to open its **Life Log**. It lists changes in event order, in the affected participant's column. For example, `−4 (40 → 36)` means that participant lost four life and ended the event at 36.

To remove local records, mark their **Select** checkboxes and click **Delete Selected** above the table. Review the confirmation before deleting. Imported matches can be viewed and deleted with the Tracker disconnected.

## Maintain the catalog and firmware

![Maintenance tab with Device Settings first, followed by Hero Catalog, microSD Storage, and Tracker Firmware](images/companion/maintenance.png)

### Set your display name

In **Maintenance → Device Settings**, enter up to ten ASCII characters in **Display Name**, then click **Save Name**. Clear the field and save to restore **P1**. The name is saved in internal storage and applies to new matches.

### Update the hero catalog

1. Click **Read Tracker**, then open **Maintenance → Hero Catalog**.
2. Compare the **Tracker** count with the **Fabrary** count for supported formats. The Companion checks Fabrary the first time you open Maintenance. Click **Check Fabrary** to refresh the count.
3. Click **Update from Fabrary** to download and install the catalog. This requires internet access and preserves artwork assignments and display colors for matching hero IDs. The catalog is saved in internal storage, so the update works without a microSD card.

### Check microSD storage

Connect the Tracker over USB, click **Read Tracker**, and open **Maintenance → microSD Storage**. The panel shows:

- The storage summary shows used space, free space, and total usable capacity, for example `3.00 GiB used · 29.00 GiB free · 32.00 GiB total`.
- The **filled part of the bar** shows the space already occupied. In the example above, about 9% of the card is occupied.
- **Scene images** counts installed images once, even when several heroes share an image.

Free space and image counts require Tracker firmware **0.36.4** or newer. Total capacity and the bar require **0.36.5** or newer.

### Install firmware on a new board

![Install Firmware dialog centered on the Companion window with the bootloader and Fabrary options](images/companion/install-firmware.png)

1. Connect the LCDWIKI ES3C28P with a USB data cable. Insert a FAT32 microSD card if you want to prepare it during installation.
2. Select the board's COM port and open **Maintenance → Tracker Firmware → Install Firmware**. Leave **Already in bootloader mode** unchecked for automatic entry over USB. Hover over or focus the help icons for details on bootloader mode and the optional Fabrary import.
3. A blank board can proceed directly. If another firmware image is detected, the Companion asks for permission to erase the entire internal flash, including the factory firmware and its data. If Tracker firmware is detected, use **Update Firmware** with the Tracker at Home.
4. If the port is missing or the automatic bootloader connection fails, hold **BOOT** while pressing **RESET** or reconnecting USB. Release **BOOT**, click **Refresh Ports**, select the port, and retry with **Already in bootloader mode** checked.
5. Keep USB connected while the Companion writes the firmware and LittleFS image. After reboot, complete touchscreen calibration if prompted and return to Home so the Companion can verify the installed version and base catalog. The Tracker shows its USB connection screen while it handles inventory or writes. If the board stays in bootloader mode after writing, press **RESET** with **BOOT** released.
6. The Companion then prepares the card's `/vdp` folders. If setup fails, insert a FAT32 card or back up the card and format it as FAT32 on your computer. Choose **Retry** to repeat card setup or **Cancel** to skip that step. You can insert a card later and let the first artwork upload create the folders.
7. With **Import the current catalog from Fabrary** checked, the Companion tries to fetch and install the latest hero list. The bundled catalog works offline. Use **Update from Fabrary** to retry an import later.

### Update the Tracker firmware

1. Return the Tracker to Home and select its USB port. When the installed and included versions match, **Tracker Firmware** shows **Up to date** followed by the version.
2. Click **Update Firmware** and confirm.
3. Leave the USB cable connected until the Tracker restarts and the Companion verifies the update. Routine USB updates preserve local Tracker storage and microSD data.

### Erase the Tracker's internal flash

Click **Read Tracker**, then select **Maintenance → Tracker Firmware → Erase Internal Flash**. Review the Tracker ID and COM port in the confirmation dialog. This permanently removes the firmware, history stored on the Tracker, catalog, and internal settings. Files on the microSD and matches already imported to the PC are preserved. Use **Install Firmware** to set up the erased board again.

## Find project information

Open **About** for the story behind Tracker + Companion and the Companion version. **About Van Der Play** contains the shop, Instagram, and email links. **Support the Project** contains the project documentation and a Pix donation option when available. Open **Changelog** for the release notes included with the executable. The same notes are available in the [project changelog](changelog.md).

![About tab with the product description, Companion version, and project support section](images/companion/about.png)

![Changelog tab showing the Companion version, included firmware version, and release notes](images/companion/changelog.png)

## Troubleshooting

See [Tracker and Companion Troubleshooting](troubleshooting.md) for startup errors, COM port issues, the **BOOT** and **RESET** procedure, and microSD setup.
