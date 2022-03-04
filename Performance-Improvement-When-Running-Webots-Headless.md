Running Webots on a remote computer with a GUI displayed locally may slow down the simulation speed, compared to running headless. To show the difference in performance, we run a simple simulation getting camera images every timestep in both configurations. See [Start Webots](https://github.com/cyberbotics/optima/wiki/Start-Webots) to know more about the two different ways of starting Webots.

The simulation duration is 60 seconds (real time) and we compare the real elapsed time and the simulated elapsed time. The simulation is run in fast mode. The numbers given in the table below represent the ratio of simulated time over real time for different camera image resolutions. No GPU is available on Jumax, thus the rendering is relatively slow.

<div align="center">

| Image resolution | GUI but no rendering | Headless |
| ---------------- | -------------------- | -------- |
| 10x10   | 18.3 | 25.9 |
| 30x30   | 13.3 | 21.1 |
| 50x50   | 10.2 | 12.2 |
| 70x70   | 7.6  | 12.1 |
| 90x90   | 9.4  | 13.3 |
| 110x110 | 7.8  | 9.5  |
| 130x130 | 6.0  | 8.3  |
| 150x150 | 6.4  | 8.3  |
| 200x200 | 5.7  | 7.6  |
| 250x250 | 4.9  | 7.0  |
| 300x300 | 5.3  | 7.1  |
| 400x400 | 3.9  | 5.0  |
</div>

The speed is improved by a factor of 1.4 on average, which is significantly high. Running headless is therefore a good option to gain some performance when running on Jumax CPU.
