**27/02/2024**
- Updated script to v4.4.2:
  - Fix `Entware` installer for Bus error. Please remove and reinstall Entware. Thanks to destinal for mirror on openk1.org.
  - Updated `Mobileraker Companion` installer and uninstaller for new version.

**05/02/2024**
- Updated Wiki with the description of each Helper Script feature.

**03/02/2024**
- Updated script to v4.4.1:
  - Updated `Guppy Screen` installer and uninstaller to support new TMC metrics graphs. Please uninstall and reinstall it.
  - Updated files for `Improved Shapers Calibrations`. Please uninstall and reinstall it.
  - Fixed typo for `Useful Macros`.

**31/01/2024**
- Updated script to v4.4.0:
  - Added possibility to clear logs files in `Tools Menu`.
  - Added timeouts during errors.
  - Minor improvements.

**30/01/2024 #2**
- Updated script to v4.3.9:
  - Improved `Informations Menu`.
  - Added Device SN and MAC Address in `System Menu`.

**30/01/2024**
- Updated script to v4.3.8:
  - Script now detects if printer is K1, K1C or K1 Max and blocks some features not compatible for the KE series (Thanks to [destinal](https://www.reddit.com/user/destinal/)).
  - Added pyserial-asyncio package to Moonraker installer to support `[wled]` function (thanks to [lokiagent](https://github.com/Guilouz/Creality-K1-and-K1-Max/issues?q=is%3Aissue+author%3Alokiagent)).
  - Added `WARMUP` macro for `Useful Macros` function (Thanks to BootyCall Jones and sozkara from [D3vil Design Discord](https://discord.gg/d3vil-design)).

**28/01/2024 #2**
- Updated script to v4.3.6 to add more checks for auto-update.
- Updated `Improved Shapers Calibrations` macros to control MCU Fan when `Fans Control Macros` is installed.
- Added new `LUBRICATE_RODS` macro for `Usefull Macros` function (Thanks to [Tombraider2006](https://github.com/Tombraider2006)).

**28/01/2024**
- Updated script to v4.3.5 to fix Entware detection.

**27/01/2024**
- Updated script to v4.3.4:
  - Cache is now cleaned at startup.
  - Improved Entware detection.
  - It's now possible to prevent and re-allow updating configuration files when Klipper restarts.
  - Configuration files are now saved in /user/data/printer_data/config/backup_config.tar.gz when using Backup/Restore functionalities.
  - Added a check for installing `Camera Settings Control` which cannot be used on newer camera versions.
  - Minor fixes and improvements.

**23/01/2024**
- Added new 1.3.3.5 official firmware. Changes can be found [here](https://github.com/Guilouz/Creality-K1-Extracted-Firmwares/commit/69fc4c72f1573b837080d4770f35861a1f416e20#diff-7cf10e89bc7b5d1a93d931952b5d52c5792621a5568e8d2da2c4bbc7544cfd8f).
- Updated script to v4.3.2 with improved Guppy Screen installer and uninstaller.

**18/01/2024**
- Updated script to v4.3.1. Update is now checked when launching the script. 

**17/01/2024**
- Updated script to v4.3.0:
  - `Fix for Reboot/Shutdown functions` has been renamed to `Host Controls Support` and it's no longer necessary to install Entware and sudo. <br />
     Use **`opkg remove sudo`** command in SSH to uninstall it. And if not needed you can also remove `Entware`.
  - Updated `Mobileraker Compagnion` installation with new patch for K1 and to add service to Moonraker. Remove and Reinstall it.
  - Updated `Guppy Screen` installation to add service to Moonraker. Remove and Reinstall it.
  - Added possibility to install and remove `Supervisor Lite` to allow managing services with Moonraker in Update Manager or on Web Interface (big thanks to [destinal](https://www.reddit.com/user/destinal/)):
    
    <img width="297" alt="Capture d’écran 2024-01-17 à 02 34 27" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/assets/12702322/d62e7aac-14f1-4894-8872-60d18d041541"> <img width="349.5" alt="Capture d’écran 2024-01-17 à 02 21 55" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/assets/12702322/2d0174a7-aaeb-4af1-8beb-170d5d295931">



    It can be also used in SSH. <br />
    **Usage:** `/usr/bin/supervisorctl [command] <service>` <br />
    **Commands include:** `status` `stop` `start` `restart`

    <img width="501" alt="Capture d’écran 2024-01-17 à 02 38 39" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/assets/12702322/aa644025-a959-4688-ba6b-a5bd473c1cf4">

**15/01/2024**
- Updated Timelapse file to fix file playback on Web Interface. Now use libx264 with fast encoding.
  Please update latest script version, remove and reinstall `Moonraker Timelapse`.

**14/01/2024**
- Updated script to v4.2.1 to fix Moonraker Timelapse uninstall.

**12/01/2024**
- Updated script to v4.2.0:
  - Fixed uninstall of `Obico`.
  - Added mirror for `Entware` repo (thanks to [avoylenko](https://github.com/avoylenko)).
  - Updated some macros for `Improved Shapers Calibrations`.
  - Updated `Moonraker Timelapse` files.

**08/01/2024**
- Updated script to v4.1.0 to add new Dynamic Creality V2 logo (thanks to [lvlacleod](https://github.com/lvlacleod)).
  
  - Creality V1:
    <img width="2543" alt="Capture d’écran 2024-01-08 à 22 54 32" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/assets/12702322/9955bc1d-eef0-4c4a-8392-a6dba0cfeba9">

  - Creality V2:
    <img width="2543" alt="Capture d’écran 2024-01-08 à 22 54 46" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/assets/12702322/33d10a0c-707d-42e5-a63a-0e512e716e2f">



**07/01/2024 #2**
- Updated script to v4.0.4 to fix **Fans Control Macros** functionality (M106) with new 1.3.3.3 firmware.

**07/01/2024**
- Updated script to v4.0.3 to improve `INPUT_SHAPER_CALIBRATION` macro in **Improved Shapers Calibrations** functionality.

**06/01/2024**
- Added new 1.3.3.3 official firmware.
- Updated script to v4.0.2 to fix Creality Web Interface removal.

**05/01/2024**
> [!WARNING]
> **Please restore firmware to factory settings before using this script version to avoid conflicts.** <br />
> See: [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section.

- Updated many sections in Wiki for the new script version.
- Updated script to v4.0.0 with automations, it's no longer necessary to make manual changes:
  - Fluidd: 
    - Configurations for Update Manager are automatically enabled/disabled in moonraker.conf file when installing/removing
  - Mainsail:
    - Configurations for Update Manager are automatically enabled/disabled in moonraker.conf file when installing/removing
  - KAMP:
    - Include in printer.cfg file is automatically added/removed when installing/removing
    - Configurations for Update Manager are automatically enabled/disabled in moonraker.conf file when installing/removing
    - Object processing is automatically enabled/disabled in moonraker.conf file when installing/removing
    - Macros are automatically added/removed in Helper-Script folder when installing/removing
    Needed to use latest KAMP version.
  - Buzzer Support:
    - Macros are automatically added/removed in Helper-Script folder when installing/removing
  - Nozzle Cleaning Fan Control:
    - Configurations are automatically added/removed in Helper-Script folder when installing/removing
  - Moonraker Timelapse:
    - Include in printer.cfg file is automatically added/removed when installing/removing
    - Configurations are automatically enabled/disabled in moonraker.conf file when installing/removing
    - Macros are automatically added/removed in Helper-Script folder when installing/removing
  - Camera Settings Control:
    - Include in printer.cfg file is automatically added/removed when installing/removing
    - Macros are automatically added/removed in Helper-Script folder when installing/removing
  - Replaced wget by curl to avoid TLS error from peer
  - Added support to install and remove Guppy Screen and possibility to update it from Web Interface
  - Added support to install and remove Usefull macros
  - Added support to install and remove Fans Control macros
  - Added support to install and remove Save Z-Offset Macros
  - Added support to install and remove Screws Tilt Adjust Support
  - Added support for Improved Shapers Calibrations to allow to run Input Shaper Calibration & Belts Shaper Calibration and generate PNG Graphs
  - Added support to install Creality Dynamic Logo for Fluidd
  - Added description for all installable items
  - Added firmware version in System Menu
  - Added new Tools Menu to restart Moonraker, Nginx and Klipper services and to restore a previous firmware
  - Fixed 504 Gateway Timeout error when sending large file to Moonraker
  - Fixed Entware installation for Ukrainians (original script is hosted in Russia)
  - Reworked script code
  - Minor fixes
  
> [!NOTE]
>To use these automations, make sure you have the latest moonraker.conf file in your printer configuration folder (it's automatically downloaded when installing Moonraker and Nginx): [here](https://raw.githubusercontent.com/Guilouz/Creality-K1-and-K1-Max/main/Scripts/files/moonraker/moonraker.conf)

**28/12/2023**
- Added new 1.3.2.31 official firmware.

**11/12/2023**
- Updated script to v3.9.0 to add Fix for Reboot/Shutdown functions in Fluidd/Mainsail.

**30/11/2023 #2**
- Updated script to v3.8.2 to improve ip address retrieving and minor fixes.

**30/11/2023**
- Updated script to v3.8 to remove and restore Creality Web Interface and replace it with Fluidd or Mainsail on port 80 (in Customization Menu).
- Updated [Access to Web Interface](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Access-to-Web-Interface) section.

**27/11/2023 #2**
- Updated script to v3.7.1 to add warning to install Entware before to install Obico.

**27/11/2023**
- Updated **M191** command, see [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section.

**23/11/2023 #2**
- Updated KAMP for K1 Series to remove underscore in macros. Please update your gcode_macro.cfg file, see [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section.

**23/11/2023**
- Updated script to v3.7 to add support for Obico and improve GUI.

**20/11/2023**
- Added support for **M191** command to control chamber fan in [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section.
- Added changes to support **M106 P3 Sxx** command for chamber fan in [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section.

**18/11/2023**
- Updated script to v3.6 to install OctoEverywhere in /usr/data/ folder (before /usr/share/). Please remove and reinstall it.

**17/11/2023**
- Updated script to v3.5 to fix IP address in System menu.
- Updated [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section to control motherboard fan.

**15/11/2023**
- Added new 1.3.2.20 official firmware.
- Added support for hotsname with Creality CR-10 SE.
- Updated script to v3.4 to add support for OctoEverywhere.

**05/11/2023**
- Added new [Change Wi-Fi location](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Change-Wi%E2%80%90Fi-location) section.

**03/11/2023**
- Added new [Fix printing Gcode from folder](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Fix-printing-Gcode-from-folder) section.

**02/11/2023**
- Fixed KAMP warning in Update Manager

**01/11/2023 #2**
- Updated script to v3.3. KAMP for K1 Series have now a repository (https://github.com/Guilouz/KAMP-for-K1-Series). It can be included in update manager for future updates. Please uninstall and reinstall KAMP.
- Updated [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section with new configuration.
- Added new [Update Manager](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Update-Manager) section.

**01/11/2023**
- Updated script to v3.2 to fix out of range error with KAMP. Please uninstall and reinstall it.
- Updated [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section with new configuration.
- Added firmware 1.3.2.14 provided by Creality which fixes issues related to version 1.3.2.8. Not yet published, use at your own risk!

**27/10/2023**
- Removed 1.3.2.8 firmware. Creality has removed the firmware from their servers due to several issues.

**23/10/2023**
- Updated script to v3.1:
  - Updated KAMP to latest version. Please uninstall and reinstall it.
  - Added changelog when new script version is available.

**22/10/2023**
- Updated [Change Hostname](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Change-Hostname) section.
- Updated script to v3.0 with new hostname service file for older firmwares than 1.3.2.8.

**21/10/2023**
- Added new [Reset Factory Settings](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Reset-Factory-Settings) section.

**19/10/2023**
- Updated for new 1.3.2.8 firmware.

**18/10/2023**
- Updated [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section.
- Updated [Fix issue with Input Shaper](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Fix-issue-with-Input-Shaper) section.

**11/10/2023**
- Updated script to v2.9 for another Entware install fix.

**10/10/2023**
- Updated script to v2.8 to fix Entware install issue.
- Improved Timelapse render.

**09/10/2023**
- Updated script to v2.7:
  - Added a new system menu to display some system information.
  - Fixed typo.

**08/10/2023**
- Added [Useful Links](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Useful-Links) section.
- Updated script to v2.6:
  - It's now possible to update the script to the latest version directly from the script.
  - Now allow lower and upper case for inputs.
  - Fixed KAMP folder path.

**07/10/2023**
- Updated script to v2.5:
  - Simplified KAMP installation. Updated [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section.
  - Klipper Gcode Shell Command can now be installed alone.

**06/10/2023**
- Updated script to v2.4 to allow to remove Entware and all installed packages.

**05/10/2023**
- Updated script to v2.3 to allow to control camera settings.
- Added new [Camera Settings Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Camera-Settings-Control) section.

**02/10/2023**
- Updated script to v2.2:
  - Improved script code.
  - Added fix for KAMP mesh issue (please remove and reinstall it) and not needed anymore to edit manually custom_macro.py file.
  - Added informations menu to know what is installed or not.
  - Other fixes.

**29/09/2023**
- Fixed "TLS error from peer" in script (thanks to [MuaiyadTSB](https://github.com/MuaiyadTSB)).
- Updated script to v2.1 to allow control fans when cleaning the nozzle.
- Added new [Improve Fans Control](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Improve-Fans-Control) section.

**28/09/2023**
- Updated script to v1.9 to remove TLS certificate validation when downloading files.
- Updated script to v2.0 to add support for motherboard buzzer.
- Added new [Use Motherboard Buzzer](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-Motherboard-Buzzer) section.

**23/09/2023**
- Updated Custom Boot Display for K1.

**22/09/2023**
- Updated script to v1.8 with more warnings.
- Moonraker.tar file updated to allow uploading files larger than 98MB to Web Interface (The /tmp folder used by Moonraker has a size of 98.1M, it has been moved to the /usr/data/moonraker/tmp folder). Please remove and reinstall Moonraker from Helper Script.

**21/09/2023**
- Updated script to v1.7 to install Custom Boot Display and restore stock one.

**18/09/2023**
- Updated [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section.
- Updated script to v1.6 to install/remove Hostname Service and add user confirmation before install/remove.
- Added new [Change Hostname](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Change-Hostname) section.
- Updated [Boards Layout](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Boards-Layout) section.

**17/09/2023**
- Updated script to v1.5 to install/remove Moonraker Timelapse.
- Reworked script with menus.
- Add new [Use Timelapse](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-Timelapse) section.
- Add new [Use KAMP](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Use-KAMP) section.

**16/09/2023:**
- Fix multiple instances when installing Moonraker.
- Updated script to v1.3 to install/remove Mobileraker Companion.
- Updated script to v1.4 to install/remove KAMP.

**15/09/2023:**
- Updated Wiki to use latest Creality Rooted firmware .

**04/09/2023:**
- Fixed macros indentation.

**03/09/2023:**
- Updated macros.

**02/09/2023:**
- Added new [Useful Macros](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Useful-Macros) section.

**31/08/2023:**
- Added new rooted firmware v1.3.1.28 for K1.

**27/08/2023:**
- Added new [Install Entware](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Install-Entware) section.
- Added profiles for OrcaSlicer and Creality K1.

**20/08/2023:**
  - Updated OrcaSlicer profiles.

**18/08/2023:**
- Added new rooted firmware v1.3.1.19 for K1 Max.
- Added [Update Moonraker](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Update-Moonraker) section.
- Added [Install Mainsail](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Install-Mainsail) section.

**10/08/2023:**
- Added [Permanent Moonraker Configuration](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Permanent-Moonraker-Configuration) section.

**08/08/2023:**
- Improved [Fix issue with Input Shaper](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Fix-issue-with-Input-Shaper) section.
- Updated OrcaSlicer profile to roll back wall generator to classic mode.

**06/08/2023:**
  - Updated OrcaSlicer profile to shutdown fans after print.

**04/08/2023:**
  - Starting repo.