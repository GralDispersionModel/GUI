# GRAL Dispersion Model GUI

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](License.md)
[![Releases](https://img.shields.io/github/v/release/GralDispersionModel/GUI?label=Release)](https://github.com/GralDispersionModel/GUI/releases)

Graphical user interface (GUI) for preparing, verifying, and evaluating simulations with **GRAL** (Lagrangian dispersion model) and **GRAMM** (non-hydrostatic mesoscale wind-field model).

## Overview

- **Sources & obstacles:** [Edit sources and obstacles](ReadMe/Items.md) and import geospatial data from shapefiles.
- **Post-processing & maps:** [Analyze and display results](ReadMe/Maps.md) as contour lines, visualize wind vectors, and verify GRAL/GRAMM inputs and outputs.
- **Meteorology:** Visualize and classify [meteorological input data](ReadMe/WindAnalysis.md) (wind roses, stability or velocity classes, diurnal wind-direction frequencies, diurnal mean wind speeds).
- **Video walkthrough:** A [YouTube tutorial](https://www.youtube.com/watch?v=vfEVl-j4P5s) covers basic GUI workflows.

## Runtime & Architecture

The GUI was migrated from .NET Framework after version `22.03` (.NET 6), to .NET 8 (version `23.11`), and subsequently aligned with .NET 10 tooling. Expected benefits of modern .NET targets include:

- High-DPI scaling support
- Performance improvements
- Ongoing upstream .NET improvements
- Native Windows ARM support
- Ongoing mitigation of security risks

Framework-dependent deployments are preferred over self-contained single-file builds for security reasons, so applications continue to receive ongoing .NET runtime security fixes.

## Releases & Documentation

- **Windows releases & manual:** Validated GUI packages and documentation are available on [GitHub Releases](https://github.com/GralDispersionModel/GRAL/releases).
- **Repository releases:** Check [GitHub Releases](https://github.com/GralDispersionModel/GUI/releases) for source tags and release notes.

## Quick Start & Platforms

### Windows

- **Tooling:** Visual Studio
- **Distribution:** For a quick start, download precompiled releases from [GitHub Releases](https://github.com/GralDispersionModel/GRAL/releases).

### Linux (Build and Run)

The Linux GUI requires the **.NET 10 SDK** to build and **Mono** to run. On Ubuntu, install `mono-devel` for the runtime and `resgen` for resource compilation. Run the GUI inside an **X11** session; engine runs are launched in GNOME Terminal via Bash.

Run from the repository root:

```sh
dotnet build linux/Gral.Mono.csproj -c Release
mono linux/bin/Release/net48/GRAL_GUI.exe