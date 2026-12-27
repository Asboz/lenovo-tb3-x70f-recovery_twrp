# Lenovo TB3-X70F Unlock & Flashing Guide

This document records the complete procedure for the Lenovo TB3-X70F tablet: unlocking the bootloader, flashing a Magisk-patched boot image, flashing TWRP Recovery, and finishing the initial setup. All commands are sent from a computer over ADB / Fastboot, and the tablet must stay reliably connected to the computer throughout.

> Disclaimer: Unlocking the bootloader wipes all data on the device and may void the official warranty. Flashing carries risk — proceed only if you understand and accept the consequences. Obtain every image file mentioned below from a trusted source; this repository provides the procedure only.

## Prerequisites

- ADB and Fastboot platform tools installed on the computer, with `adb` and `fastboot` callable from a terminal.
- A Magisk-patched boot image (referred to below as `<magisk boot name>`) and a TWRP recovery image matching your model (referred to below as `<twrp name>`).
- A data-capable USB cable (not a charge-only cable), and the tablet charged above 50%.
- A backup of important data taken in advance: unlocking triggers a factory reset, and data cannot be kept.

## 1. Unlocking the Bootloader

1. Enter Fastboot mode — choose one of the two methods:
   - With the tablet booted normally, send `adb reboot bootloader` from the terminal;
   - Or power it off first, hold &zwnj;**Volume Up**&zwnj; without releasing, insert the USB cable on the third second, and release Volume Up once the LK menu appears on screen.
2. In the LK menu, navigate with the buttons: &zwnj;**Volume Up**&zwnj; moves the selection, &zwnj;**Volume Down**&zwnj; confirms. Press Volume Up until the `<=` arrow points to &zwnj;**Fastboot**&zwnj;, then press Volume Down to confirm.
3. Send the unlock command from the terminal:

   ```bash
   fastboot oem unlock
   ```

   Then briefly press &zwnj;**Volume Up**&zwnj; on the tablet.
4. Once the screen reports a successful unlock, long-press the &zwnj;**Power**&zwnj; button to restart, and wait for the device to finish unlocking and perform the factory reset on its own.

## 2. Flashing TWRP Recovery

> Precondition: confirm the device has completed the factory reset and can enter Fastboot mode again.

1. Return to Fastboot mode, `cd` into the directory holding the Magisk boot image in the terminal, and send:

   ```bash
   fastboot flash boot <magisk boot name>
   ```

2. Then `cd` into the TWRP image directory and send:

   ```bash
   fastboot flash recovery <twrp name>
   ```

3. Unplug the USB cable and long-press the &zwnj;**Power**&zwnj; button until the screen goes black; then re-enter the LK menu as in step 1 and select &zwnj;**recovery**&zwnj;. Once inside, you must &zwnj;**swipe the toggle**&zwnj; to allow modifications.
4. Set the language: tap &zwnj;**Settings**&zwnj;, tap &zwnj;**LANGUAGE**&zwnj;, and choose your language on that page (Chinese is listed as &zwnj;**Chinese**&zwnj;).

## Notes

- Do not reverse the button actions or the command order of any step; the unlock command must be sent while in Fastboot mode.
- When flashing boot and recovery, make sure the image filenames in the brackets are the actual files you downloaded — do not copy the placeholder text literally.
- If Recovery asks whether to allow system modifications, you must swipe to confirm, otherwise writing will fail.
- The first boot after flashing takes longer than usual; wait patiently and do not cut power midway.

## License

The contents of this repository (guide text and scripts) are released under the MIT License; the third-party images and underlying code involved remain under their original licenses.
