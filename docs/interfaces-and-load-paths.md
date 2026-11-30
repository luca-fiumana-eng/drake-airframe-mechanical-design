# Arm interfaces and structural load path

## Removable arm-to-body connection

The supplied patent text describes removable motor-support beams connected to the central body through a rotating dovetail (“rondine rotante”, also called L-plug in the text). It describes the joint as a quick assembly interface and as a collapsible connection intended to reduce damage to the central body during a severe impact.

The repository records this as a patented design intent. It does not infer release force, impact energy absorption, fatigue life or crashworthiness from the text or from the current CAD geometry. Those outcomes require detailed joint geometry, material properties and physical or numerical validation.

## Load path to document

For each motor station, the structural path is:

1. Propeller thrust and motor reaction torque.
2. Motor housing and mounting fasteners.
3. Motor-support plate.
4. Composite beam.
5. Dovetail/rotating connector and its retention features.
6. Central monocoque shell and its internal load spreaders.

<p align="center">
  <img src="../media/cad-captures/motor-stack-cad.png" alt="CAD view of the motor, support plates and arm interface" width="850">
</p>

The first-order arm-root resultants can be expressed as

```math
V_{\mathrm{root}} \simeq F_{\perp},
\qquad
M_{\mathrm{root}} \simeq F_{\perp} L,
\qquad
T_{\mathrm{root}} \simeq Q_{\mathrm{motor}} + F_{\perp} e,
```

where $F_{\perp}$ is the load transverse to the beam, $L$ is the distance from the interface to the load application point, $Q_{\mathrm{motor}}$ is motor/propeller reaction torque, and $e$ is any thrust-line offset from the beam shear centre. These are bookkeeping equations for a load model, not calculated Drake loads.

## Interface data needed for a numerical check

- Arm root and connector dimensions, engagement length, contact faces and retention details.
- Motor thrust and torque envelopes for the selected propeller and operating condition.
- Beam section properties or the composite laminate definition.
- Fastener type, diameter, grade, preload and local bearing geometry.
- Material allowables, environmental condition and fatigue/impact load cases.

Once these are available, the interface can be checked for bearing pressure, fastener shear/tension, local laminate bearing, pull-out, torsion and load redistribution into the shell.
