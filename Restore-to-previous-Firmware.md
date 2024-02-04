You can easily restore current Firmware to a previous Firmware.

## Download Links

**Official Firmwares for Creality K1 Series:**

  - [1.3.2.1 (Google Drive)](https://drive.google.com/file/d/1-hD7gfqsY3cuEoSbo1h7D2EJTM5Njihk/view?usp=share_link) / [1.3.2.1 (Creality Github)](https://github.com/CrealityOfficial/K1_Series_Klipper/releases/download/V1.3.2.20/CR4CU220812S11_ota_img_V1.3.2.20.img) / ([Changelog](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.2.1.txt))

  - [1.3.2.20 (Google Drive)](https://drive.google.com/file/d/1mF6DnCHkyZdrIkQ2ulALZ4DfufMfyjOo/view?usp=drive_link) / ([Changelog](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.2.20.txt)) / ([Picture](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.2.20.jpg))

  - [1.3.2.31 (Google Drive)](https://drive.google.com/file/d/1xMQhyEXoyxa391CLC5SOxUdxoA-4mFzV/view?usp=drive_link) / ([Changelog](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.2.31.txt))

  - [1.3.3.5 (Google Drive)](https://drive.google.com/file/d/1T0TvtmtD22mEpzL5YJzbyJ7H-9QIoozB/view?usp=drive_link) / ([Changelog](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.3.5.txt)) / ([Picture](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Changelogs/Changelog_1.3.3.5.jpg))

<br />

> [!NOTE]
> Firmware works on K1, K1C and K1 Max, detection of the correct printer is done by the firmware.

<br />

## Restoration

> [!NOTE]
> This can also be done from [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) in the `[Tools] Menu`.

- Insert USB drive in your computer.

- You need to format it in FAT32 with 4096 allocation size (or exFAT on some USB drives).

- Copy the desired `.img` firmware file you want to restore to the root of your USB drive and remove it from your computer.

> [!WARNING]
> **Make sure there is no other file present on the USB drive except the firmware file.**

- Turn on the printer.

- When your are on home screen, plug USB drive on the front of the printer.

- Connect over SSH to the printer (Guide is available [here](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/SSH-Connection)) and run this command:

  ```
  /etc/ota_bin/local_ota_update.sh /tmp/udisk/sda1/*.img
  ```

- You should then see the progress status as you go in the console.

- When the process is complete, if it says it's successful, just turn off the printer and turn it back on to boot into the new firmware.

- Then, follow this [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section to restore default settings.

> [!NOTE]
> **After a factory reset, all items that have already been installed with [Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) must be reinstalled.**

<br />