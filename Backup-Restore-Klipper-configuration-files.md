This allows to backup and restore Klipper configuration files (all files and folders stored in /usr/data/printer_data/config/ folder).

<br />

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

## Backup

- In the script, enter in `[Backup & Restore] Menu` by typing `4` and validate with `Enter` and select `Backup Klipper configuration files`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Backup_Restore_Menu.png">

- When it's done, a compressed file named `backup_config.tar.gz` containing the backup is created in `/usr/data/printer_data/config/` folder accessible from Fluidd or Mainsail Web interface and it can be downloaded (right click on the file and _Download_):

   - On original Fluidd Web Interface go to `Configuration` icon on the left side.
   - On original Mainsail Web Interface go to `Machine` tab on the left side.

<br />

## Restore

- Make sure `backup_config.tar.gz` file is present in `/usr/data/printer_data/config/` folder.

- In the script, enter in `[Backup & Restore] Menu` by typing `4` and validate with `Enter` and select `Restore Klipper configuration files`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Backup_Restore_Menu.png">

- When it's done, `/usr/data/printer_data/config/` folder is restored.

<br />
