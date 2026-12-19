# Mooring Design Simulator

[![CI](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/ci.yml/badge.svg)](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/ci.yml)
[![Release](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/release.yml/badge.svg)](https://github.com/jgrelet/Mooring-simulator-v2/actions/workflows/release.yml)
[![CI](https://github.com/jgrelet/MDS-rs/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jgrelet/MDS-rs/actions/workflows/ci.yml)
[![Release](https://github.com/jgrelet/MDS-rs/actions/workflows/release.yml/badge.svg)](https://github.com/jgrelet/MDS-rs/actions/workflows/release.yml)

[Version française](README-fr.md).

**Design, simulate and prepare subsurface oceanographic moorings.**

MooringDesignSimulator (aka MDS) is a desktop application that combines a graphical design tool, a component library, and mooring elongation calculations. It allows users to compare different mooring configurations based on various current profiles and to prepare the reports and workshop documents needed for their implementation at sea.

The Mooring Design Simulator was developed as part of a project by Arnaud Le Fur, then an engineering student, during an internship in 2014 at Ifremer’s LOPS laboratory, titled “Development and Validation of Mooring Line Simulation Software.” The goal was to replace two MATLAB programs used by the oceanographic community: Runmoor and Mooring Design and Dynamics (MDD). Since the original version, developed in Python 2 and Qt4, was no longer maintainable and had certain limitations, I decided to completely rewrite the software using Python 3.14 and PySide6, while retaining the basic design of the user interface and adding new features.

## News

MDS now includes an optional Rust numerical engine built from `mds-core`, the shared solver crate intended for the Python and Rust applications. In the Python application, enable it in **Global configuration** by selecting the **Rust** solver engine; Python remains the default. **Help > About** identifies the selected engine and native build. 

An experimental rewrite in Rust, mds-gui, is available for Windows and Linux. It aims to speed up calculations and simplify installation through a native application that runs without a Python environment.

This version is still undergoing validation; the user interface (UI) is modeled after the Python V2, but some features may differ from those of the Python version.

Simply copy the binary to the same folder as Python v2, and it will use the same library and example files.

The **2.1.0-RC24** release candidate is available for **Windows amd64 on Preview**, through the MDS Google Drive service. It adds a compact Standard simulation summary, shared Advanced mode across current scenarios, complementary PDF summaries without duplicate results, and corrected anchor load components with the Rust engine. GitHub downloads remain at **RC23** for Windows amd64 and Linux amd64/arm64; RC24 GitHub and Linux packages are deferred until January. **Stable** receives final GitHub releases.

[Download from GitHub](https://github.com/jgrelet/MooringDesignSimulator/releases/tag/v2.1.0-RC23) · [Google Drive folder](https://drive.google.com/drive/folders/1sHDrq_eoT6s5SJP03hzDAy8EkFaeUe5Z?usp=sharing) · [User documentation](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home) · [French documentation](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home-fr) · [Version history](CHANGELOG.md)

## Features

- Select the bundled experimental Rust numerical engine in Global configuration for simulations, reports and cable preparation; Python remains the default. Help > About identifies the selected engine and native build.
- Adopt validated prepared cable lengths and clamp positions as the editable design, retain scientific immersion targets and recalculate current scenarios consistently; identify the geometry source in results and record preparation in PDF reports and Deployment Sheets.
- Design several moorings in separate tabs, duplicate a mooring, or copy groups of components along with their clamped instruments.
- Impose design positions, protect prepared rope lengths and adapt the line to the bathymetry.
- Manage a catalogue of floats, instruments, cables, ropes, releases, terminals and anchors.
- Define current profiles manually or import CSV, TXT or NetCDF data.
- Compare depths, tensions, stretch, anchor guidance and deployment/recovery estimates using tables and charts.
- Generate PDF reports and A3 preparation sheets with rope markings and serial number fields for instruments.
- Import and export projects in the legacy Mooring Simulator V1 format with compatibility checks.

![RC13 design view](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-designer-rc13.png)

<p align="center"><em>RC13 — Two-column design, instrument library, component editor and simulation tabs.</em></p>

![Simulation results](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-simulation-results-rc8.png)

<p align="center"><em>Simulation results without current or with current.</em></p>

## Getting started

1. Download and fully extract the package for your system: [Windows amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-windows-amd64.zip), [Linux amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-linux-amd64.tar.gz) or [Linux arm64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator-linux-arm64.tar.gz). macOS packages are not included.
2. Keep the application with the supplied `library/` and `examples/` folders.
3. Open an example, adapt its design and run the simulation.

For an existing Windows installation, download [mooringDesignSimulator.exe](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/mooringDesignSimulator.exe) and replace the executable in the installation folder; keep its library and resources. Verify downloads with [SHA256SUMS-2.1.0-RC23.txt](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC23/SHA256SUMS-2.1.0-RC23.txt).

**Updating on Windows:** if a previous installation already contains the `library/` and `examples/` folders, you can download only `mooringDesignSimulator.exe` and replace the existing executable in that installation folder. Download the full archive if you also want the latest supplied library and examples.

The documentation is available in the [project wiki](https://github.com/jgrelet/MooringDesignSimulator/wiki/Home). Start with [Installation and first use](https://github.com/jgrelet/MooringDesignSimulator/wiki/Installation), then read the [user guide](https://github.com/jgrelet/MooringDesignSimulator/wiki/UseApplication). The application uses a static solver and simplified launch and recovery models; it does not perform a full dynamic simulation.

The source code is maintained in a private repository. This public repository presents the software; its documentation is maintained in the wiki.

**Author: J. Grelet.**
