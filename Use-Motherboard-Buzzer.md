It's possible to use the buzzer integrated into the motherboard to play a sound during certain actions.

<br />

> [!NOTE]
> **This procedure must be repeated if you update the firmware or if you restore the printer to default settings.**

<br />

## Installation

- Make sure you have followed this [Installation Helper Script](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Installation-Helper-Script) section before.

- In the script, enter in `[Install Menu]` by typing `1` and validate with `Enter` and install `Buzzer Support`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- Then reboot your printer.

<br />

## Configuration

- You can use `BEEP` command where you want in macros to play a sound.

  Here is an example to play a sound when printing is complete:

  ```
  [gcode_macro END_PRINT]
  gcode:
    PRINT_PREPARE_CLEAR
    M220 S100
    M204 S500
    TURN_OFF_HEATERS
    M107 P1
    M107 P2
    END_PRINT_POINT
    BEEP
    WAIT_TEMP_START
    M84
  ```

<br />
