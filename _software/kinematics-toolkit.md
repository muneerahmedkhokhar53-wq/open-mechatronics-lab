---
title: "Robotics Kinematics Toolkit"
permalink: /software/kinematics-toolkit/
excerpt: "Starter template for reproducible Python and MATLAB robotics kinematics utilities."
tags: [python, matlab, kinematics]
---
## Overview
This page is the home for reusable kinematics and simulation code. Add source files, tests and versioned examples before describing a feature as implemented.

## Planned modules
- Homogeneous coordinate transforms and rotation utilities.
- Forward and inverse kinematics for serial manipulators.
- Workspace sampling and visualization.
- Piecewise constant curvature continuum-robot model.
- Numerical comparison and error reporting.

## Installation
```bash
git clone https://github.com/muneerahmedkhokhar53-wq/open-mechatronics-lab.git
cd open-mechatronics-lab
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate
python -m pip install --upgrade pip
pip install numpy scipy matplotlib sympy jupyter
```

## Example: homogeneous transform
```python
import numpy as np

def dh_transform(theta, d, a, alpha):
    """Return a standard Denavit-Hartenberg homogeneous transform."""
    ct, st = np.cos(theta), np.sin(theta)
    ca, sa = np.cos(alpha), np.sin(alpha)
    return np.array([
        [ct, -st * ca,  st * sa, a * ct],
        [st,  ct * ca, -ct * sa, a * st],
        [0.0,      sa,      ca,      d],
        [0.0,     0.0,     0.0,    1.0],
    ], dtype=float)
```

Add simulation GIFs to `assets/simulations/`. Each solver should include unit tests, analytical cases, tolerances, units and coordinate-frame documentation. Screenshots alone are not reproducible evidence.
