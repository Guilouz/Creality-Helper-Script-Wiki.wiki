The version of Moonraker, Fluidd and Mainsail provided by Creality are not the latest.

With this guide and my script you can install latest official builds and many others stuffs.

<br />

> [!WARNING]
> **ONLY USE THIS SCRIPT WITH FIRMWARE 1.3.2.1 AND ABOVE!**

> [!NOTE]
> **Please restore firmware to factory settings before using script to avoid issue.**<br />
> See: [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section.

<br />

**Current script version:** v4.4.0

## Installation

If you have already installed Moonraker, Fluidd or Mainsail provided by Creality, please uninstall them first using `[Remove] Menu`.

- Connect to SSH (Guide is available [here](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/SSH-Connection)).

- Enter the following command to install script in `/root` folder:

  ```
  cd && wget --no-check-certificate https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Scripts/installer.sh
  ```

- And enter this command to run the script:

  ```
  cd && sh ./installer.sh
  ```

> [!NOTE]
> You can update the script directly on the script but if you need to update it manually, enter this command:

  ```
  cd && rm -f installer.sh && wget --no-check-certificate https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Scripts/installer.sh
  ```

<br />

- If you encounter an issue to download script, make sure your system date and time are correct. You can check this with the command:

  ```
  date
  ```
- To change the date and time use the following command in this format:

  ```
  date -s "YYYY-MM-DD HH:MM:SS"
  ```

<br />

## Install Menu

This menu allows you to install various useful features:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- **`Moonraker and Nginx` (official build)**
  - Moonraker is a Python 3 based web server that exposes APIs with which client applications may use to interact with Klipper firmware.

- **`Fluidd` on port 4408 (official build)**
  - Fluidd is a free and open-source Klipper web interface for managing your 3d printer.

- **`Mainsail` on port 4409 (official build)**
  - Mainsail is the popular web interface for managing and controlling 3D printers with Klipper.

- **`Entware` - More info in [Install Entware](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Install-Entware) section**
  - Entware is a software repository for devices which use the Linux kernel. It allows packages to be added to your printer to perform new tasks or provide other functionality than what it was marketed for, or simply to perform those functions better.

- **`Klipper Gcode Shell Command` (official build)**
  - Allows execute linux commands or even scripts from within Klipper with custom commands defined in your configuration files.

- **`Hostname Service` - More info in [Change Hostname](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Change-Hostname) section**
  - Allows you to change the hostname of the machine (firmwares < 1.3.2.20)

- **`Supervisor Lite`**
  - Allows managing services with Moonraker in Update Manager or on Web interface.

- **`Host Controls Support`**
  - Allows the Reboot and Shutdown buttons to work on the Fluidd or Mainsail Web interface.

- **`Klipper Adaptive Meshing & Purging` (modified build for K1 Series) - More info in [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section)**
  - Klipper Adaptive Meshing & Purging is an extension that allows you to generate a mesh only in the area you really need it.

- **`Buzzer Support` - More info in [Use Motherboard Buzzer](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-Motherboard-Buzzer) section**
  - Allows sounds to be played using the motherboard buzzer.

- **`Nozzle Cleaning Fan Control` - More info in [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section**
  - Allows to control fans during nozzle cleaning.

- **`Fans Control Macros`**
  - Allows to control Chamber and Motherboard fans with slicers.

- **`Improved Shapers Calibrations`**
  - Allows to calibrate Input Shaper, Belts Tension and Generate Graphs.

- **`Usefull Macros`**
  - Allows to install usefull macros like Bed Leveling and PID.

- **`Save Z-Offset Macros`**
  - Allows the Z-Offset to be automatically saved and loaded.

- **`Screws Tilt Adjust Support`**
  - Allows to add support for Screws Tilt Adjust functionality.

- **`Moonraker Timelapse` (modified build for K1 Series)**
  - A 3rd party Moonraker component to create timelapse of 3D prints.

- **`Camera settings Control` - More info in [Camera Settings Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Camera-Settings-Control) section**
  - Allows to install macros needed to control camera settings.

- **`OctoEverywhere` - More info here: [Blog](https://blog.octoeverywhere.com/remote-access-for-the-creality-k1-and-k1-max/)**
  - Cloud empower your Klipper printers with free, private, and unlimited remote access to your full web control portal from anywhere!

- **`Obico` - More info here: [Blog](https://www.obico.io/blog/remote-access-creality-k1/)**
  - Obico is a Moonraker plugin that allows you to monitor and control your 3D printer from anywhere.

- **`Mobileraker Companion` (modified build for K1 Series) - More info here: [Github](https://github.com/Clon1998/mobileraker_companion#how-it-works)**
  - Mobileraker Companion allows to push notification for Klipper using Moonraker for Mobileraker phone App.

<br />

## Remove Menu

This menu allows you to remove installed features:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Remove_Menu.png">

<br />

## Customize Menu

This menu allows you to customize your printer:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Customize_Menu.png">

- **Install & Remove `Custom Boot Display`**
  - To install a custom Creality-themed boot display.

- **Remove & Restore `Creality Web Interface`**
  - To remove Creality Web Interface and replace it with Fluidd or Mainsail on port 80.

- **Install & Remove `Guppy Screen` - More info here: [Github](https://github.com/ballaswag/guppyscreen)**
  - Guppy Screen is a touch UI for Klipper using APIs exposed by Moonraker. It replace Creality touch UI.

- **Install `Creality Dynamic Logos for Fluidd`**
  - Allows to have the dynamic Creality logos on the Fluidd Web interface.

<br />

## Backup & Restore Menu

This menu allows you to backup and restore your configuration files:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Backup_Restore_Menu.png">

<br />

## Tools Menu

This menu allows you to perform different actions:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Tools_Menu.png">

## Informations Menu

This menu allows you to know what is installed or not on the printer:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Informations_Menu.png">

<br />

## System Menu

This menu allows you to have different information about the printer:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/System_Menu.png">

<br />