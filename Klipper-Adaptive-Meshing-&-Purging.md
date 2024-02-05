This allows to install Klipper Adaptive Meshing & Purging modified build to works with K1 Series.

Klipper Adaptive Meshing & Purging is an extension that allows you to generate a mesh only in the area you really need it.

More info about KAMP here: [Github](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging)

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Installation

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Klipper Adaptive Meshing & Purging`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

> [!NOTE]
> You can update KAMP with Update Manager when a new version is available.

<br />

## Configuration

All settings for KAMP are configured by Helper Script, you just need to make sure that `Label Objects` setting is enabled in your slicer.

  - For OrcaSlicer: In `Others` tab, check `Exclude objets` setting
  - For Creality Print: Under `Parameter Config`, check `Exclude Objects` setting in `Experimental` tab
  - For PrusaSlicer: Make sure G-code flavor is set to `Klipper` in `Printer Settings > General > Firmware > G-code flavor` and change the `Label Objects` setting to `Firmware-specific` in `Print Settings > Output options > Output file > Label objects`

<br />