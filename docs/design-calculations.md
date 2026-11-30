# Preliminary structural calculations

This note defines a calculation framework for the airframe. It contains no numerical stress, deflection, safety-factor or fatigue result because the model package does not provide the required structural allowables and as-built mass properties.

## Four-rotor hover load split

For a symmetric four-rotor hover condition with total take-off mass $m$ and equal rotor thrust, the nominal thrust per rotor is

```math
T_0 = \frac{m g}{4}.
```

Here $m$ must include the airframe, battery, avionics, payload and installed propulsion hardware. The reported 20 kg value in the Italdron article is maximum payload, not total take-off mass, and must not be substituted for $m$.

## Beam root loads

In a simplified beam model, a transverse force $F_{\perp}$ acting at distance $L$ from the beam root gives

```math
V_{\mathrm{root}} \simeq F_{\perp},
\qquad
M_{\mathrm{root}} \simeq F_{\perp} L.
```

For an isotropic, uniform cantilever used only as an initial comparison model,

```math
\sigma_{\mathrm{bend}} = \frac{M c}{I},
\qquad
\delta_{\mathrm{tip}} = \frac{F_{\perp} L^3}{3 E I},
```

where $c$ is the extreme-fibre distance, $I$ the section second moment, and $E$ the elastic modulus. The Drake beams are described as composite and variable-section; final analysis must use their laminate stiffness and actual geometry rather than treating these isotropic equations as a validation.

## Connector screening equations

For an initial fastener or connector screen, average shear and bearing pressure may be written as

```math
\tau_{\mathrm{avg}} = \frac{V}{A_{\mathrm{shear}}},
\qquad
p_{\mathrm{bearing}} = \frac{F}{t d},
\qquad
SF = \frac{\sigma_{\mathrm{allow}}}{\sigma_{\mathrm{calc}}}.
```

These expressions do not account for composite anisotropy, joint eccentricity, impact dynamics, local crushing, delamination, fastener preload or load sharing. Those effects belong in the detailed joint model and validation report.

## Mass properties

With component masses $m_i$ and component centres $\mathbf r_i$, the assembled centre of gravity is

```math
\mathbf r_{\mathrm{CG}} = \frac{\sum_i m_i\mathbf r_i}{\sum_i m_i}.
```

The patent identifies the intersection of the lines joining opposite motors as a design target for the centre of gravity. It is a target to check against measured component masses and CAD locations, not a measured property of the supplied reconstruction.

## Load cases to define

1. Symmetric hover and maximum continuous thrust.
2. Differential rotor thrust for roll and pitch commands.
3. Rotor reaction torque and yaw manoeuvres.
4. Vertical and lateral manoeuvre accelerations.
5. Landing and handling loads, with explicitly stated assumptions.
6. Impact or connector release only if validated load/displacement data are available.
7. Eight-rotor coaxial operation as a separate configuration with its own propulsion and interaction assumptions.

The controller's rotor-force allocation and published Simulink baseline are documented in the [control repository](https://github.com/luca-fiumana-eng/quadrotor-wind-disturbance-control). Structural loads must be regenerated for the selected Drake configuration before using them in a strength calculation.
