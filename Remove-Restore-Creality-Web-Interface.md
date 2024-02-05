This allows to remove Creality Web interface and replace it with Fluidd or Mainsail Web interface on port 80.

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

<br />

## Remove Creality Web interface

- In the script, enter in `[Customize] Menu` by typing `3` and validate with `Enter` and install `Remove Creality Web Interface`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Customize_Menu.png">

- The script detects whether Fluidd or Mainsail is installed and will override Creality's default interface.
  
  If both Fluidd and Mainsail are installed, the script will ask you which Web interface you want to replace Creality's default interface.

- You will then be able to connect to:

  - Fluidd using the following URL: `http://xxx.xxx.xxx.xxx` by replacing **xxx.xxx.xxx.xxx** by your local IP address (`http://xxx.xxx.xxx.xxx:4408/` also remaining accessible) if you chose Fluidd as your default Web interface

  or

  - Mainsail using the following URL: `http://xxx.xxx.xxx.xxx` by replacing **xxx.xxx.xxx.xxx** by your local IP address (`http://xxx.xxx.xxx.xxx:4409/` also remaining accessible) if you chose Mainsail as your default Web interface

<br />

## Restore Creality Web interface

- In the script, enter in `[Customize] Menu` by typing `3` and validate with `Enter` and install `Restore Creality Web Interface`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Customize_Menu.png">

- You will recover the classic use:

  - Creality Web interface accessible with the following URL: `http://xxx.xxx.xxx.xxx` by replacing **xxx.xxx.xxx.xxx** by your local IP address

  - Fluidd Web interface accessible with the following URL: `http://xxx.xxx.xxx.xxx:4408` by replacing **xxx.xxx.xxx.xxx** by your local IP address

  - Mainsail Web interface accessible with the following URL: `http://xxx.xxx.xxx.xxx:4409` by replacing **xxx.xxx.xxx.xxx** by your local IP address 

<br />
