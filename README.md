> **This project is now part of Wells Suite** — [https://wells.kirkkeel.com](https://wells.kirkkeel.com) (public repository link to be added).
> Active development continues in Wells Suite; this standalone repository is kept for reference.

# Kill Sheet — Kirk Keel

Interactive IADC WellSharp well control kill sheet with directional rounding rules, stroke schedules, live choke tracking, and printable kill sheets.

- **Live site:** https://kill.kirkkeel.com
- **Author:** Kirk Keel (https://kirkkeel.com)

## Features

- Wait & Weight, Driller's Method, Volumetric, and Bullhead workflows
- Oilfield US (`ppg`, `psi`, `ft`, `bbl`), Metric, and API unit switching
- IADC WellSharp directional rounding rules (see `docs/IADC_ROUNDING_RULES.md`)
- Printable kill sheet, stroke schedule CSV, PNG kill plot, and live choke deviation tracking

## Build & Test

`src/index.html` is a self-contained static bundle built from `src/component.js`.

```bash
# Run calculation tests
node tests/test_iadc_calculations.js

# Rebuild src/index.html after editing src/component.js
python scripts/build_bundle.py
```
