# Open Mechatronics Lab

Open-source hardware, CAD models, simulations and kinematics tutorials for robotics students and researchers.

**Owner:** [muneerahmedkhokhar53-wq](https://github.com/muneerahmedkhokhar53-wq)  
**Contact:** muneerahmedkhokhar53@gmail.com  
**Website:** https://muneerahmedkhokhar53-wq.github.io/open-mechatronics-lab/

## Repository structure
- `_hardware/`: robot hardware and CAD documentation.
- `_software/`: software and simulation documentation.
- `_posts/`: educational articles.
- `_pages/`: top-level site pages.
- `assets/cad/`: native and neutral CAD exports.
- `assets/models/`: web-ready GLB models.
- `assets/simulations/`: simulation media.

## Export SOLIDWORKS models
Rebuild and inspect the assembly, export STEP, convert to GLB using a trusted CAD workflow, verify scale/orientation/materials, then place the file in `assets/models/`. A GLB preview does not preserve parametric CAD history. Large binaries may be better hosted with Git LFS or Releases.

## Run locally
Install Ruby, Bundler and Jekyll, then run:
```bash
bundle install
bundle exec jekyll serve --livereload
```
Open `http://127.0.0.1:4000/open-mechatronics-lab/`.

## Enable GitHub Pages
In repository Settings → Pages, select **GitHub Actions** as the build and deployment source. The workflow in `.github/workflows/pages.yml` builds and deploys the site.

## Research quality
Label every result as analytical, simulated, estimated or experimentally measured. A rendered animation is not physical validation. Cite sources and disclose sponsored components. The MIT license applies to original code and documentation; third-party assets may require separate terms.
