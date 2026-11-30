# Verification status

This repository is a technical archive of a CAD reconstruction, patent text and historical images. It does not claim that structural or flight-safety validation has been completed.

## Status at publication

| Check | Status | Evidence required to close |
|---|---|---|
| STEP units | Identified as millimetres from the file header. | Preserve the source header and confirm imported FreeCAD units. |
| Assembly envelope | Not measured here. | Datum-based CAD measurement and comparison to the published 2.2 m rotor-tip span. |
| Component/material assignment | No materials assigned in the supplied FreeCAD document. | Approved material and laminate schedule. |
| Centre of gravity/inertia | Not calculated from the CAD. | Component mass list, locations and measured aircraft mass properties. |
| Interface strength | Not analysed. | Joint dimensions, material allowables, fasteners and load cases. |
| Composite beam strength/deflection | Not analysed. | Laminate definition, section geometry, boundary conditions and validated loads. |
| Modal/vibration response | Not analysed. | Mass/stiffness model, motor/propeller excitation range and test correlation. |
| Impact/collapsible-joint behaviour | Not tested or simulated. | Joint release criteria, impact conditions and instrumented test or validated transient model. |
| Eight-rotor coaxial installation | Documented as an optional configuration, not validated by the four-rotor model. | Complete configuration CAD, propulsion data, clearances, loads and test results. |

## Recommended analysis sequence

1. Establish assembly datums, units, part names and four/eight-rotor configurations.
2. Extract the overall envelope, motor-centre positions, beam sections and connector dimensions.
3. Reconcile article-reported product data with the CAD and label any differences.
4. Obtain approved material, laminate, insert and fastener data.
5. Build load cases from the actual Drake gross mass, propulsion data and mission envelope.
6. Screen the motor plates, beams, arm/body interfaces and shell load spreaders.
7. Run composite-aware static/modal analyses and correlate against physical tests before reporting margins.

Plots and numerical results should be added under `results/` only with their input data, assumptions, method and source files.
