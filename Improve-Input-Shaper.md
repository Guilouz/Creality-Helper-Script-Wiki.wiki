After finding, Creality blocked the Input Shaper results on the 'ei' shaper via a macro in latest firmwares.

This therefore means that regardless of the measured resonances, the 'ei' shaper will always be selected.

Moreover the resonances of the X axis are never measured.
The resonance test is performed on the Y axis and the same result is also applied to the X axis.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Explanations

Here are the tests that demonstrate this:

- Running `SHAPER_CALIBRATE AXIS=X` command, this is the result:

  <img width="800" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/IS_01.png">

- And result for X axis have been saved in `printer.cfg` file:

  <img width="693" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/IS_02.png">

- Now running `SHAPER_CALIBRATE AXIS=Y` command, this is the result:

  <img width="1000" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/IS_03.png">

- We see here that the result of the Y axis is also applied to the X axis and result have been saved in `printer.cfg` file:

  <img width="679" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/IS_04.png">

- The X axis shaper measured just before was overwritten by the value measured on Y axis.

<br />

## How to fix that

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Improved Shapers Calibrations`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

> [!NOTE]
> You can't install `Improved Shapers Calibrations` if you already have installed `Guppy Screen` because it already has these features.

<br />

- Run `INPUT_SHAPER_CALIBRATION` macro to measure the X and Y axis resonances and save results in printer.cfg file.

<br />

## Extras

- You can test X and Y axis resonances and generate graphs by running `TEST_RESONANCES_GRAPHS` macro (or `GUPPY_SHAPERS` macro with Guppy Screen). More info [here](https://github.com/Frix-x/klippain-shaketune/blob/main/docs/macros/axis_tuning.md).

  <img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/Resonances_Graph_Description.png">

- You can perform a custom half-axis test to analyze and compare the frequency profiles of individual belts by running `BELTS_SHAPER_CALIBRATION` macro (or `GUPPY_BELTS_SHAPER_CALIBRATION` macro with Guppy Screen). More info [here](https://github.com/Frix-x/klippain-shaketune/blob/main/docs/macros/belts_tuning.md).

  <img src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Fix-issue-with-Input-Shaper/Belts_Graph_Description.png">

- You can maintain a specified excitation frequency for a period of time to diagnose and locate a vibration source by running `EXCITATE_AXIS_AT_FREQ` macro.

<br />