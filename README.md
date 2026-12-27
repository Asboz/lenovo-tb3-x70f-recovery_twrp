# Lenovo TB3-X70F: Bootloader Unlock & Flashing Guide

> Applies to the 16 GB model only — not the 32 GB variant.

This guide covers the full procedure for the Lenovo TB3-X70F: unlocking the bootloader, flashing a Magisk-patched boot image, installing TWRP recovery, and setting it up on first launch. All commands are run from a computer over ADB/Fastboot, so keep the tablet connected reliably until the process is finished.

> Disclaimer: Unlocking the bootloader performs a factory reset and may void your warranty. Flashing third-party images can brick the device. Proceed only if you understand and accept the risks. Verify any image before use; the files in this repository are provided as-is, without warranty of any kind.

## Repository contents

| File | Purpose |
| --- | --- |
| `boot_magiskV26.1.zip` | Magisk V26.1-patched boot image archive |
| `twrp-3.7_9-tb3x70f_world-wide edition.zip` | TWRP 3.7.9 recovery image archive (world-wide edition) |
| `README.md` | This guide |
| `LICENSE` | MIT license for the guide text |

Unpack the archives and use the real filenames in the commands below; `<magisk boot name>` and `<twrp name>` are placeholders. Third-party images remain under their original licenses.

## Prerequisites

- A computer with ADB and Fastboot platform tools installed and available on `PATH` (`adb` and `fastboot` must run from a terminal).
- The Magisk-patched boot image and a TWRP recovery image built for this exact model.
- A data-capable USB cable (not a charge-only cable).
- The tablet charged to at least 50%.
- A full backup of anything important: unlocking wipes all data, and it cannot be preserved.

## 1. Unlock the bootloader

1. Enter Fastboot mode using either method:
   - With the tablet booted normally, run `adb reboot bootloader`.
   - Or power the tablet off, hold Volume Up, and after about three seconds plug in the USB cable while still holding the button. Release Volume Up once the LK (Little Kernel) menu appears.

2. In the LK menu, Volume Up moves the selection (`<=`) and Volume Down confirms. Move the `<=` arrow to Fastboot, then press Volume Down.

3. From the computer, run:

   ```
   fastboot oem unlock
   ```

   Then briefly press Volume Up on the tablet to confirm.

4. When the screen reports a successful unlock, hold Power to restart. Let the tablet finish unlocking and perform the factory reset on its own — do not interrupt it.

## 2. Flash the patched boot image and TWRP recovery

> Before you start: confirm the factory reset has completed and the tablet can enter Fastboot mode again.

1. Return to Fastboot mode, `cd` into the directory containing the Magisk-patched boot image, and run:

   ```
   fastboot flash boot <magisk boot name>
   ```

2. `cd` into the directory containing the TWRP image and run:

   ```
   fastboot flash recovery <twrp name>
   ```

3. Unplug the USB cable and hold Power until the screen goes black. Re-enter the LK menu as in step 1, choose recovery, and boot into TWRP. On first launch, swipe Swipe to Allow Modifications when prompted.

4. Set the language: Settings → LANGUAGE → select your language.

## Notes

- Follow the order exactly: `fastboot oem unlock` must be sent while the tablet is in Fastboot mode, and the button combinations above must not be reversed.
- Replace `<magisk boot name>` and `<twrp name>` with the real filenames of the images you unpacked — do not paste the placeholders literally.
- If TWRP asks to allow system modifications, swipe to confirm; otherwise later writes will fail.
- The first boot after flashing takes longer than usual. Wait it out and do not cut power midway.

## License

The guide text and scripts in this repository are released under the MIT License (see LICENSE). Third-party images and their underlying code remain under their original licenses.
