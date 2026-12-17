---
title: "Four-Wheel Rover"
permalink: /hardware/four-wheel-rover/
excerpt: "Four-wheel mobile robot platform covering chassis CAD, drive control, sensing, simulation and navigation."
tags: [four-wheel-rover, mobile-robotics, embedded-systems, CAD, control]
---

# Project overview

This page documents a four-wheel rover as a mobile robotics platform. It provides a single place for the chassis and drivetrain CAD, model video, simulation, circuit diagrams, control software, kinematics and test results.

**Development status:** Documentation framework. Confirm the exact drive arrangement, sensor suite and controller before publishing detailed specifications.

## CAD design

- Native SOLIDWORKS assembly and parts: Pending upload.
- STEP/STL exports: Pending upload.
- Chassis drawings and wheel layout: Pending upload.
- Exploded view and bill of materials: Pending upload.

Store files in `assets/cad/four-wheel-rover/`.

## CAD model video

Add a CAD assembly walkthrough and a video showing steering/drive configuration and sensor placement.

**CAD walkthrough:** Pending upload.

Store video in `assets/videos/four-wheel-rover/`.

## Simulation

Add the simulation project, wheel-ground contact model, mass/inertia values, motor characteristics, sensor configuration and environment.

- Rover motion simulation: Pending.
- Turning-radius and obstacle tests: Pending.
- Sensor/navigation simulation: Pending.

## Circuit and electronics

Document controller, motor driver, battery, voltage regulation, wheel motor wiring, sensor interfaces and power budget.

- Circuit schematic: Pending upload.
- Wiring and pin map: Pending upload.
- Power budget: Pending verification.

Store files in `assets/circuits/four-wheel-rover/`.

## Source code

Upload embedded firmware, teleoperation or autonomy scripts and setup instructions to `assets/code/four-wheel-rover/`.

Include controller pin mapping, communication protocol, sensor calibration, motor direction conventions and library dependencies.

## Kinematics

For a differential-drive rover, the planar model can be written using wheel radius `r`, track width `b`, and left/right wheel angular velocities:

$$
v = \frac{r}{2}(\omega_R+\omega_L), \qquad
\dot{\psi} = \frac{r}{b}(\omega_R-\omega_L)
$$

A four-wheel rover may use differential, skid-steer, Ackermann or another drive configuration. Select the correct model only after confirming the steering and drivetrain design; the equation above is not universal to all four-wheel platforms.

## Results and validation

Publish measured results with units, test conditions and repeatability:

- Maximum and controllable speed.
- Turning radius and odometry error.
- Obstacle/sensor detection performance.
- Runtime and battery voltage under load.
- Simulation-to-hardware comparison, if physical tests are performed.

No numerical performance claims are made until results are verified and uploaded.
