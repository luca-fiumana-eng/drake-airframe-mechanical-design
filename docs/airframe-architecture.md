# Airframe architecture

## System layout

The Drake mechanical concept is organized around a central body and four motor-support stations. Each station is connected to the body by a removable beam and carries a motor-support interface. The central structure houses the flight electronics, battery and payload volume described in the patent text.

The patent describes a carbon-fibre/Airex sandwich monocoque and moulded composite beams with a variable elliptical cross-section. The CAD reconstruction contains upper/lower shell geometry, front/rear beam components and motor plates. The photos document prototype shell handling and fitting in the workshop.

## Rotor configurations

| Configuration | Description | Evidence/status |
|---|---|---|
| Four rotors | One motor/propeller at each of four beam stations. | First prototype configuration, per the inventor's project history and 2014 photographs. |
| Eight rotors | Coaxial motor/propeller pairs at the four beam stations. | Optional arrangement described in the project history and patent; it is not the configuration used for the first prototype or the linked controller baseline. |

The Italdron article reported both four- and eight-rotor versions as planned configurations and published a 2.2 m rotor-tip-to-rotor-tip span, 20 kg maximum payload and approximately one-hour endurance depending on configuration. These values belong to the historical product communication and must not be presented as CAD-derived or independently tested values. [Source](https://www.italdron.com/it/news/italdron-protagonista-di-multirotor-world-con-drake/)

## Component groups visible in the reconstruction

- Central body shell, represented by upper and lower shell parts.
- Four motor-support beams, with front/rear part naming in the STEP assembly.
- Motor-support plates at the beam ends.
- Motor/propeller envelopes, which should be measured against the assembly before clearance values are reported.
- Internal volume for battery, avionics and payload, to be documented only where represented by source geometry or a cited drawing.

<p align="center">
  <img src="../media/cad-captures/airframe-assembly-cad.png" alt="FreeCAD assembly view of the Drake airframe" width="850">
</p>

## Functional load path

For each arm station, rotor thrust and reaction torque pass through the motor plate and beam into the arm/body connection, then into the central shell. The analysis pages in this repository follow that path: [interfaces and load paths](interfaces-and-load-paths.md), [calculations](design-calculations.md), and [verification status](verification-status.md).

The patent also describes a spring-, air- or ballistic-charge parachute ejection concept. It is recorded as a patent feature, not as an installed or validated subsystem in this CAD reconstruction.
