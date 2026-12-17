---
title: "Tendon-Driven Continuum Robot"
permalink: /hardware/project-1/
excerpt: "A two-section tendon-driven continuum manipulator with CAD, simulation and piecewise-constant-curvature modelling."
tags: [continuum-robotics, tendon-driven, CAD, kinematics, simulation]
---

# Project overview

This project documents a tendon-driven continuum robot with two bending sections. The technical record is organized around mechanical design, tendon routing, actuation, simulation, electronics and kinematics.

**Development status:** CAD and modelling documentation are in progress. Files, simulation outputs and experimental measurements will be linked only when they are available and verified.

## CAD design

Store native and exchange-format files in `assets/cad/continuum-robot/`.

- [SOLIDWORKS assembly — pending](#)
- [STEP assembly — pending](#)
- [STL parts — pending](#)
- [Engineering drawings — pending](#)
- [Open CAD asset folder](https://github.com/muneerahmedkhokhar53-wq/open-mechatronics-lab/tree/main/assets/cad)

## CAD model video

Upload the assembly walkthrough or motion-study recording to `assets/videos/continuum-robot/`.

**CAD walkthrough video:** Pending upload.

## Simulation

Document the simulator, model version, coordinate frames, tendon constraints, material assumptions, solver settings and collision checks.

- Simulation project: Pending upload.
- Motion-study video: Pending upload.
- Simulation plots and exported data: Pending upload.

## Circuit and electronics

Publish the complete wiring diagram, controller pin map, motor-driver interface, power distribution and emergency-stop approach.

- Circuit schematic: Pending upload.
- Wiring diagram: Pending upload.
- Bill of materials: Pending verification.

## Source code

Upload controller firmware and analysis scripts to `assets/code/continuum-robot/`. Include dependency versions, wiring assumptions and run instructions.

- Firmware: Pending upload.
- Kinematics scripts: Pending upload.
- Simulation scripts: Pending upload.

## Kinematics

The piecewise-constant-curvature (PCC) model approximates each bending section as a circular arc. For a section with bending angle `theta` and arc length `L`:

$$
\kappa = \frac{\theta}{L}, \qquad R = \frac{1}{\kappa}
$$

For a tendon at radial offset `d_i` and angular position `alpha_i`, an idealized tendon-length relation is:

$$
\ell_i = L - d_i\theta\cos(\phi-\alpha_i)
$$

The sign convention and tendon positions must be checked against the final CAD coordinate frame. For a two-section robot, compose section transforms in physical order:

$$
T_0^2 = T_0^1 T_1^2
$$

The forward and inverse models, Jacobian, workspace and singularity analysis will be added with the verified geometry and frame definitions.

## Results and validation

No numerical performance result is claimed on this page yet. Add the following when computed or measured:

- CAD-to-kinematics pose comparison.
- End-effector workspace plots.
- Tendon displacement versus bending angle.
- Actuator travel and torque estimates.
- Collision and joint-limit checks.
- Experimental measurements, if physical tests are performed.

Clearly label every result as analytical, simulated or experimentally measured.

## Contribute

Suggestions, CAD revisions, derivations and reproducible test cases are welcome through the [GitHub repository](https://github.com/muneerahmedkhokhar53-wq/open-mechatronics-lab).
