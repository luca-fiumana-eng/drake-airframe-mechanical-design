# Verification status

This repository is a technical archive of a CAD reconstruction, patent text and historical images. It does not claim that structural or flight-safety validation has been completed.

## Recommended analysis sequence

1. Establish assembly datums, units, part names and four/eight-rotor configurations.
2. Extract the overall envelope, motor-centre positions, beam sections and connector dimensions.
3. Reconcile article-reported product data with the CAD and label any differences.
4. Obtain approved material, laminate, insert and fastener data.
5. Build load cases from the actual Drake gross mass, propulsion data and mission envelope.
6. Screen the motor plates, beams, arm/body interfaces and shell load spreaders.
7. Run composite-aware static/modal analyses and correlate against physical tests before reporting margins.

Plots and numerical results should be added under `results/` only with their input data, assumptions, method and source files.
