# Tracker and Companion Troubleshooting

This guide applies to the LCDWIKI ES3C28P Tracker and Companion PC for Windows. For the full setup sequence, see the [Companion manual](companion-manual.md#install-firmware-on-a-new-board).

## The USB port keeps appearing and disappearing

On the board we checked, Windows repeatedly added and removed its COM port while the ESP32-S3 boot log reported `invalid header: 0xffffffff`. The processor was trying to boot without finding a valid flash header, which can happen after erasing the internal flash. The same COM port behavior can have other causes, so check the cable and use the bootloader procedure below to get a stable connection. [Espressif boot mode and flash header diagnostics](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html)

On an empty board or one running factory firmware, go straight to **Maintenance → Tracker Firmware → Install Firmware**. The installer uses a separate protocol from **Read Tracker**. If the port drops before automatic bootloader entry can complete, enter bootloader mode manually.

## Enter or exit bootloader mode with BOOT and RESET

Try **Install Firmware** with **Already in bootloader mode** unchecked when the COM port is stable. For manual entry, follow these steps. [Espressif serial connection guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/establish-serial-connection.html)

1. Keep the USB data cable connected and hold **BOOT**.
2. While holding **BOOT**, press and release **RESET** once. Release **BOOT**. If you cannot reach **RESET**, hold **BOOT** while reconnecting USB and then release it.
3. In Companion PC, click **Refresh Ports** and select the COM port that appears. Its number can change after the reset.
4. Open **Maintenance → Tracker Firmware → Install Firmware** and check **Already in bootloader mode** before confirming.
5. After writing, if the board remains on a blank screen in bootloader mode and the Companion is waiting for startup, press **RESET** once with **BOOT** released. If needed, disconnect and reconnect USB with **BOOT** released. [Espressif guidance on leaving download mode](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/troubleshooting.html)

## The COM port is missing or Read Tracker fails

- **No COM port.** Try a USB data cable and a direct USB port on the PC, then click **Refresh Ports**. Check Windows Device Manager under **Ports (COM & LPT)**. Windows 10 and 11 include the USB serial driver for compatible devices. If the device appears with a driver warning, check Windows Update. [Microsoft USB serial driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-driver-installation-based-on-compatible-ids)
- **The USB port stopped responding or Windows reported `ClearCommError`.** Close serial monitors and other Companion instances that may be using the port. Reconnect the board, refresh the port list, and select the port again. Use **Install Firmware** for a new or factory board. Use **Read Tracker** for an installed Tracker once it reaches Home.
- **No Tracker response on an installed device.** Return to Home, release **BOOT**, and press **RESET** if the device is still in bootloader mode. Click **Read Tracker** again once Home is visible.
- **An older Tracker cannot update over USB.** Contact [Van Der Play support](mailto:vanderplay0@gmail.com) with the installed version, if shown, and the Companion error message.

## The installation wrote the firmware but is waiting for Home

Complete touchscreen calibration if the Tracker shows calibration targets. Leave USB connected until the Companion finishes checking the firmware and catalog. If the Companion's wait expires after the Tracker has started, return to Home and click **Read Tracker**.

During USB reads or writes, firmware **0.36.6** and later shows **Connected / Please wait**. If you opened a Companion session with **Read Tracker**, click **Disconnect** when finished. If Home remains unresponsive after the operation has finished, press **RESET** with **BOOT** released. For an installed Tracker on **0.36.5**, use **Update Firmware** to install **0.36.6** or later, which retries touch initialization if the initial attempt failed.

## The microSD card is missing, unreadable, or fails setup

Use a readable **FAT32** microSD card. A microSDHC card up to **32 GB** is the straightforward choice. Larger SDXC cards normally come formatted as exFAT, and compatibility with larger cards has yet to be verified on the Tracker. [SD Association capacity and filesystem overview](https://www.sdcard.org/developers/sd-standard-overview/capacity-sd-sdhc-sdxc-sduc/)

- **During Install Firmware.** Reseat or insert the card and click **Retry** in **Set Up microSD**. If the card needs formatting, back up its files first, format it as FAT32 on the PC, and try again. **Cancel** skips card setup and lets the remaining installation steps finish.
- **After installation.** Insert the card and click **Read Tracker**. **Image library is empty** means the card mounted and can receive artwork. The first image upload creates the Tracker's working folders under `/vdp`.
- **Artwork is still unavailable.** Check the card and read the Tracker again. If there is a file where a Tracker folder should be, back it up and move it out of the way. Once the card is readable, retry the upload.

The base catalog, **Update from Fabrary**, and **Save Name** use internal storage. You can use them while the microSD card is unavailable.

## Fabrary is unavailable

The bundled catalog is available after offline installation. When internet access is available, use **Maintenance → Hero Catalog → Check Fabrary** to refresh the count or **Update from Fabrary** to install the latest available catalog.
