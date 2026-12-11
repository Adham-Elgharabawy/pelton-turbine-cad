# Twin-Jet Pelton Turbine – CAD Design in Autodesk Inventor 2026

![Twin-jet Pelton turbine](renders/01_hero.jpg)

A complete CAD model of a small hydro unit: a **vertical-shaft Pelton runner** fed by **two spear-valve injectors**, a **54/18 bevel gearbox** and an **A47 V-belt** driving a **300 W permanent-magnet generator**, all on a welded skid. Team project for **MCT261 (CAD)**, Mechatronics, Ain Shams University – Faculty of Engineering, Fall 2026 (Design B, Rev C).

| | |
|---|---|
| **Design point** | 10 m head, 4.85 L/s, two Ø15 mm jets |
| **Power** | 476 W in the water → ≈ 295 W at the shaft → ≈ 230 W electrical |
| **Speeds** | Runner 535 rpm → output shaft 1605 rpm → generator 2040 rpm |
| **Runner** | 12 buckets, Ø230 mm pitch circle, Ø292 mm over the buckets |
| **Drive** | Straight bevel pair 54/18 (module 3), then A47 V-belt |
| **Frames** | Skid 1100 × 500 mm (SHS 40×40×2), gearbox tower 450 × 450 mm (SHS 30×30×2) |
| **Model** | 475 components in Inventor, 71 parts-list line items |

## My contribution

Team project for **MCT261** at Ain Shams University – Faculty of Engineering (Mechatronics), Fall 2026. My part: **the runner, housing, tank, pulleys and belt**, the assemblies around them, and the dynamic simulation.

**Parts I sketched and modelled**
- R1 Pelton bucket, R2 runner side disc, R3 runner hub
- H1 Pelton housing, H2 housing lid, H3 tailrace tank
- D1 output pulley, D2 generator pulley

**Assembly work**
- Tower frame F2 on the skid frame F1
- 12 Pelton buckets between the side discs on the hub (circular pattern)
- Pelton housing with the tailrace tank, mounted on the frame
- Injector assembly with the housing inside the tank
- Final top-level assembly (shared with two teammates)

**Drive and simulation**
- Output and generator pulleys and the V-belt, generated with the Design Accelerator V-belt generator
- Keyways of both pulleys
- Dynamic Simulation: joints, runner torque, generator drag and the speed check

## Dynamic simulation

![Inventor Dynamic Simulation](media/dynamic_simulation.gif)

The runner, bevel pair and belt run as one mechanism in Inventor Dynamic Simulation. The two jets are replaced by a torque on the runner joint that falls in a straight line from the stall torque to zero at runaway, and the generator is a speed-proportional drag, so the model speeds up from rest and levels off at the design speed.

| Load case | Value |
|---|---|
| Stall torque on the runner | 14.3 N·m |
| Runaway speed | 1140 rpm |
| Generator drag | 0.00932 N·m·s/rad |
| Expected steady state | 535 / 1605 / 2040 rpm (runner / output / generator) |

## Design calculations

| Step | Formula | Result |
|---|---|---|
| Jet speed | c₁ = C<sub>v</sub>·√(2gH), C<sub>v</sub> = 0.98 | 13.7 m/s |
| Flow | Q = 2 · (π/4)·d²·c₁, d = 15 mm | 4.85 L/s |
| Water power | P = ρgQH | 476 W |
| Bucket speed | u = φ·√(2gH), φ = 0.46 | 6.44 m/s |
| Runner speed | N₁ = 60u / (πD), D = 230 mm | 535 rpm |
| Shaft power | η·P, η = 0.62 (assumed for a pico Pelton) | ≈ 295 W, 5.3 N·m |
| Output shaft | N₂ = 3 · N₁ (bevel 54/18) | 1605 rpm |
| Generator | N₃ = N₂ · 150/118 (A47 belt) | 2040 rpm |
| Belt | A47, datum length 1224 mm | C ≈ 402 mm |
| Jet ratio | D/d | 15.3 (should exceed 10) |

## How it works

