<h1 align="center">Keysight Ads - RF and Microwave Circuit Simulation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Keysight Ads - RF simulation, harmonic balance, electromagnetic analysis, schematic capture</i></p>

<p align="center"><img src="./assets/cover.png" alt="Keysight Ads on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Open the Setup Guide</h2>

<p align="center">
  <a href="https://greenwayne85.github.io/keysight-ads/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Keysight Ads

Keysight Advanced Design System (ADS) is a commercial electronic design automation suite from Keysight Technologies for RF, microwave, and high-speed digital work. It combines schematic capture, electromagnetic simulation, and harmonic balance analysis in one Windows application for circuit and system designers.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core x86-64 | 8-core x86-64 |
| RAM | 8 GB | 32 GB |
| GPU | OpenGL 3.3 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 40 GB free | 100 GB free SSD |
| License | Valid Keysight license file | Network license server with current support contract |

## Recipes

### Recipe 1: Create a new schematic and place a component
​
Start a blank design and drop your first part onto the canvas.

1. Open **File > New > Schematic** and name the cell in the New Design dialog.
2. Open the component palette docked on the left, or press the **Component** toolbar button.
3. Browse to a library such as **Lumped-Components** and double-click a part like `R`.
4. Click on the canvas to place it, then press **Esc** to exit placement mode.

**Gotcha:** The active library list is tied to the workspace, so a part missing from the palette usually means the library is not attached to the current workspace.

### Recipe 2: Set up and run a harmonic balance simulation

Configure an HB controller and sweep to see gain and distortion.

1. Insert a source from **Sources-Freq Domain** and set its power and frequency.
2. Place an **HB** controller from **Simulation-HB** and open its dialog.
3. Set `Freq[1]` to your fundamental and `Order[1]` to the number of harmonics.
4. Add a **MeasEqn** or a parameter sweep, then click **Simulate > Run Simulation**.

**Gotcha:** Harmonics above the order you set are folded silently, so distortion results look clean until you raise `Order[1]`.

### Recipe 3: Sweep a parameter across a design

Vary a component value and compare results in one dataset.

1. Place a **ParamSweep** controller from **Simulation-Sweep** next to the existing controllers.
2. In its dialog, add a sweep variable matching the instance parameter, for example `R1.R`.
3. Choose linear or logarithmic steps and enter start, stop, and points.
4. Assign the sweep to the controllers you want repeated, then run the simulation.

**Gotcha:** The sweep variable name must match the exact parameter path, including the instance designator, or the sweep runs with no varying value.

### Recipe 4: Plot S-parameters from a completed simulation
​
Read insertion and return loss out of your data.

1. Connect an **SP** controller from **Simulation-SP** to the ports of your schematic.
2. Set the frequency range and step in the controller dialog.
3. Run the simulation and let the plot window open, or insert a new plot with **Insert > Plot**.
4. Add `dB(S(2,1))` and `dB(S(1,1))` traces from the data display palette.

**Gotcha:** Ports must have port numbers assigned in the schematic, or the SP controller reports a port configuration error.

### Recipe 5: Run an EM simulation on a layout

Extract S-parameters from the physical layout using the EM engine.

1. Build or import the layout in the **Layout** view and verify the substrate stackup.
2. Define ports with **EM > Ports > Pin** and check their reference planes.
3. Open **EM > Simulation > Setup** and pick the momentum or planar engine.
4. Set the frequency plan, start the run, and view results in the data display.

**Gotcha:** A meshing failure usually traces back to overlapping copper or missing substrate layers, so validate the stackup before rerunning.

### Recipe 6: Export design data for fabrication

Send layout geometry to a mask or board vendor.

1. Open the layout view and confirm the layer map covers every needed layer.
2. Choose **File > Export** and select the GDSII or DXF format.
3. Set the units, layer mapping, and output path in the export dialog.
4. Load the generated file into a layout viewer to verify geometry before sending.

**Gotcha:** Units default to the workspace setting, so a microns-versus-mils mismatch will produce a scaled, unusable export.

## FAQ

### How do I attach an additional element library to my workspace?

Open the **Manage Libraries** dialog from the schematic window and add the library path, then confirm it appears in the palette before placing parts.

### Why does my HB simulation report convergence failure?

Check that source power levels and controller order are realistic, then raise the maximum iterations or add a helper source from the controller dialog.

### Can I reuse a schematic block in another design?

Yes. Create a hierarchy with **Design > Create Hierarchy** so the block becomes a subnetwork instance that other schematics can reference.

### Where are simulation datasets stored?

Datasets live in the workspace's `data` directory, and each run writes a named dataset that the data display references by name.

## Notes

Keysight Advanced Design System and ADS are trademarks of Keysight Technologies. This page is an independent usage guide and is not affiliated with or endorsed by Keysight. Menu names and dialog labels reflect current Windows releases and may differ in older versions.

<!-- m:6b8fc8fd6b -->
