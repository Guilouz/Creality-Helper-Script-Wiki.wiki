Klipper Adaptive Meshing & Purging is an extension that allows you to generate a mesh only in the area you really need it: where you print!

Since the mesh area will be smaller, the mesh can be much more dense. Imagine making a 3x3 mesh, but the size of a [3DBenchy](https://www.3dbenchy.com/)!

KAMP also works if prints are started directly through the printer screen by checking the `Calibration` box before starting printing.

More info about KAMP here: [Github](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging)

<br />

> [!NOTE]
> This procedure must be repeated if you update the firmware or if you restore the printer to default settings.**

<br />

## Installation

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Klipper Adaptive Meshing & Purging`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

<br />

## Configuration

All settings for KAMP are configured by Helper Script, you just need to make sure that `Label Objects` setting is enabled in your slicer.

  - For OrcaSlicer: In `Others` tab, check `Exclude objets` setting
  - For Creality Print: Under `Parameter Config`, check `Exclude Objects` setting in `Experimental` tab
  - For PrusaSlicer: Make sure G-code flavor is set to `Klipper` in `Printer Settings > General > Firmware > G-code flavor` and change the `Label Objects` setting to `Firmware-specific` in `Print Settings > Output options > Output file > Label objects`

<br />