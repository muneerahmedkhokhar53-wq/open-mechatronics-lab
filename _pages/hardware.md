---
title: "Robotics Projects"
permalink: /hardware/
excerpt: "Explore CAD, simulation, electronics, source code, kinematics and results for each robot."
---

# Robotics project library

Select a robot to open its technical documentation. Every project page uses the same engineering structure so CAD, videos, simulations, circuits, code, kinematics and results are easy to find.

<div class="oml-project-grid">
  <article class="oml-project-card">
    <span class="oml-tag">01 • ROBOTIC MANIPULATOR</span>
    <h3>SCARA Robot</h3>
    <p>CAD assembly, joint architecture, workspace and manipulator kinematics.</p>
    <a href="{{ '/hardware/scara-robot/' | relative_url }}">View project details →</a>
  </article>
  <article class="oml-project-card oml-blue">
    <span class="oml-tag">02 • CONTINUUM ROBOTICS</span>
    <h3>Tendon-Driven Continuum Robot</h3>
    <p>Two bending sections, tendon routing, actuation and PCC kinematics.</p>
    <a href="{{ '/hardware/project-1/' | relative_url }}">View project details →</a>
  </article>
  <article class="oml-project-card oml-orange">
    <span class="oml-tag">03 • MOBILE ROBOTICS</span>
    <h3>Sumo Combat Robot</h3>
    <p>Opponent sensing, drive system, control electronics and combat strategy.</p>
    <a href="{{ '/hardware/sumo-combat-robot/' | relative_url }}">View project details →</a>
  </article>
  <article class="oml-project-card oml-purple">
    <span class="oml-tag">04 • TRANSFORMABLE MECHANISM</span>
    <h3>Transformer Robot</h3>
    <p>Transformation mechanism, linkages, actuator layout and motion sequence.</p>
    <a href="{{ '/hardware/transformer-robot/' | relative_url }}">View project details →</a>
  </article>
  <article class="oml-project-card oml-green">
    <span class="oml-tag">05 • AUTONOMOUS MOBILE ROBOT</span>
    <h3>Four-Wheel Rover</h3>
    <p>Four-wheel chassis, drive control, sensors and navigation architecture.</p>
    <a href="{{ '/hardware/four-wheel-rover/' | relative_url }}">View project details →</a>
  </article>
</div>

## Project documentation standard

Each project page contains:
1. Overview and development status
2. CAD files and engineering drawings
3. CAD model walkthrough video
4. Simulation files and methodology
5. Circuit diagrams and electronics
6. Source code and setup instructions
7. Kinematic model and calculations
8. Results, plots and validation notes

## File conventions

- Native CAD: `.SLDPRT`, `.SLDASM`
- Neutral CAD: `.STEP` / `.STP`
- Mesh: `.STL`
- Interactive preview: `.GLB`
- Drawings and circuit diagrams: `.PDF`, `.PNG`, `.SVG`
- Videos: `.MP4`
- Source code: `.INO`, `.PY`, and project-specific source files

Include units, revision, dependencies, license and validation notes with every release. Upload files into the matching project folder under `assets/`; replace each pending link on the project page when a file is ready.
