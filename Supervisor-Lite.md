This installs Supervisor Lite, which allows to manage services with Moonraker.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Installation

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Supervisor Lite`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

- Once installed you can restart and stop service with Moonraker in Update Manager or on Web Interfaces:

  | Fluidd   | Mainsail                           |
  | :---------: | :----------------------------------: |
  |  ![Fluidd](https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Supervisor-Lite/Supervisor_Fluidd.png)  | ![Mainsail](https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Supervisor-Lite/Supervisor_Mainsail.png)  |

- It can be also used in SSH with this command:

  ```
  /usr/bin/supervisorctl [command] <service>
  ```

  **Commands include:** `status` `stop` `start` `restart`

  <img width="600" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Supervisor-Lite/Supervisor_SSH.png">

<br />
