<p align="center">
  <img src="docs/images/hero.png" alt="space-port: rocket attitude from an MPU6050, shown live in 3D" width="100%">
</p>

<p align="center">
  <img alt="sensor" src="https://img.shields.io/badge/sensor-MPU6050-222222?style=flat-square">
  <img alt="filter" src="https://img.shields.io/badge/filter-complementary-222222?style=flat-square">
  <img alt="UI" src="https://img.shields.io/badge/UI-Processing%203D-222222?style=flat-square">
  <img alt="sim" src="https://img.shields.io/badge/sim-MATLAB-222222?style=flat-square">
</p>

<p align="center">
  <b>Estimate a rocket's tilt from a cheap IMU and watch it move on screen in real time.</b><br>
  Arduino, a complementary filter and a Processing 3D model.
</p>

---

## Why this exists

A gyroscope is smooth but drifts. An accelerometer does not drift but is noisy and is fooled by acceleration. Rocket avionics need both, and the simplest way to combine them is a complementary filter. This project implements one on an Arduino and shows the result as a 3D rocket.

## How it works

![MPU6050 into a complementary filter, over serial to a Processing 3D rocket. Diagram by the author.](docs/images/flow.png)

The filter blends the integrated gyro rate with the accelerometer's tilt estimate:

```
angle = 0.96 × (angle + gyro_rate × dt) + 0.04 × accel_angle
```

With α = 0.96 the gyro dominates over short times and the accelerometer slowly pulls the estimate back, which removes drift.

## Features

- Roll and pitch at 115200 baud, ready for any serial plotter.
- A Processing sketch that loads a rocket `.obj` model and rotates it live.
- Simulators in Processing and MATLAB to test the visualiser without hardware.

## Quickstart

1. Upload `imu.ino` to an Arduino with an MPU6050 on I²C.
2. Open `SimIMU/SimRocket/SimRocket.pde` in Processing, set the serial port and the path to your rocket model, and run.

## Repository layout

```
imu.ino                     MPU6050 + complementary filter
SimIMU/SimRocket/           Processing 3D viewer
SimIMU/matSim/              MATLAB serial simulator
SimIMU/mpu6050ForImuProcessing/   Arduino sketch for the viewer
```

## Limitations and next steps

- Yaw is not estimated; that needs a magnetometer.
- The serial port and model path are hardcoded in the Processing sketch.
- Under rocket thrust the accelerometer no longer measures gravity alone, so a flight version should reduce the accelerometer weight during the burn.

## Credits

Built by Teerathap Yaisungnoen.

## License

No license file yet. All rights reserved until one is added.
