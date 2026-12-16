---
title: "Tendon-Driven Continuum Robot (TDCR)"
permalink: /hardware/project-1/
excerpt: "Mechanical design, tendon routing and kinematic modelling for a two-section continuum robot."
tags: [continuum-robotics, tendon-driven, CAD, kinematics]
---
## Project overview
This project documents a tendon-driven continuum robot with two bending sections. The aim is to publish the mechanical design, kinematic assumptions, simulation workflow and reproducible engineering data.

**Development status:** CAD and analytical modelling template. Replace placeholders with verified measurements and results before presenting them as validated findings.

## Interactive 3D CAD preview
Upload `assets/models/tdcr-assembly.glb` to enable this viewer.
<model-viewer src="{{ '/assets/models/tdcr-assembly.glb' | relative_url }}" alt="Tendon-driven continuum robot CAD assembly" camera-controls auto-rotate shadow-intensity="1" exposure="1"></model-viewer>

## Mechanical architecture
The design concept uses two tendon-driven bending sections. Each section has a flexible backbone and tendon paths routed through spacer/disc structures. Tendon displacement produces curvature; coordinated actuation changes bending direction and magnitude.

Record section lengths, tendon count and angular locations, routing radii, disc count/spacing/thickness/material, actuator and spool dimensions, joint limits and collision clearances.

## Bill of Materials
| Item | Component | Qty. | Specification |
|---|---|---:|---|
| 1 | Backbone | 2 | Material and dimensions TBD |
| 2 | Spacer discs | TBD | CAD-defined geometry |
| 3 | Tendons | TBD | Cable type, diameter and rated load TBD |
| 4 | Actuators | TBD | Selection pending torque analysis |
| 5 | Spools / pulleys | TBD | Effective radius and retention TBD |
| 6 | Frame and fasteners | TBD | Design-specific |
| 7 | Controller and drivers | TBD | Electrical architecture TBD |

## CAD downloads
Place released files in `assets/cad/` and replace these links:
- [Assembly STEP](#)
- [Assembly STL](#)
- [SOLIDWORKS assembly](#)
- [Engineering drawings](#)

## Kinematics: piecewise constant curvature
For a section approximated by constant curvature, define bending angle $\theta$, curvature $\kappa$, arc length $L$, and bending-plane orientation $\phi$:
$$
\kappa = \frac{\theta}{L}, \qquad R = \frac{1}{\kappa}
$$
For a tendon at radial offset $d_i$ and angular location $\alpha_i$, one idealized tendon-length relation is:
$$
\ell_i = L - d_i\theta\cos(\phi-\alpha_i)
$$
The sign convention must be checked against the CAD coordinate frame. For three equally spaced tendons, use $\alpha_i \in \{0, 2\pi/3, 4\pi/3\}$ only if this matches the actual geometry.

For two sections, compose transforms in physical order: $T_0^2 = T_0^1 T_1^2$. Derive each transform from the actual frame definitions and backbone assumptions.

## Simulation and validation plan
1. Verify CAD dimensions and coordinate frames.
2. Derive tendon displacement-to-curvature mapping for actual routing geometry.
3. Implement forward kinematics and compare against a CAD motion study.
4. Sample workspace and check self-collision and actuator limits.
5. Report numerical error, solver tolerances and parameter sensitivity.
6. Separate analytical, simulated and experimentally measured results.

## Research data to publish
CAD revision and units, tendon routing dimensions, material properties, motor torque and spool radius, solver settings and physical validation status.

## Contributing
Open an issue or submit a pull request with CAD revisions, derivations, test cases or documentation improvements. Include screenshots and explain how each change was verified.
