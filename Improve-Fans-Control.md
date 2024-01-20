Here you can find different tips to improve fans control.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Improve hotend cooling at the end of printing

By default at the end of a print, the hotend is cooled by its fan which runs at 100%.

By making this change, the hotend fan speed will be reduced to 80% and the side fan will also be enabled at 40%. This allows faster and quieter cooling.

<br />

-  Open `gcode_macro.cfg` file:

   - On original Fluidd Web Interface go to `Configuration` icon on the left side.
   - On original Mainsail Web Interface go to `Machine` tab on the left side.

- Search macro named `[gcode_macro WAIT_TEMP_START]` and replace it by this one:

  ```
  [gcode_macro WAIT_TEMP_START]
  gcode:
    UPDATE_DELAYED_GCODE ID=wait_temp DURATION=1
    SET_PIN PIN=fan0 VALUE=210
    SET_PIN PIN=fan2 VALUE=210
  ```

- Then, search macro named `[gcode_macro WAIT_TEMP_END]` and replace it by this one:

  ```
  [gcode_macro WAIT_TEMP_END]
  gcode:
    UPDATE_DELAYED_GCODE ID=wait_temp DURATION=0
    M106 P0 S0
    M106 P2 S0
  ```

- Then, click on `SAVE & RESTART` button in the top right corner.

<br />

## Control chamber and motherboard fans

It's possible to trigger the back fan depending on the chamber temperature and the motherboard fan depending on the CPU temperature.

<br />

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Fans Control Macros`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- You can now change the trigger temperature of the chamber and motherboard fans here:

  <img width="615" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Fans-Control/Fan_01.png">

- You can also change the motherboard fan speed manually here:

  <img width="617" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Fans-Control/Fan_02.png">



- You can also use `Print chamber temperature` function in OrcaSlicer with **M141 Sxx** and **M191 Sxx** commands:

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Fans-Control/M191.png">


- You can also use `Exhaust fan` function in OrcaSlicer with **M106 P3 Sxx** command:

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Fans-Control/M106.png">

<br />

## Control fans when cleaning the nozzle

It's possible to control hotend and side fans during nozzle cleaning process. This allows quieter cooling.

<br />

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Nozzle Cleaning Fan Control`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- You can change the fan speed, open `nozzle-cleaning-fan-control.cfg` file located in 'Helper-Script' directory:

   - On original Fluidd Web Interface go to `Configuration` icon on the left side.
   - On original Mainsail Web Interface go to `Machine` tab on the left side.

- And change the `max_speed` value knowing that the max value is 1.0 (which corresponds to a speed of 100%).

  ```
  [prtouch_v2_fan]
  max_speed: 0.5
  ```

- Then, click on `SAVE & RESTART` button in the top right corner.

- During the nozzle cleaning process, the fans will now operate at the defined value.


<br />