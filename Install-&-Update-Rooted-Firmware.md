This guide explain how to install firmware and enable Root access.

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

## Installation & Update

- Follow this [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section to restore default settings before Install/Update.

- When it's done, insert USB drive in your computer.

- You need to format it in FAT32 with 4096 allocation size (or exFAT on some USB drives).

- Copy the desired `.img` firmware file to the root of your USB drive and remove it from your computer.

- Turn on the printer.

- When your are on home screen, plug USB drive on the front of the printer.

- A popup should appear indicating the presence of a new update.

- Press `Upgrade` and wait during the update process.

- When it's done, the printer restarts.

- When you are on the home screen, you can remove the USB drive.

- Perfom a new Self Check on the new firmware by going to `Settings` -> `Self-check`.

> [!NOTE]
> **After a factory reset, all items that have already been installed with [Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) must be reinstalled.**

<br />

## Skip the Startup Self Check

This can be useful if you have made modifications to the printer (BLTouch etc...) and you can no longer perform the Startup Self Check.

- Download and unzip this file: [debugmode_JumpSelftest.zip](https://github.com/Guilouz/Creality-K1-and-K1-Max/raw/main/Scripts/files/fixes/debugmode_JumpSelftest.zip)

- Insert USB drive in your computer.

- Copy the `debugmode_JumpSelftest` file to the root of your USB drive and remove it from your computer.

- Plug USB drive on the front of the printer and turn it on.

- At startup, Self Check will be skipped.

- If you leave the USB drive inserted the Startup Self Check will still be ignored even after reboot.

- If you no longer want to have the USB drive inserted (until the next factory reset), connect via SSH (guide is available [here](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/SSH-Connection)) and enter this command:

  ```
  sed -i 's/"self_test_sw":1/"self_test_sw":0/' /usr/data/creality/userdata/config/system_config.json
  ```

<br />

## Enable Root access

> [!NOTE]
> **Root access must be re-enabled if you restore the printer to factory settings.**

<br />

- On the screen UI, go to `Settings` -> `Root account information`:

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Install-Rooted-Firmware/01.png">

- Carefully review the disclaimer, check the agreement box, wait 30 seconds and click on `OK` button:

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Install-Rooted-Firmware/02.png">

- Root access is now enabled, you can click on `OK` button:

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Install-Rooted-Firmware/03.png">

- You can now connect to SSH (Guide is available [here](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/SSH-Connection)) with:

  - User: `root`
  - Password: `creality_2023`

<br />