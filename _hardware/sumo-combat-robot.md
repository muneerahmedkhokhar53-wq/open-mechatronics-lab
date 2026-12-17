---
title: "Sumo Combat Robot"
permalink: /hardware/sumo-combat-robot/
excerpt: "Sumo robot mechanical design, opponent sensing, drive electronics, control logic and testing."
tags: [sumo-robot, combat-robotics, embedded-systems, sensors, CAD]
---

# Project overview

This page documents the Sumo Combat Robot as a complete mechatronics system: chassis and CAD, drive train, opponent detection, embedded control, electronics, simulation and test results.

**Development status:** Project documentation framework. Add the verified robot-specific specifications and media before publishing performance claims.

## CAD design

- Native SOLIDWORKS parts and assembly: Pending upload.
- STEP/STL exports: Pending upload.
- Dimensioned drawings and chassis layout: Pending upload.
- Exploded view and bill of materials: Pending upload.

Store files in `assets/cad/sumo-combat-robot/`.

## CAD model video

Assembly walkthrough, drivetrain explanation and mechanism demonstration: **Pending upload**.

Store video in `assets/videos/sumo-combat-robot/`.

## Simulation

Add the simulator and version, wheel-ground contact assumptions, mass/inertia properties, motor model, traction assumptions and test scenarios.

- Full robot simulation: Pending.
- Drive and turning tests: Pending.
- Sensor coverage visualization: Pending.

## Circuit and electronics

Document the controller, motor drivers, battery and regulators, wiring, sensor placement, current limits and emergency-stop method.

- Circuit schematic: Pending upload.
- Wiring diagram and pin map: Pending upload.
- Electrical bill of materials: Pending verification.

## Source code

Upload firmware and any supporting desktop tools to `assets/code/sumo-combat-robot/`.

Document sensor polling, opponent-detection conditions, motor-control states, timeout behaviour and how the robot transitions between search, approach and attack modes.

## Kinematics and motion model

For a differential-drive approximation with wheel radius `r`, track width `b`, and left/right wheel angular velocities `omega_L` and `omega_R`:

$$
v = \frac{r}{2}(\omega_R+\omega_L), \qquad
\dot{\psi} = \frac{r}{b}(\omega_R-\omega_L)
$$

Use this model only if the final drivetrain is differential drive. If the robot uses another wheel arrangement, replace it with the matching kinematic model and coordinate definitions.

## Results and validation

Publish measured and simulated results separately. Useful records include:

- Opponent detection range and sensor field of view.
- Detection latency and false-positive rate.
- Straight-line speed, turning behaviour and stopping distance.
- Battery voltage under load and motor current.
- Match-test outcomes and repeatability.

No performance values are claimed until test data is uploaded.
