---
title: "Welcome to Open Mechatronics Lab: A Practical View of Robot Kinematics"
date: 2026-12-16
categories: [robotics, kinematics]
tags: [continuum-robotics, education, simulation]
---
Welcome to Open Mechatronics Lab: an open learning space for mechanical design, CAD, simulation and robotics mathematics.

The purpose of this platform is to make robotics work easier to inspect and reproduce. A useful project page connects CAD geometry to the mathematical model, explains assumptions, and provides parameters for another student to repeat the analysis.

## Why kinematics matters
Kinematics describes motion without directly modelling the forces that cause it. In a serial robot, forward kinematics maps joint variables to an end effector pose:
$$
{}^{0}T_n = {}^{0}T_1 {}^{1}T_2 \cdots {}^{n-1}T_n
$$
The order and frame convention matter: matrix multiplication is not commutative.

## Beyond a single modelling approach
Denavit Hartenberg parameters are useful for many serial manipulators. Continuum robots may instead be approximated using piecewise constant curvature (PCC), where each section is represented using a constant curvature arc. For arc length $L$ and bending angle $\theta$:
$$
\kappa = \frac{\theta}{L}
$$
A tendon at radial offset $d_i$ and angular position $\alpha_i$ has the idealized length:
$$
\ell_i = L - d_i\theta\cos(\phi-\alpha_i)
$$
This depends on geometry and sign convention. Real systems may require corrections for tendon friction, backbone extension, routing offsets, backlash, elastic deformation and manufacturing tolerances.

## A disciplined engineering workflow
1. Define coordinate frames, units and geometric parameters.
2. Build and constrain the CAD assembly.
3. Derive the kinematic model from the actual mechanism.
4. Implement the model in a numerical environment.
5. Compare analytical predictions with a CAD motion study.
6. Quantify error and state what has not been physically validated.

The platform will grow around a tendon driven continuum robot, a SOLIDWORKS humanoid design study, and an AI vision guided four wheel mobile robot. Each project will progressively gain CAD files, source code, simulations, derivations and build notes.

A simulation is evidence about a model under stated assumptions; it is not proof that a physical robot will behave identically. Planned, simulated and experimentally measured results must be labelled separately.
