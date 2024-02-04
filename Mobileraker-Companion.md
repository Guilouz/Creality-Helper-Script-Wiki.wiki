Mobileraker Companion allows to push notification for Klipper using Moonraker for Mobileraker phone App.

More info about Mobileraker Companion: [Here](https://github.com/Clon1998/mobileraker_companion)

More info about Mobileraker: [Here](https://mobileraker.com/)

<br />

> [!NOTE]
> **This procedure must be repeated after restoring the printer to factory settings.**

<br />

## Installation

- Make sure you have followed this [Helper Script Installation](https://github.com/Guilouz/Creality-K1-and-K1-Max/wiki/Helper-Script-Installation) section before.

- In the script, enter in `[Install] Menu` by typing `1` and validate with `Enter` and install `Mobileraker Companion`:

  <img width="900" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Installation-Helper-Script/Install_Menu.png">

<br />

## Download Mobileraker

<a href="https://play.google.com/store/apps/details?id=com.mobileraker.android"><img width="400" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/Mobileraker_Google_Play.png"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://apps.apple.com/us/app/mobileraker/id1581451248"><img width="400" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/Mobileraker_App_Store.png"></a>

<br />

## Configurations

- Start **Mobileraker** App and click on `Add Machine`:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/01.png">

- Then, click on `Advanced`:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/02.png">

- Configure this settings like that by replacing **xxx.xxx.xxx.xxx** by your printer's local IP address and click on `Test Connection`:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/03.png">

- If your configuration is correct, the test should return `Valid` status and you can click on `Continue`:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/04.png">

- Then, you can click on `To the Dashboard`:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/05.png">

- Your printer is now added and you can click on the 3 horizontal bars to display the menu:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/06.png">

- Click on `App Settings` to display application settings:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/07.png">

- In the **NOTIFICATION** section, you will see a warning, click on it and authorize the application notifications:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/08.png">

- You can now configure App settings like that:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/09.png">

- You can now test push notifications by enter this command in Console on Fluidd or Mainsail Web interface:

  ```
  M117 $MR$:Hi guy!|This message is a notification test.
  ```

- And you should receive this notification:

  <img width="350" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Mobileraker-Companion/10.png">

<br />