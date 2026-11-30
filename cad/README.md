# CAD files

## Included files

| File | Format | Use |
|---|---|---|
| [`drake-airframe.FCStd`](source/drake-airframe.FCStd) | FreeCAD native document | Editable reconstruction and assembly tree. |
| [`drake-airframe.step`](exchange/drake-airframe.step) | STEP AP214 | Neutral geometry exchange for CAD inspection. The STEP header declares millimetres. |

The source files were copied from `Ricostruzione Drake.FCStd` and `Ricostruzione Completa Drake.step` without changing their geometry. The assembly contains recognizable lower/upper body-shell, front/rear beam and motor-plate components. Several imported entries retain generic translator or unnamed labels; use the geometric context and the [CAD captures](../media/README.md) when identifying them.

## Interpretation limits

- The STEP model is a geometric reconstruction, not a drawing pack, bill of materials or manufacturing release.
- The FreeCAD document has no assigned material map. Do not infer mass, centre of gravity, inertia, laminate properties or strength from the shape alone.
- The documented four-rotor prototype and optional coaxial eight-rotor arrangement are separate configurations. The included model should not be treated as proof that both are fully assembled or validated in CAD.
- Before deriving dimensions, verify the global assembly placement, STEP units, mating faces and the intended measurement datums. The historical 2.2 m rotor-tip span is an external company-reported value, not a measurement from this model.

The FreeCAD document metadata records “All rights reserved”. No open licence for the CAD is granted by this public archive.
