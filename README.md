# Stair-Climbing Robot: Mechanical Design (SolidWorks)

Mechanical CAD model, in SolidWorks, of a three-section robot that climbs stairs by lifting its sections one at a time and shifting a counterweight to stay balanced. 44 parts in a complete assembly, about 540 × 610 × 310 mm, based on James Bruton's open-source design.

![The robot from three angles](images/robot_views.png)

**[View the robot in 3D in your browser](cad/stair_climbing_robot.stl)**: GitHub shows STL files as interactive models you can rotate and zoom.

> Status: design and simulation stage. The robot has not been built.

## How it climbs

The robot has three wheeled sections joined by vertical lift columns. The front and rear sections can move up and down relative to the middle one, so the robot can always keep two sections on the ground while the third is lifted.

1. With the weight shifted back, the **front section** is lifted to step height and the robot drives forward until it rests on the next step.
2. The **sliding counterweight** on the top rail moves forward, so the front and rear sections carry the load.
3. The **middle section** is lifted and driven onto the step.
4. The weight moves to the middle and the **rear section** is lifted up after it.
5. The cycle repeats for each step.

Main mechanisms in the model:

- **Lift columns:** motor-driven sliders that raise and lower each section.
- **Gravity shifter:** a motor-driven carriage on the top rail that moves the counterweight along the robot.
- **Rack-and-pinion arm:** extends horizontally to reach across steps.
- **Drive:** gear motors in gearboxes driving the geared wheels.

## Parts

![All 44 parts with their sizes](images/parts.png)

Each image is labelled with its file name: `part92` is `cad/solidworks/Part92.SLDPRT` and `cad/stl/parts/part92.stl`.

## Files

```
cad/
  solidworks/                    SolidWorks source: 45 parts (.SLDPRT) and 2 assemblies (.SLDASM)
  stl/parts/                     one STL per part (44), for viewing or 3D printing
  stair_climbing_robot.stl       the whole robot in one STL, positioned as assembled
  stair_climbing_robot.3dxml     the whole assembly in 3DXML format
images/                          renders used in this README
```

- **`Assem1.SLDASM`** is the complete robot. `assembly.SLDASM` is a sub-assembly used inside it.
- Keep the SolidWorks files together in one folder: the assemblies find their parts by file name.
- `wheel front without gear.SLDPRT` is an alternative wheel that the final assembly does not use.

### Opening the files

- **SolidWorks:** open `cad/solidworks/Assem1.SLDASM`. A recent SolidWorks version is needed, since older versions cannot open files saved in newer ones.
- **No SolidWorks:** the STL files open in any 3D viewer, slicer or CAD program, and directly on GitHub. The free [eDrawings Viewer](https://www.edrawingsviewer.com) opens the SolidWorks files.

All dimensions are in millimetres. The STL files use the SolidWorks coordinate system, with Y up.

## Credits and licence

This model is a SolidWorks rework of [James Bruton's stair-climbing robot](https://github.com/XRobots/Stairs) (2023), released under the MIT Licence. Comparing the parts with his published STEP model:

- 18 parts are imported unchanged from his model, including the back slider, the 486 mm rail and the drive wheel.
- 17 parts are based on his parts but edited or resized, for example the 321 mm rod (`part111`, 300 mm in the original).
- 9 parts have no counterpart in his model: `part89`, `part98`, `part114`, `part117`, `part124`, `part125`, `part126`, `part412` and `part414`.

See [LICENSE](LICENSE) for the MIT notice that covers the original design.
