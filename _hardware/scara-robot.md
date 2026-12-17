---
title: "SCARA Robot"
permalink: /hardware/scara-robot/
excerpt: "SCARA manipulator CAD assembly, motion, electronics and kinematic analysis."
tags: [SCARA, manipulator, CAD, robotics, kinematics]
---

# Project overview

This project page is the technical home for the SCARA (Selective Compliance Assembly Robot Arm) design. It is arranged to hold the CAD assembly, model walkthrough, simulation, circuit, software, kinematic derivations and results.

**Available project repository:** [SCARA-Robot on GitHub](https://github.com/muneerahmedkhokhar53-wq/SCARA-Robot). The repository contains the current project README, SOLIDWORKS assembly, demonstration video and design infographic.

## CAD design

- [SCARA Robot GitHub repository](https://github.com/muneerahmedkhokhar53-wq/SCARA-Robot)
- [SOLIDWORKS assembly — Assem1.SLDASM](https://github.com/muneerahmedkhokhar53-wq/SCARA-Robot)
- [STEP/STL exports and drawings — add when published](https://github.com/muneerahmedkhokhar53-wq/SCARA-Robot)

For browser-friendly preview, add a GLB export to `assets/models/scara-robot/`.

## CAD model video

- [SCARA ROBOT demonstration video](https://github.com/muneerahmedkhokhar53-wq/SCARA-Robot)

When possible, add a direct MP4 or embedded video preview here and include a short walkthrough of the assembly and joint motion.

## Simulation

Simulation files and numerical outputs have not yet been linked on this page.

Add the simulator project, model assumptions, joint constraints, solver settings, trajectory tests and collision checks when available.

## Circuit and electronics

Circuit diagram, controller wiring, motor drivers, actuator specifications and power-distribution details: **Pending documentation**.

Upload schematic and wiring files to `assets/circuits/scara-robot/`.

## Source code

Controller firmware, motion scripts and setup instructions: **Pending documentation**.

Upload source files to `assets/code/scara-robot/` and list required libraries and hardware connections.

## Kinematics

For a planar two-revolute-joint SCARA arm, a common horizontal-plane position model is:

$$
x = a_1\cos\theta_1 + a_2\cos(\theta_1+\theta_2)
$$
$$
y = a_1\sin\theta_1 + a_2\sin(\theta_1+\theta_2)
$$

Here `a1` and `a2` are link lengths and `theta1`, `theta2` are joint angles. The vertical axis and any wrist rotation must be added according to the actual CAD architecture. Do not use this simplified model as a final robot model until the joint arrangement and dimensions are confirmed.

## Results and validation

Add verified outputs as they become available:

- Joint range and reachable workspace.
- Forward/inverse kinematics test cases.
- Trajectory tracking and motion-study comparison.
- Collision and singularity checks.
- Simulation-versus-measurement comparison, if physical tests are performed.

**Current status:** CAD assembly and demonstration media are available in the linked repository; simulation, circuit, code and validated results remain to be documented.
