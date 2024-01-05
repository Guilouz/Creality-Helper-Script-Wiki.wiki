You can improve Bed Mesh just changing the interpolation from lagrange to bicubic.

<br />

> [!NOTE]
> **This procedures must be repeated if you update the firmware or if you restore the printer to default settings.**

<br />

- Open `printer.conf` file:

   - On original Fluidd Web Interface go to `Configuration` icon on the left side.
   - On original Mainsail Web Interface go to `Machine` tab on the left side.

- Search macro named `[bed_mesh]` setting and add this lines at the end:

  ```
  algorithm: bicubic
  bicubic_tension: 0.1
  ```

  Like that:

  ```
  [bed_mesh]
  speed: 150
  mesh_min: 5,5
  mesh_max: 295,295
  probe_count: 6,6
  fade_start: 5.0
  fade_end: 50.0
  algorithm: bicubic
  bicubic_tension: 0.1
  ```

- Then, click on `SAVE & RESTART` button in the top right corner.

  This is my result:

  <img width="1385" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Bed-Mesh/Bed_Mesh_01.png">

  <img width="2545" src="https://github.com/Guilouz/Creality-K1-and-K1-Max/blob/main/images/Improve-Bed-Mesh/Bed_Mesh_02.png">

<br />