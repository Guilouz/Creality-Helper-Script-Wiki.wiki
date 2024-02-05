This prevents updating Klipper configuration files.

By default when Klipper is started or restarted, the service file checks if the Klipper configuration files are up to date and not modified and if necessary restores the original files.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

<br />

## Prevent updating Klipper configuration files

- In the script, enter in `[Tools] Menu` by typing `5` and validate with `Enter` and select `Prevent updating Klipper configuration files`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Tools_Menu.png">

- Once prevented, Klipper configuration files will no longer be updated.

<br />

## Allow updating Klipper configuration files

- In the script, enter in `[Tools] Menu` by typing `5` and validate with `Enter` and select `Allow updating Klipper configuration files`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Tools_Menu.png">

- Once allowed, Klipper configuration files will be updated as necessary.

<br />
