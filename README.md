# Italdron Drake - Mechanical Airframe

<p align="center">
  <img src="media/prototype-2014/2014-06-13-prototype-with-inventor.png" alt="Drake prototype with its inventor in the workshop, June 2014" width="390"> <img src="media/renders/drake-hero.png" alt="Rendering of the Italdron Drake airframe" width="390">
</p>

<p align="center"><em>Mechanical architecture, CAD reconstruction, prototype history and patent reference.</em></p>

This repository documents the mechanical design of the Drake remotely piloted aircraft: its central body, removable motor beams, motor-support interfaces, composite construction and historical prototype. It complements the [four-rotor wind-disturbance controller project](https://github.com/luca-fiumana-eng/quadrotor-wind-disturbance-control), which covers the equations, Simulink model and controller.

## Project at a glance

| Item | Current source and status |
|---|---|
| Prototype configuration | Four rotors, as shown in the June 2014 workshop photographs and described in project history. |
| Alternate airframe configuration | The design accommodates an optional eight-rotor coaxial arrangement; this is distinct from the first four-rotor prototype. |
| CAD reconstruction | FreeCAD native assembly and STEP exchange model are included. The STEP file declares millimetres. |
| Mechanical validation | No structural FEA, material allowables, impact test data or as-built mass properties are supplied with this reconstruction. |
| Patent source | The repaired Italian technical text supplied by the inventor is included with provenance notes. The supplied text does not contain its publication number or official register link. |

Italdron's historical article reports a rotor-tip-to-rotor-tip span of 2.2 m, a maximum payload of 20 kg, an endurance of about one hour depending on configuration, and planned four- and eight-rotor versions. 

## Airframe views

<p align="center">
  <img src="media/renders/drake-rear-view.png" alt="Second rendering of the Drake airframe" width="800">
</p>

<p align="center">
  <img src="media/renders/drake-top-view.webp" alt="Top view rendering of the four-arm airframe" width="650">
</p>

The rendered images are visual references. The native CAD and STEP files are the geometric sources in this archive; renderings do not establish material properties or structural performance.

## Technical guide

- [Airframe architecture and configurations](docs/airframe-architecture.md)
- [Arm-to-body interface and load path](docs/interfaces-and-load-paths.md)
- [Materials and manufacturing evidence](docs/materials-and-manufacturing.md)
- [Preliminary structural calculations](docs/design-calculations.md)
- [CAD measurements, mass properties and clearances](docs/mass-properties-and-clearances.md)
- [Verification status and next analyses](docs/verification-status.md)
- [CAD file notes](cad/README.md)
- [Photo and rendering index](media/README.md)
- [CAM program archive and contribution](manufacturing/cam/README.md)
- [Patent source and feature map](references/patent/README.md)

## CAM and machining

I prepared the CAM toolpaths for the parts documented here on my own, as part of the mechanical-design work. I include the archived NC exports to record that contribution; they document CAM programming, not every step of fabrication or assembly.

## Mechanical concept

The patent describes a central composite monocoque, four composite motor-support beams with variable elliptical sections, and a removable rotating dovetail connection (described as a “rondine rotante” or L-plug). It also describes the intended placement of the centre of gravity near the intersection of the diagonals joining opposite motors. The patent's parachute-ejection concept is recorded separately because its implementation is not established by the CAD files in this repository. See the [patent feature map](references/patent/README.md) for the evidence attached to each item.

## Sources and provenance

- The CAD reconstruction and project history were supplied by Luca Fiumana. The source files are preserved as geometry; this repository does not claim that they are a manufacturing release or a complete as-built record.
- The patent text is identified as the repaired technical version supplied by the inventor. Filing in 2014 and assignment of rights to Italdron are recorded as project history provided by the inventor.
- Historical public data and context are linked to the [Italdron Drake article](https://www.italdron.com/it/news/italdron-protagonista-di-multirotor-world-con-drake/).
- The control-law documentation is maintained separately in [quadrotor-wind-disturbance-control](https://github.com/luca-fiumana-eng/quadrotor-wind-disturbance-control).

No open-source licence is applied to the CAD, photographs or patent text. The FreeCAD document metadata marks the model “All rights reserved”; repository visibility does not itself grant reuse rights.
