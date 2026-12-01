# Italdron Drake - Mechanical Airframe


<p align="center">
  <img src="media/prototype-2014/2014-06-13-prototype-with-inventor.png" alt="Drake prototype with its inventor in the workshop, June 2014" width="390"> <img src="media/renders/drake-hero.png" alt="Rendering of the Italdron Drake airframe" width="390">
</p>


<p align="center"><em>Mechanical architecture, CAD reconstruction, prototype history and patent reference.</em></p>


This repository documents the mechanical design of the Drake remotely piloted aircraft: its central body, removable motor beams, motor-support interfaces, composite construction and historical prototype. It complements the [four-rotor wind-disturbance controller project](https://github.com/luca-fiumana-eng/quadrotor-wind-disturbance-control), which covers the equations, Simulink model and controller. See also the [Mechanical Engineering portfolio section](https://github.com/luca-fiumana-eng#01-mechanical-engineering-product-development).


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
