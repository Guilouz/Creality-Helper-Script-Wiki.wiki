This allows to control hotend and side fans during nozzle cleaning process to have quieter cooling.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Installation

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Nozzle Cleaning Fan Control`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- You can change the fan speed, open `nozzle-cleaning-fan-control.cfg` file located in `Helper-Script` folder:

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
