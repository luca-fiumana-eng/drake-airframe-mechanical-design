# CAD measurements, mass properties and clearances

## Coordinate and unit basis

The STEP header declares millimetres for length. Before publishing dimension tables, identify the global assembly datum and confirm all part placements and transforms. The source CAD is a reconstruction; its dimensions should be cross-checked against the historical article and any original drawings available.

Italdron's article reports a 2.2 m rotor-tip-to-rotor-tip span. This provides an external comparison value, not a dimension already verified in this model. The model's measured span should be reported with the measurement path and configuration, including propeller size and whether the value is motor-centre or blade-tip to blade-tip.

## Dimension table to populate from the assembly

| Quantity | Definition | Status |
|---|---|---|
| Overall length and width | Body/beam envelope in the declared reference configuration. | To measure from CAD. |
| Motor-centre span | Opposite motor shaft centres. | To measure from CAD. |
| Rotor-tip span | Opposite propeller tips, using the selected propeller diameter. | Requires propeller definition and installed configuration. |
| Arm free length | Body interface datum to motor-axis datum. | To measure from CAD. |
| Central-body envelope | Shell outside dimensions and payload opening. | To measure from CAD. |
| Propeller clearance | Rotor disk to body, adjacent rotor disk and ground envelope. | Requires rotor diameter and configuration. |
| Interface dimensions | Dovetail engagement, locating datums, fasteners and retention features. | Requires detailed joint definition. |

## Centre of gravity and inertia

The centre of gravity must be derived from measured or assigned component masses:

```math
\mathbf r_{\mathrm{CG}} = \frac{\sum_i m_i\mathbf r_i}{\sum_i m_i}.
```

The inertia tensor about the assembled centre of gravity can be assembled from component inertias and the parallel-axis theorem:

```math
\mathbf I_{\mathrm{CG}} = \sum_i \left[\mathbf I_{i,\mathrm{CG}} + m_i\left((\mathbf r_i^T\mathbf r_i)\mathbf 1 - \mathbf r_i\mathbf r_i^T\right)\right].
```

The supplied FreeCAD file has no material assignment, so geometry alone is insufficient to calculate reliable mass, centre of gravity or inertia. The controller repository's symmetric-quadrotor parameters must not be copied into this Drake model as if they were Drake measurements.

## Clearance and assembly checks

- Check interference between all beam/body mating faces and motor plates.
- Check propeller disks against the body, adjacent arms, coaxial partner and payload envelope.
- Record configuration and rotor rotation direction for each motor station.
- Check battery and payload envelope against the stated centre-of-gravity target.
- Keep four-rotor and coaxial eight-rotor envelopes in separate tables and drawings.

No clearance result is claimed until the exact propeller, motor centres and configuration are represented in the CAD assembly.
