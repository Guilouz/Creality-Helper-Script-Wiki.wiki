The version of Moonraker, Fluidd and Mainsail provided by Creality are not the latest.

With this guide and my script you can install latest official builds and many others stuffs.

<br />

> [!WARNING]
> **ONLY USE THIS SCRIPT WITH FIRMWARE 1.3.2.1 AND ABOVE!**

> [!NOTE]
> **Please restore firmware to factory settings before using script to avoid issue.**<br />
> See: [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section.

<br />

**Current script version:** v4.4.1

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

<br />

## Remove Menu

This menu allows you to remove installed features:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Remove_Menu.png">

<br />

## Customize Menu

This menu allows you to customize your printer:

<img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Customize_Menu.png">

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