1. Water enters through the flanged inlet and the **DN50 gate valve**.
2. A distributor pipe feeds **two injectors**, 90° apart. Each handwheel moves a spear inside its nozzle to set the jet.
3. The jets hit the **12 buckets** of the runner, tangent to the Ø230 mm pitch circle.
4. The vertical runner shaft drives the **bevel pair**, which turns the drive horizontal and triples the speed.
5. The **V-belt** carries the power down to the **generator** on the skid.

![X-ray view](renders/04_xray.jpg)

## Gallery

| | |
|---|---|
| ![Runner](renders/05_runner.jpg) | ![Gearbox](renders/06_gearbox.jpg) |
| Runner: 12 buckets between two side discs | Gearbox internals: bevel gear, pinion shaft, bearings |
| ![Front left](renders/02_front_left.jpg) | ![Rear](renders/03_rear.jpg) |
| Front left | Rear: generator and V-belt |
| ![Clay](renders/08_clay.jpg) | ![Top](renders/09_top.jpg) |
| Clay render | From above |

<p align="center"><img src="renders/07_exploded.jpg" width="420" alt="Exploded view of the turbine core"></p>

## Presentation, drawings and design documents

| File | Content |
|---|---|
| [presentation/Pelton_turbine_presentation.pdf](presentation/Pelton_turbine_presentation.pdf) | Project presentation, 16 slides: how it works, design calculations, subsystems, simulation, drawings and my contribution |
| [drawings/Pelton_turbine_drawings.pdf](drawings/Pelton_turbine_drawings.pdf) | 4 A3 sheets from the Inventor model: general arrangement (1:10), item balloons, parts list, runner detail (1:2) |
| [docs/Drawing_Set_RevC_A3.pdf](docs/Drawing_Set_RevC_A3.pdf) | Design B manufacturing drawing set: register, GA, section A-A, bill of materials and an A3 drawing of every made part (first-angle, ISO 2768-mK) |
| [docs/Build_Plan_RevC.pdf](docs/Build_Plan_RevC.pdf) | Purchased parts, stock and cut lists, how each part is made, assembly order, bolt torques, settings, commissioning |
| [docs/Assembly_and_Simulation_Guide_RevC.pdf](docs/Assembly_and_Simulation_Guide_RevC.pdf) | Inventor assembly order, Design Accelerator inputs, Dynamic Simulation set-up and expected results |
| [docs/designB_params.xlsx](docs/designB_params.xlsx) | Linked Inventor parameters, design calculations, brief check, bolt table |

![General arrangement](drawings/sheet-1.png)

## How it was built

- **Parameters:** every part linked to one Excel parameter sheet, so a change in the sheet updates the model
- **Part modelling:** housing, tailrace tank, lid, buckets, side discs, hub, injectors
- **Frame Generator:** skid and gearbox tower from EN 10219-2 square hollow sections
- **Design Accelerator:** bevel gears, V-belt transmission and key connections
- **Content Center:** bearings, seals, retaining rings and fasteners (ISO / DIN)
- **Assembly constraints** in sub-assemblies, then the full top-level assembly
- **Dynamic Simulation** of the whole mechanism
- Drawings, renders and presentation

## Files

```
cad/
  Pelton_turbine_assembly.step          neutral STEP AP214, opens in any CAD tool
  Pelton_turbine_Inventor_PackAndGo.zip Inventor 2026 Pack and Go (all parts + project file)
docs/                                   Rev C design package (drawing set, build plan, guide, parameters)
drawings/                               drawings made from the final model (PDF + sheet images)
presentation/                           project presentation (PDF)
media/dynamic_simulation.gif            Inventor Dynamic Simulation
renders/                                01_hero.jpg … 09_top.jpg
```

**To open in Inventor:** unzip the Pack and Go, open `frame final final final.ipj` as the active project, then open `Workspaces/Workspace/frame final final final.iam` (the top-level assembly).
**Any other CAD tool** (SolidWorks, Fusion, FreeCAD …): open `cad/Pelton_turbine_assembly.step`.
