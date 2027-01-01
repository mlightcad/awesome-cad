# Awesome CAD — Curated List of Open-Source CAD Projects

A curated list of **valuable open-source CAD (Computer-Aided Design) software, libraries, and tools**, organized by category.  
This list focuses on **practical, reusable, and technically interesting** CAD projects for developers, engineers, and researchers.

Inspired by the *awesome-list* philosophy.

## 📑 Table of Contents

- [✏️ 2D CAD Software](#️-2d-cad-software)
  - [Desktop 2D CAD](#desktop-2d-cad)
  - [Web-Based 2D CAD](#web-based-2d-cad)

- [🧩 3D CAD Modelers](#-3d-cad-modelers)
  - [Desktop 3D CAD](#desktop-3d-cad)
  - [Web-Based 3D CAD](#web-based-3d-cad)
 
- [🧑‍💻 Code-Driven / Scriptable CAD](#-code-driven--scriptable-cad)

- [🤖 AI-Assisted Design & Agents](#-ai-assisted-design--agents)

- [🌐 Web-Based CAD / DXF Viewers](#-web-based-cad--dxf-viewers)

- [📐 DXF / DWG Parsers & Libraries](#-dxf--dwg-parsers--libraries)

- [🔄 CAD File Converters & Interoperability](#-cad-file-converters--interoperability)

- [🧰 CAD Libraries & Kernels](#-cad-libraries--kernels)
  - [Geometry & Modeling Kernels](#geometry--modeling-kernels)
  - [Constraint Solvers](#constraint-solvers)
  - [Mesh Processing & Boolean Engines](#mesh-processing--boolean-engines)
 
- [🛠 Specialized CAD Tools](#-specialized-cad-tools)

- [📊 CAD Datasets](#-cad-datasets)

- [📚 CAD Research & Related](#-cad-research--related)

- [🤝 Contributing](#-contributing)

## ✏️ 2D CAD Software

### Desktop 2D CAD

#### LibreCAD [![GitHub Stars](https://img.shields.io/github/stars/LibreCAD/LibreCAD?style=social)](https://github.com/LibreCAD/LibreCAD)

<https://github.com/LibreCAD/LibreCAD>

A mature, free 2D CAD application focused on DXF drafting.

**Key Features**

-   Native DXF support
-   Layers, blocks, snapping, dimensions
-   Cross-platform (Qt)
-   AutoCAD LT–style workflow

#### QCAD Community Edition [![GitHub Stars](https://img.shields.io/github/stars/qcad/qcad?style=social)](https://github.com/qcad/qcad)

<https://github.com/qcad/qcad>

Professional-grade 2D drafting software with a long development history.

**Key Features**

-   Excellent DXF compatibility
-   ECMAScript scripting
-   Clean UI and stable core
-   Widely used in industry

#### CADCraft [![GitHub Stars](https://img.shields.io/github/stars/storytold/cadcraft?style=social)](https://github.com/storytold/cadcraft)

<https://github.com/storytold/cadcraft>

An open-source **clean-room reimplementation of Autodesk AutoCAD** in pure Rust, bringing the classic command-line drafting workflow to modern cross-platform native apps.

**Key Features**

-   AutoCAD-style command line, object snaps, layers, dimensions, hatches, and blocks
-   Native DXF (R12–2018, ASCII & binary) and DWG read/write
-   Parametric geometric and dimensional constraints with conflict detection
-   Paper-space layouts, viewports, and PDF / SVG / PNG export
-   Cross-platform desktop (macOS, Windows, Linux, FreeBSD) and web (WebAssembly)
-   Agent-friendly: MCP server, JSON control channel, and CLI for automation

#### Zephyr [![GitHub Stars](https://img.shields.io/github/stars/joseph-montanez/zephyr?style=social)](https://github.com/joseph-montanez/zephyr)

<https://github.com/joseph-montanez/zephyr>

A fast, free, open-source (GPL-3.0) **2D CAD application** written in Swift as a modern AutoCAD LT alternative for desktop, aimed at architectural plans, utility as-builts, shop drawings, and field markups.

**Key Features**

-   Native DXF read/write, with DWG support via an integrated ODA CLI
-   PDF import/export
-   AutoLISP support
-   Multi-window / multi-view drafting
-   ShapeFont support, themes, and pressure-sensitive pen input via `PENSTYLE`

### Web-Based 2D CAD

#### MLightCAD CAD Editor [![GitHub Stars](https://img.shields.io/github/stars/mlightcad/mlightcad?style=social)](https://github.com/mlightcad/mlightcad)

<https://github.com/mlightcad/mlightcad>

A modern **browser-native CAD viewer** that parses DXF/DWG directly on the client.

**Key Features**

-   Client-side DXF/DWG parsing (no upload)
-   Optimized for very large drawings
-   Accurate snapping & layers
-   WebGL / Three.js based
-   Privacy-first architecture

#### Maker.js [![GitHub Stars](https://img.shields.io/github/stars/microsoft/maker.js?style=social)](https://github.com/microsoft/maker.js)

<https://github.com/microsoft/maker.js>

A JavaScript library for **programmatic 2D CAD geometry**.

**Key Features**

-   Declarative geometry modeling
-   DXF / SVG output
-   Perfect for CNC & laser cutting
-   Strong TypeScript support

#### TrueDraft CAD [![GitHub Stars](https://img.shields.io/github/stars/truedraftcad/truedraft-cad?style=social)](https://github.com/truedraftcad/truedraft-cad)

<https://github.com/truedraftcad/truedraft-cad>

An open-source (AGPL-3.0) **browser-native 2D architectural floor plan CAD editor** with real-time 3D cutaway rendering, client-side AutoCAD DXF import, and vector blueprint/DXF/OBJ export.

**Key Features**

-   Parametric 2D wall drafting with endpoint/orthogonal snapping, mitered corners, and planar half-edge room detection
-   Client-side ASCII DXF (R12–R2018) floor plan importer with double-line wall shell collapse
-   AutoCAD DXF R12 (`AC1009`) writer with standard AIA layers (`A-WALL`, `A-DOOR`, `A-GLAZ`, `A-ELEC`, `A-PLMB`, `A-FURN`, `A-AREA`, `A-ANNO-DIMS`)
-   True-to-scale vector PDF (`1/4"=1'`, `1/8"=1'`, `1:50`, `1:100`) and triangulated 3D Wavefront `.OBJ` mesh export
-   Three.js WebGL 3D cutaway and walkthrough viewport, running entirely in-browser with no proprietary desktop CAD required

#### Chamfer [![GitHub Stars](https://img.shields.io/github/stars/hasanyahsitr/chamfer?style=social)](https://github.com/hasanyahsitr/chamfer)

<https://github.com/hasanyahsitr/chamfer>

An open-source millimeter 2D CAD workbench and analytical manufacturing Design Rule Check (DRC) engine that runs client-side in the browser, paired with an optional local Python / Open CASCADE (`build123d`) bridge for 3D B-Rep solid extrusion and MCP automation.

**Key Features**

-   Zero-install browser 2D drafting with AutoCAD-style command line, snapping, and `CONSTRUCTION` layers
-   Exact analytical DRC (line/arc/circle intersections without chord sampling) and one-click coordinate repair
-   Lossless ASCII R2010 millimeter DXF import/export and DRC-stamped ISO SVG blueprints
-   Optional local Python 3.12 + Open CASCADE (`build123d`) bridge for validated `.step` / `.stl` B-Rep solids
-   Transactional HTTP and `stdio` MCP server (`chamfer-mcp`) for deterministic programmatic CAD

## 🧩 3D CAD Modelers

### Desktop 3D CAD

#### FreeCAD [![GitHub Stars](https://img.shields.io/github/stars/FreeCAD/FreeCAD?style=social)](https://github.com/FreeCAD/FreeCAD)

<https://github.com/FreeCAD/FreeCAD>

A full-featured **parametric 3D CAD system** for engineering and design.

**Key Features**

-   B-Rep modeling (OpenCascade)
-   Sketch constraints & parametrics
-   Assemblies, FEM, CAM, TechDraw
-   Massive plugin ecosystem

#### Blender [![GitHub Stars](https://img.shields.io/github/stars/blender/blender?style=social)](https://github.com/blender/blender)

<https://github.com/blender/blender>

A world-class **mesh-based 3D creation suite** (not B-Rep CAD).

**Key Features**

-   Advanced mesh modeling
-   Geometry Nodes (procedural)
-   Python scripting
-   Industry standard for mesh workflows

#### OpenSCAD [![GitHub Stars](https://img.shields.io/github/stars/openscad/openscad?style=social)](https://github.com/openscad/openscad)

<https://github.com/openscad/openscad>

A script-based solid modeling tool emphasizing precision and reproducibility.

**Key Features**

-   Text-based parametric modeling
-   Exact geometry
-   Excellent for 3D printing
-   Deterministic CAD output

#### build123d [![GitHub Stars](https://img.shields.io/github/stars/gumyr/build123d?style=social)](https://github.com/gumyr/build123d)

<https://github.com/gumyr/build123d>

A modern **Pythonic parametric CAD framework** built on OpenCascade.

**Key Features**

-   Python-first CAD API
-   Clean, composable design
-   B-Rep modeling
-   Ideal for automation & pipelines

#### cadquery-editor [![GitHub Stars](https://img.shields.io/github/stars/CadQuery/CQ-editor?style=social)](https://github.com/CadQuery/CQ-editor)

<https://github.com/CadQuery/CQ-editor>

A desktop IDE for **script-driven parametric 3D CAD** based on CadQuery and OpenCascade.

**Key Features**

-   Script-driven parametric modeling
-   Python-based CAD logic
-   Built on CadQuery + OpenCascade
-   Interactive 3D preview
-   Popular in engineering automation and design pipelines

#### SolveSpace [![GitHub Stars](https://img.shields.io/github/stars/solvespace/solvespace?style=social)](https://github.com/solvespace/solvespace)

<https://github.com/solvespace/solvespace>

A lightweight **constraint-based parametric 2D/3D CAD system** focused on precision and simplicity.

**Key Features**

-   Strong geometric constraint solver (core strength)
-   2D sketching and 3D solid modeling
-   Parametric dimensions and relations
-   Very small, fast, and deterministic
-   Popular for mechanical sketches, linkages, and educational use
-   Fully open-source and self-contained

#### OpenCAD Studio [![GitHub Stars](https://img.shields.io/github/stars/HakanSeven12/OpenCADStudio?style=social)](https://github.com/HakanSeven12/OpenCADStudio)

<https://github.com/HakanSeven12/OpenCADStudio>

An open-source **2D drafting and 3D modeling** application built in Rust, with native DWG/DXF support across desktop and web.

**Key Features**

-   Native DWG/DXF read/write (R14 through 2018)
-   2D drafting: lines, polylines, splines, hatches, snaps, layers, blocks, dimensions
-   Kernel-backed 3D modeling: extrude, revolve, sweep, loft, Boolean operations
-   GPU-accelerated rendering via wgpu
-   Cross-platform desktop (Windows, Linux, macOS) and web (WebAssembly)
-   Plugin system, headless automation, and MCP endpoint for AI agents

#### FreeShape [![GitHub Stars](https://img.shields.io/github/stars/richiewillmott/FreeShape?style=social)](https://github.com/richiewillmott/FreeShape)

<https://github.com/richiewillmott/FreeShape>

An offline, **Onshape-style parametric 3D CAD** application with part modeling, assemblies, 2D drawings, and sheet metal, built in Python on OpenCascade.

**Key Features**

-   B-Rep solid modeling (OpenCascade) with constrained sketches, feature history, variables, and configurations
-   Assemblies with mates, a standard ISO parts library, interference check, and BOM
-   2D drawings with associative dimensions; DXF (with native AutoCAD dimensions) and PDF export
-   Sheet metal with K-factor flat patterns and DXF export for laser cutting
-   STEP import/export, STL and BREP export; Python plugin API
-   Cross-platform desktop (Windows, macOS, Linux), GPL-3.0, no account or cloud required

#### SALOME Platform [![GitHub Stars](https://img.shields.io/github/stars/SalomePlatform/SALOME?style=social)](https://github.com/SalomePlatform/SALOME)

<https://github.com/SalomePlatform/SALOME>  
Website: <https://www.salome-platform.org/>

A long-standing open-source (LGPL-2.1) **CAD/CAE platform built on OpenCASCADE**, predating FreeCAD, with both history-based (SHAPER) and non-history (GEOM) CAD modeling workbenches plus a powerful meshing suite.

**Key Features**

-   Two CAD workbenches: SHAPER (history-based parametric) and GEOM (non-history modeling)
-   Geometry kernel based on OpenCASCADE, with STEP/IGES import and export
-   Advanced meshing (SMESH) with hexahedral, tetrahedral, and NETGEN/Gmsh plugins
-   ParaView-based post-processing (PARAVIS) and MED field handling
-   Python scripting and a CORBA-based module architecture
-   Cross-platform desktop (Linux, Windows); LGPL-2.1

#### DabbleCAD [![GitHub Stars](https://img.shields.io/github/stars/DJMcNewgent/DabbleCAD?style=social)](https://github.com/DJMcNewgent/DabbleCAD)

<https://github.com/DJMcNewgent/DabbleCAD>

An offline, open-source (Apache-2.0) **shape-based 3D modeler in the style of Tinkercad**, with laser, CNC, and depth-map workspaces in the same desktop app.

**Key Features**

-   Mesh-based solid modeling (not B-Rep): parametric primitives, holes, groups, fillets, and bevels, with Booleans by Manifold for closed, printable results
-   Sketch-and-extrude tool and generators for threads, hinges, snap clips, and lidded boxes
-   Mesh tools for imported models: sculpt, plane cut, hollow, remesh, repair, and print analysis
-   2D laser and CNC workspaces with SVG/DXF import and export, G-code output, and USB control of GRBL machines
-   Imports STL, OBJ, GLB/glTF, 3MF, and PLY; exports STL, 3MF, OBJ, and GLB
-   Cross-platform desktop (Windows, macOS, Linux) built on Electron and Three.js; no account or cloud required

#### OpenConstructionDesign [![GitHub Stars](https://img.shields.io/github/stars/datadrivenconstruction/OpenConstructionDesign?style=social)](https://github.com/datadrivenconstruction/OpenConstructionDesign)

<https://github.com/datadrivenconstruction/OpenConstructionDesign>

An open-source **CAD-BIM editor** for buildings, written in Rust.

**Key Features**

-   Walls, floors, roofs, stairs, doors, windows, structure, ducts and pipes
-   IFC2x3, IFC4 and IFC4.3 import and export
-   Opens DWG and DXF
-   AI assistant, MCP server and Lua scripts
-   Windows, macOS (beta) and Linux; AGPL-3.0

### Web-Based 3D CAD

#### jsketcher [![GitHub Stars](https://img.shields.io/github/stars/xibyte/jsketcher?style=social)](https://github.com/xibyte/jsketcher)

<https://github.com/xibyte/jsketcher>

A **parametric, sketch-based CAD system running in the browser**.

**Key Features**

-   Constraint-driven sketches
-   OpenCascade via WebAssembly
-   Browser-native CAD kernel
-   One of the most advanced web CAD projects

#### chili3d [![GitHub Stars](https://img.shields.io/github/stars/xiangechen/chili3d?style=social)](https://github.com/xiangechen/chili3d)

<https://github.com/xiangechen/chili3d>

A lightweight **web-based 2D/3D CAD editor** focused on sketches and parametric modeling.

**Key Features**

-   Sketch-driven CAD workflow
-   2D + 3D modeling
-   Runs fully in the browser
-   Three.js rendering
-   Ideal for CAD experimentation

#### SolidCraft [![GitHub Stars](https://img.shields.io/github/stars/tangency-labs/solidcraft?style=social)](https://github.com/tangency-labs/solidcraft)

<https://github.com/tangency-labs/solidcraft>  
Website: <https://solidcraft.io>

An open-source **parametric CAD app built in Rust**, running directly in the browser as well as native desktop builds.

**Key Features**

-   Parametric, sketch-based modeling in-browser
-   Rust-based CAD kernel compiled to WebAssembly
-   Timeline-based parametric modeling (extrude, revolve, fillet)
-   One-click native downloads for Windows, Mac, and Linux
-   Ships an MCP server so AI agents can create, measure, and export models

#### Open Poly [![GitHub Stars](https://img.shields.io/github/stars/eitan27/open-poly?style=social)](https://github.com/eitan27/open-poly)

<https://github.com/eitan27/open-poly>  
Live app: <https://openpoly.dev>

A free, open-source (GPL-3.0) **parametric 3D CAD application that runs entirely in the browser**, pairing the core modeling tools of desktop CAD with a cleaner, simpler workflow. No sign-up or install.

**Key Features**

-   Sketch engine powered by planegcs, the solver behind FreeCAD
-   Solid modeling: extrude, revolve, sweep, loft, shell, fillet, chamfer, mirror, booleans, patterns, and more
-   Feature timeline and variables: change a dimension and the whole model updates
-   STEP and DXF import; STEP and STL export
-   Documents stay on your machine, with optional Google Drive sync; also works offline
-   Works with AI agents through a built-in MCP server (when self-hosted)

#### Thingport Studio [![GitHub Stars](https://img.shields.io/github/stars/Thingport/Thingport?style=social)](https://github.com/Thingport/Thingport)

<https://github.com/Thingport/Thingport>  
Studio guide: <https://github.com/Thingport/Thingport/blob/main/docs/guides/studio.md>

A **parametric, browser-based CAD editor for 3D-printable parts**, built into Thingport, an open-source (AGPL-3.0) self-hosted library for 3D print models. Geometry is mesh-based (Manifold), not B-Rep.

**Key Features**

-   Editable feature tree with named parameters and formulas; changing a dimension updates everything built from it
-   Sketches with extrude, revolve, loft and sweep, plus fillet, chamfer, shell, tapped holes, patterns, text and booleans
-   STL, 3MF, STEP, OBJ and GLB import (converted to mesh); STL and multi-plate, multi-color 3MF export
-   Print checks for overhangs, thin walls and bed fit, and print settings saved in the 3MF
-   Designs parts from a text prompt with a local or cloud AI model, or through a built-in MCP server; every step stays editable
-   Runs on your own server with Docker; no proprietary CAD application needed

## 🧑‍💻 Code-Driven / Scriptable CAD

Design CAD models using **code instead of GUI interactions** — ideal for **reproducible, parametric, automated, and version-controlled** workflows.

#### CadQuery [![GitHub Stars](https://img.shields.io/github/stars/CadQuery/cadquery?style=social)](https://github.com/CadQuery/cadquery)

<https://github.com/CadQuery/cadquery>

A Python library for **parametric, script-based CAD modeling** built on OpenCascade.

**Key Features**

-   Pythonic CAD API
-   B-Rep modeling via OpenCascade
-   Constraint-friendly workflows
-   Widely used in engineering automation
-   Strong ecosystem (CQ-editor, exporters)

#### OpenJSCAD [![GitHub Stars](https://img.shields.io/github/stars/jscad/OpenJSCAD.org?style=social)](https://github.com/jscad/OpenJSCAD.org)

<https://github.com/jscad/OpenJSCAD.org>

A JavaScript-based CAD system for **scriptable solid modeling** in the browser and Node.js.

**Key Features**

-   JavaScript CAD modeling
-   Browser and CLI support
-   CSG-based modeling
-   STL / AMF / 3MF export
-   Popular in maker and web CAD communities

#### replicad [![GitHub Stars](https://img.shields.io/github/stars/sgenoud/replicad?style=social)](https://github.com/sgenoud/replicad)

<https://github.com/sgenoud/replicad>

A JavaScript library for **browser-native, code-driven 3D CAD modeling** built on OpenCascade.

**Key Features**

-   OpenCascade abstraction — full B-Rep modeling power in the browser
-   CadQuery-inspired streamlined API: sketch → shape → modify workflow
-   Browser-native execution with no server dependency
-   STEP export, fillets, chamfers, and other industrial-grade kernel features
-   Modern JavaScript ecosystem, integrates with existing web tooling

#### Manifold [![GitHub Stars](https://img.shields.io/github/stars/elalish/manifold?style=social)](https://github.com/elalish/manifold)

<https://github.com/elalish/manifold>

A fast and robust **mesh geometry library** supporting CSG and implicit (SDF) operations.

**Key Features**

-   High-performance mesh booleans
-   CSG and SDF-based modeling
-   Robust handling of non-manifold geometry
-   Used internally by OpenSCAD
-   Suitable for CAD → mesh pipelines

#### SolidPython [![GitHub Stars](https://img.shields.io/github/stars/SolidCode/SolidPython?style=social)](https://github.com/SolidCode/SolidPython)

<https://github.com/SolidCode/SolidPython>

A Python frontend that generates **OpenSCAD-compatible code**.

**Key Features**

-   Pythonic wrapper for OpenSCAD
-   Parametric & reproducible designs
-   Easy integration with Python tooling
-   Ideal for quick scripting and automation

#### ArchLang [![GitHub Stars](https://img.shields.io/github/stars/ChanMeng666/archlang?style=social)](https://github.com/ChanMeng666/archlang)

<https://github.com/ChanMeng666/archlang>

Open-source (MIT) **floor plans as code**: a plain-text `.arch` file compiles to dimensioned SVG, DXF, PDF and PNG, with a linter that checks the result.

**Key Features**

-   Deterministic output: the same text gives the same drawing
-   DXF export with blocks, in millimetres
-   Checks for doors, reachability, clearances and more, with fix suggestions
-   CLI, browser playground, VS Code extension and an MCP server

#### hackerscad [![GitHub Stars](https://img.shields.io/github/stars/trikko/hackerscad?style=social)](https://github.com/trikko/hackerscad)

<https://github.com/trikko/hackerscad>

A **parametric CAD where the model is code**, written in D and built on OpenCascade. Models are plain scripts with a C-style syntax, familiar to anyone who knows C, Java or JavaScript.

**Key Features**

-   B-Rep modeling via OpenCascade: fillets, chamfers, shells, lofts, patterns and more
-   Desktop app (Linux, Windows, macOS) with live code editor and 3D view
-   GUI actions and constrained sketches write code back into the model
-   STEP / STL / 3MF export and 2D drawings
-   MCP server: AI agents work in the same window you use, and you can work alongside them

#### Waterfall CAD [![GitHub Stars](https://img.shields.io/github/stars/joe-warren/opencascade-hs?style=social)](https://github.com/joe-warren/opencascade-hs)

<https://github.com/joe-warren/opencascade-hs>

Playground: <https://doscienceto.it/waterpark/>

A **declarative CAD/solid modeling Haskell library**, based on the OpenCascade kernel.

**Key Features**

-   B-Rep modeling via OpenCascade: fillets, chamfers, lofts and more
-   STEP / STL / OBJ / glTF output
-   Diagram output to SVG
-   Purely functional API
-   [Browser-based playground](https://doscienceto.it/waterpark/)

#### ImplicitCAD [![GitHub Stars](https://img.shields.io/github/stars/Haskell-Things/ImplicitCAD?style=social)](https://github.com/Haskell-Things/ImplicitCAD)

<https://github.com/Haskell-Things/ImplicitCAD>

Website: <https://implicitcad.org/>

An open-source (AGPL-3.0) **programmatic CAD system written in Haskell**, with its own implicit-function CAD kernel. It can be used as a Haskell library, or via its own extended implementation of the OpenSCAD language.

**Key Features**

-   Pure Haskell CAD kernel
-   CSG with rounded unions, intersections and differences
-   Reads OpenSCAD-style files (ExtOpenSCAD)
-   2D and 3D output: SVG, STL, OBJ and more
-   G-code generation

#### outprinted [![GitHub Stars](https://img.shields.io/github/stars/outprinted/outprinted?style=social)](https://github.com/outprinted/outprinted)

<https://github.com/outprinted/outprinted>

Website: <https://outprinted.com>

An open-source (AGPL-3.0), local-first **parametric 3D CAD workbench and MCP server** built on OpenCascade (`build123d`) and OrcaSlicer. Coding agents write editable Python CAD projects that you inspect, tune with live sliders, check for printability, and slice locally.

**Key Features**

-   B-Rep solid modeling via OpenCascade (`build123d`) with plain Python files you can version in Git
-   Cross-platform desktop app (macOS, Windows, Linux) and MCP server (`npx outprinted install`) with no external CAD install required
-   Printability and geometry checks: watertightness, thin walls, overhangs, stability, and moving-assembly collisions
-   Built-in OrcaSlicer slicing with layer preview, presets for Bambu Lab, Prusa, Voron, Creality, Anycubic and Elegoo printers, and direct Bambu Lab printing
-   Export to STEP, 3MF, STL, GLB, and dimensioned SVG drawings; import STEP, IGES, BREP, STL, 3MF, and KiCad boards

## 🤖 AI-Assisted Design & Agents

Projects related to **CAD MCP servers, AI agents, agent skills, and harness plugins** have moved to a dedicated list:

➡️ **[Awesome CAD Agent](https://github.com/mlightcad/awesome-cad-agent)** — a curated list of CAD MCP servers, AI agents, and harness plugins.

## 🌐 Web-Based CAD / DXF Viewers

#### MLightCAD CAD Viewer [![GitHub Stars](https://img.shields.io/github/stars/mlightcad/mlightcad?style=social)](https://github.com/mlightcad/mlightcad)

<https://github.com/mlightcad/mlightcad>

High-performance CAD viewer focused on correctness and scale.

**Key Features**

-   DXF/DWG support
-   Large drawing optimization
-   Layer control & snapping
-   No server dependency

#### dxf-viewer [![GitHub Stars](https://img.shields.io/github/stars/vagran/dxf-viewer?style=social)](https://github.com/vagran/dxf-viewer)

<https://github.com/vagran/dxf-viewer>

A minimal DXF viewer for quick embedding.

**Key Features**

-   Lightweight
-   Canvas-based rendering
-   Simple DXF support

#### three-dxf [![GitHub Stars](https://img.shields.io/github/stars/gdsestimating/three-dxf?style=social)](https://github.com/gdsestimating/three-dxf)

<https://github.com/gdsestimating/three-dxf>

DXF loader for Three.js scenes.

**Key Features**

-   DXF → Three.js conversion
-   WebGL-friendly
-   Easy integration with 3D viewers

#### gemini-viewer-examples [![GitHub Stars](https://img.shields.io/github/stars/pattern-x/gemini-viewer-examples?style=social)](https://github.com/pattern-x/gemini-viewer-examples)

<https://github.com/pattern-x/gemini-viewer-examples>

Example projects and demos showcasing the **Gemini CAD viewer**, a WebGL-based 3D viewer optimized for CAD data.

**Key Features**

-   Interactive 3D model viewing in the browser
-   WebGL/WebGPU rendering
-   Includes examples for various CAD formats
-   Good starting point for integrating web CAD viewers

#### dxf-kit [![GitHub Stars](https://img.shields.io/github/stars/arbaev/dxf-kit?style=social)](https://github.com/arbaev/dxf-kit)

<https://github.com/arbaev/dxf-kit>

A browser-native **DXF parser + Three.js/WebGL renderer** (MIT) with ready-made Vue, React and Web Component viewers. Everything runs client-side — no upload, no server.

**Key Features**

-   Custom DXF parser (no external parser dependency) + Three.js renderer
-   22 entity types: lines, arcs, splines, polylines, dimensions, leaders, hatches, blocks, etc.
-   29 AutoCAD hatch patterns, variable-width polylines, standard arrowheads, linetypes
-   Drop-in wrappers: `dxf-vuer` (Vue 3), `dxf-react` (React 18+), `dxf-lit` (`<dxf-viewer>` Web Component), or vanilla js
-   Interactive tools: distance/area/angle measurement, layer panel, entity picking, dark theme
-   Parser also runs headless in Node.js (`dxf-render/parser`)

#### ViewStep3D [![GitHub Stars](https://img.shields.io/github/stars/hanshan0228/viewstep3d?style=social)](https://github.com/hanshan0228/viewstep3d)

<https://github.com/hanshan0228/viewstep3d>  
Website: <https://viewstep3d.com>

A free, open-source (MIT) browser-based STEP/STP/STL/OBJ/GLB/3MF/IGES viewer and converter powered by Open CASCADE WebAssembly, with zero server uploads.

**Key Features**

-   Client-side parsing of STEP and other CAD formats — NDA-safe, no account or install
-   Measure STEP assemblies in mm, with sections, wireframe and triangle counts
-   Convert STEP to STL/OBJ/GLB locally in the browser
-   Supports files up to 100 MB

#### dwg.moonforge.tech [![GitHub Stars](https://img.shields.io/github/stars/jaaaco/dwg.moonforge.tech?style=social)](https://github.com/jaaaco/dwg.moonforge.tech)

<https://github.com/jaaaco/dwg.moonforge.tech>

Free DWG/DXF viewer that keeps the drawing on the reader's device: the file is decoded in the browser tab by GNU LibreDWG compiled to WebAssembly, with no upload, account or install. Built on `cad-simple-viewer` and `libredwg-web`.

**Key Features**

-   DWG and DXF opened entirely client-side
-   Layer visibility, and measuring that snaps to endpoints, crossings and midpoints
-   Vector PDF export on A4 to A0 sheets, fitted or at a fixed scale, written without a PDF library
-   GPL-3.0, English and Polish, deploys as static files

## 📐 DXF / DWG Parsers & Libraries

#### LibreDWG [![GitHub Stars](https://img.shields.io/github/stars/LibreDWG/libredwg?style=social)](https://github.com/LibreDWG/libredwg)

<https://github.com/LibreDWG/libredwg>

A C library for **reading and writing DWG files**, part of the GNU project.

**Key Features**

-   Native DWG read/write support
-   Covers multiple AutoCAD DWG versions
-   Low-level, spec-oriented implementation
-   Suitable for CAD import/export pipelines

#### ezdxf [![GitHub Stars](https://img.shields.io/github/stars/mozman/ezdxf?style=social)](https://github.com/mozman/ezdxf)

<https://github.com/mozman/ezdxf>

A Python library for **reading, writing, and modifying DXF files**.

**Key Features**

-   High-level Python API
-   Excellent DXF spec coverage
-   Actively maintained
-   Ideal for CAD automation and data processing
-   Popular in scripting and batch workflows

#### ACadSharp [![GitHub Stars](https://img.shields.io/github/stars/DomCR/ACadSharp?style=social)](https://github.com/DomCR/ACadSharp)

<https://github.com/DomCR/ACadSharp>

A .NET library for reading, writing, and manipulating DXF and DWG files without requiring AutoCAD.

**Key Features**

-   Native C# / .NET API
-   Read and write DXF (ASCII & binary) and DWG files
-   Strong support for CAD structures (Entities, Blocks, Layers, Tables, Styles)
-   Multi-version DXF/DWG compatibility
-   Fine-grained control over geometry and document data
-   No AutoCAD dependency
-   Open-source (MIT license), suitable for automation and CAD tooling

#### libdxfrw [![GitHub Stars](https://img.shields.io/github/stars/LibreCAD/libdxfrw?style=social)](https://github.com/LibreCAD/libdxfrw)

<https://github.com/LibreCAD/libdxfrw>

An open-source DXF/DWG read/write library.

**Key Features**

-   DXF + DWG support
-   Multiple AutoCAD versions
-   Core dependency for LibreCAD

#### dxf-parser [![GitHub Stars](https://img.shields.io/github/stars/gdsestimating/dxf-parser?style=social)](https://github.com/gdsestimating/dxf-parser)

<https://github.com/gdsestimating/dxf-parser>

A JavaScript DXF parser for web and Node.js.

**Key Features**

-   Browser-friendly
-   Common in web CAD viewers
-   Easy to extend

#### dxf-json [![GitHub Stars](https://img.shields.io/github/stars/dotoritos-kim/dxf-json?style=social)](https://github.com/dotoritos-kim/dxf-json)

<https://github.com/dotoritos-kim/dxf-json>

A tool for **converting DXF files to JSON format** for easier processing in web and scripting environments.

**Key Features**

-   Converts DXF to structured JSON
-   Browser and Node.js friendly
-   Lightweight and easy to integrate

## 🔄 CAD File Converters & Interoperability

Tools focused on **converting and exchanging data between CAD file formats** — especially translating proprietary native formats (SolidWorks, CATIA, NX, Creo, Inventor) into neutral interchange formats like STEP.

#### cadmpeg [![GitHub Stars](https://img.shields.io/github/stars/cadmpeg/cadmpeg?style=social)](https://github.com/cadmpeg/cadmpeg)

<https://github.com/cadmpeg/cadmpeg>

A command-line tool for **inspecting and converting native CAD files**, built in Rust with a clean-room approach — an open-source alternative to proprietary vendor translation SDKs.

**Key Features**

-   Broad native format support: SolidWorks `.sldprt`, Inventor `.ipt`/`.iam`, Fusion 360 `.f3d`, CATIA V5 `.CATPart`, NX / Creo `.prt`, Rhino `.3dm`, ASM/ACIS `.sat`/`.smt`, FreeCAD `.FCStd`
-   Convert native CAD files to STEP (and inspect, measure, and diff geometry between files)
-   Clean-room decoders — format knowledge from public documentation and legally possessed files, no vendor SDKs
-   Per-format support-level ladder with documented byte-level format profiles
-   Rust workspace with reusable crates for embedding native CAD import into applications
-   Apache 2.0 (code), CC BY 4.0 (docs), cross-platform install (Homebrew, installer scripts, cargo)

#### OpenSKP [![GitHub Stars](https://img.shields.io/github/stars/iamahsanmehmood/openskp?style=social)](https://github.com/iamahsanmehmood/openskp)

<https://github.com/iamahsanmehmood/openskp>

An open-source **reader, writer and converter for SketchUp `.skp` files**, worked out from the files themselves, with no SketchUp install or Trimble SDK.

**Key Features**

-   Reads classic SketchUp files (4 to 2020) and the 2021+ format, and writes new `.skp` files
-   Converts to glTF/GLB, OBJ, STL, PLY, DXF, IFC4 and ThatOpen Fragments
-   Libraries for Python, TypeScript, C#/.NET, Dart, C++ and Rust (PyPI, npm, NuGet, pub.dev)
-   Blender and FreeCAD add-ons for `.skp` import and export
-   MIT license

#### sw2step [![GitHub Stars](https://img.shields.io/github/stars/maodiehaqi/sw2step?style=social)](https://github.com/maodiehaqi/sw2step)

<https://github.com/maodiehaqi/sw2step>

A 100% local, zero-SolidWorks batch converter and pre-flight checker for translating SolidWorks assemblies (`.SLDASM`) and parts (`.SLDPRT`) into exact B-Rep **STEP (AP214)**, 3MF, and STL.

**Key Features**

-   Exact B-Rep STEP (AP214) export for both parts (`.SLDPRT`) and multi-part assemblies (`.SLDASM`) without requiring a local SolidWorks installation (built on SolidSeas)
-   Also exports tessellated 3MF and binary STL meshes for 3D printing workflows
-   Pre-flight reference integrity checker (`sw2step check`) that flags missing `.SLDPRT` files before conversion
-   Direct folder and Pack-and-Go `.zip` batch conversion with Zip Slip protection and automatic duplicate-copy filtering
-   Exports Excel-friendly BOM `.csv` and geometry quality reports (closed solids, face counts, max deviation)
-   Apache 2.0 license; cross-platform Python CLI, loopback-only (`127.0.0.1`) bilingual Web UI, and standalone Windows `.exe`

#### mesh2cad [![GitHub Stars](https://img.shields.io/github/stars/emirmrkaljevic/mesh2cad?style=social)](https://github.com/emirmrkaljevic/mesh2cad)

<https://github.com/emirmrkaljevic/mesh2cad>

A Python CLI and MCP server that converts an STL mesh of a simple mechanical part into an exact STEP solid plus an editable CadQuery, OpenSCAD, or FreeCAD script with named dimensions.

**Key Features**

-   Fits planes, cylinders, holes, bosses, fillets, and L-brackets from a mesh and writes STEP
-   Emits parametric CadQuery, OpenSCAD, and FreeCAD scripts you can edit with one number
-   Self-check gate reports deviation and volume error, and refuses a script when the fit is not good enough
-   MCP server (`mesh2cad mcp`) plus a CLI (`convert`, `params`, `edit`)
-   MIT license, published on PyPI as `mesh2cad`

## 🧰 CAD Libraries & Kernels

### Geometry & Modeling Kernels

#### Open Cascade Technology (OCCT) [![GitHub Stars](https://img.shields.io/github/stars/Open-Cascade-SAS/occt?style=social)](https://github.com/Open-Cascade-SAS/occt)

<https://github.com/Open-Cascade-SAS/occt>

An industrial-grade **B-Rep geometry kernel**.

**Key Features**

- Solid & surface modeling: robust B-Rep modeling with Booleans, fillets, chamfers, offsets, sweeps, drafts, and advanced construction tools.

- Rich geometric algorithms: point/surface projection, curve/surface intersections, analytical and approximate constructions.

- NURBS & parametric geometry: support for NURBS curves and surfaces, transformations, and analytic primitives (planes, cylinders, cones, spheres, etc.).

- Data interoperability: import/export for STEP, IGES, STL, VRML, BREP plus extended exchange with attributes and assembly (XCAF).

- Shape healing & model repair: tools to correct inconsistencies in imported CAD models.

- Visualization & rendering: interactive 3D display, selection, shading, real-time ray tracing, layered display controls.

- Mesh handling: conversion between exact geometry and tessellated meshes for display and rapid prototyping workflows.

- Application framework: document management (OCAF), undo/redo, attribute tracking, and extensible architecture.

- Modular C++ class libraries designed for rapid development of domain-specific CAD/CAM/CAE applications.

#### pythonOCC [![GitHub Stars](https://img.shields.io/github/stars/tpaviot/pythonocc?style=social)](https://github.com/tpaviot/pythonocc)

<https://github.com/tpaviot/pythonocc>

Python bindings for OpenCascade.

**Key Features**

-   Rapid CAD prototyping
-   Scriptable B-Rep modeling
-   Research & automation friendly

#### TiGL [![GitHub Stars](https://img.shields.io/github/stars/DLR-SC/tigl?style=social)](https://github.com/DLR-SC/tigl)

<https://github.com/DLR-SC/tigl>

A parametric geometry kernel for aircraft design based on CPACS and OpenCASCADE.

**Key Features**

- Parametric aircraft geometry (wings, fuselages, control surfaces)
- CPACS-driven modeling workflow
- NURBS-based surface generation (built on OCCT)
- Geometry queries (surface points, intersections, sections)
- Export to STEP, IGES, STL, VTK, Collada
- Multi-language bindings (C, C++, Python, Java, MATLAB)
- Includes TiGL Viewer for geometry visualization

#### libfive [![GitHub Stars](https://img.shields.io/github/stars/libfive/libfive?style=social)](https://github.com/libfive/libfive)

<https://github.com/libfive/libfive>

A functional CAD kernel based on implicit geometry (SDF).

**Key Features**

-   Infinite resolution geometry
-   Functional modeling paradigm
-   Excellent for generative CAD

#### USD BRep [![GitHub Stars](https://img.shields.io/github/stars/NVIDIA-Omniverse/usd-brep?style=social)](https://github.com/NVIDIA-Omniverse/usd-brep)

<https://github.com/NVIDIA-Omniverse/usd-brep>

A standalone **NURBS-based boundary representation (B-Rep) solid modeling library** from NVIDIA Omniverse, with C++ and Python APIs and native OpenUSD integration.

**Key Features**

-   NURBS-based B-Rep solid modeling kernel
-   C++ and Python APIs, including Boolean operations
-   OpenUSD schema plugin (omniSolid) for precise B-Rep geometry in USD scenes
-   SMLib-to-USD mesh authoring workflow and B-Rep asset healing tools
-   Interactive Python GUI for exploration
-   Cross-platform (Windows, Linux, macOS)

#### truck [![GitHub Stars](https://img.shields.io/github/stars/ricosjp/truck?style=social)](https://github.com/ricosjp/truck)

<https://github.com/ricosjp/truck>

A **B-Rep shape processing kernel written in Rust**, developed by RICOS and designed as a collection of small, independently replaceable crates with WebGPU-based visualization.

**Key Features**

-   NURBS / B-spline geometry and B-Rep topology (vertex, edge, wire, face, shell, solid)
-   Boolean operations on solids
-   Mesh generation and tessellation (truck-meshalgo)
-   STEP import/export (truck-stepio)
-   wgpu-based rendering and shape viewers; JavaScript wrapper (truck-js)

#### Gensolid [![GitHub Stars](https://img.shields.io/github/stars/LAU-MARS/Gensolid?style=social)](https://github.com/LAU-MARS/Gensolid)

<https://github.com/LAU-MARS/Gensolid>

An open-source **B-Rep modeling kernel in Rust, benchmarked against Parasolid**, with most code generated by LLM agents in a recursive self-improvement (RSI) loop and validated by a human-owned verifier.

**Key Features**

-   Parasolid-style data model: analytic surfaces, NURBS, and procedural surfaces with non-manifold topology
-   Tolerant modeling with exact predicates and interval arithmetic
-   PK-style C API plus Python and WebAssembly bindings (PyPI / npm)
-   Parasolid XT import and STEP (planar AP203) support
-   Verifier-first development with validity checkers and OCCT differential testing
-   Pre-alpha status, Apache-2.0

#### Arris [![GitHub Stars](https://img.shields.io/github/stars/arris-labs/arris?style=social)](https://github.com/arris-labs/arris)

<https://github.com/arris-labs/arris>

A **B-Rep geometry kernel written from scratch in pure Rust** (MIT OR Apache-2.0), with a Python package, for code-CAD scripts, AI agents and CAE pipelines.

**Key Features**

-   Analytic and NURBS geometry; every vertex, edge and face carries its own tolerance
-   Booleans, fillet and chamfer (including free-form faces), shell, sweep and loft
-   Every operation returns provenance: the faces, edges and vertices it generated, modified and deleted
-   STEP reader (with repair of small gaps and reversed faces, assemblies) and AP214 export
-   Deterministic output, tested against Open CASCADE used as an oracle, including byte-identical bodies on `wasm32`
-   Python modelling layer (`arris.build`) for scripting; `pip install arris`

### Constraint Solvers

#### KittyCAD / ezpz [![GitHub Stars](https://img.shields.io/github/stars/KittyCAD/ezpz?style=social)](https://github.com/KittyCAD/ezpz)

<https://github.com/KittyCAD/ezpz>

A modern geometric constraint solver for parametric CAD.

**Key Features**

-   Rust + WebAssembly
-   Designed for sketches
-   Web-CAD ready

#### NeoGeoSolver.NET [![GitHub Stars](https://img.shields.io/github/stars/NoteCAD/NeoGeoSolver.NET?style=social)](https://github.com/NoteCAD/NeoGeoSolver.NET)

<https://github.com/NoteCAD/NeoGeoSolver.NET>

A geometric constraint solver written in C#.

**Key Features**

-   Sketch constraint solving
-   Educational & practical
-   Clean solver design

#### Frontier [![GitHub Stars](https://img.shields.io/github/stars/Geoplexity/Frontier?style=social)](https://github.com/Geoplexity/Frontier)

<https://github.com/Geoplexity/Frontier>

A research-oriented **geometric constraint solving framework** for parametric CAD systems.

**Key Features**

-   Focused on geometric constraint solving
-   Designed for sketch-based CAD
-   Emphasizes robustness and correctness
-   Suitable for academic and experimental CAD engines
-   Clear separation between geometry and solver logic

#### pygeosolve [![GitHub Stars](https://img.shields.io/github/stars/SeanDS/pygeosolve?style=social)](https://github.com/SeanDS/pygeosolve)

<https://github.com/SeanDS/pygeosolve>

A Python-based **geometric constraint solver** using numerical optimization techniques.

**Key Features**

-   Written in Python
-   Uses numerical methods to solve constraints
-   Suitable for prototyping and research
-   Easy to integrate with Python CAD workflows
-   Helpful for understanding constraint-solving fundamentals

#### constraint-solver (gcs) [![GitHub Stars](https://img.shields.io/github/stars/ericPrince/constraint-solver?style=social)](https://github.com/ericPrince/constraint-solver)

<https://github.com/ericPrince/constraint-solver>

A pure-Python **geometric constraint solver** that decomposes a constraint system into fully constrained subsets and solves them in dependency order.

**Key Features**

-   Pure Python, no native dependencies
-   Automatically splits the constraint graph into independent, fully constrained equation/variable sets
-   Solves each subset separately, then propagates results along graph dependencies
-   Constraint graph and geometry visualisation for debugging (matplotlib)
-   Small, readable reference implementation for learning how CAD sketch solvers work

#### PlaneGCS [![GitHub Stars](https://img.shields.io/github/stars/CadQuery/PlaneGCS?style=social)](https://github.com/CadQuery/PlaneGCS)

<https://github.com/CadQuery/PlaneGCS>

A standalone C++ packaging of **FreeCAD's planegcs** — the geometric constraint solver that powers FreeCAD's Sketcher.

**Key Features**

-   2D geometric constraints: coincident, distance, angle, tangent, perpendicular, parallel, symmetry, etc.
-   Sparse linear algebra via Eigen and constraint-graph decomposition via Boost.Graph
-   Diagnostics for redundant, conflicting, and partially redundant constraint sets
-   CMake build with no GUI dependency — usable as a sketch solver in other CAD applications
-   LGPL-2.1, same solver code used inside FreeCAD

#### SolveSpace Solver (libslvs) [![GitHub Stars](https://img.shields.io/github/stars/solvespace/solvespace?style=social)](https://github.com/solvespace/solvespace)

<https://github.com/solvespace/solvespace>

The geometric constraint solver from the SolveSpace CAD application (listed under Desktop 3D CAD), reusable as a standalone library via its C API.

**Key Features**

-   2D/3D geometric constraint solving — the same solver that powers SolveSpace
-   Usable independently through the libslvs C API (slvs.h)
-   Third-party Python bindings available (py-slvs)
-   Well-suited for sketch solving and assembly constraints in other CAD tools

### Mesh Processing & Boolean Engines

#### CGAL [![GitHub Stars](https://img.shields.io/github/stars/CGAL/cgal?style=social)](https://github.com/CGAL/cgal)

<https://github.com/CGAL/cgal>

The gold standard for computational geometry.

**Key Features**

-   Robust mesh booleans
-   Exact arithmetic
-   Research & industrial use

#### libigl [![GitHub Stars](https://img.shields.io/github/stars/libigl/libigl?style=social)](https://github.com/libigl/libigl)

<https://github.com/libigl/libigl>

A simple geometry processing library.

**Key Features**

-   Mesh analysis & deformation
-   Academic-friendly
-   Easy integration

#### Manifold [![GitHub Stars](https://img.shields.io/github/stars/elalish/manifold?style=social)](https://github.com/elalish/manifold)

<https://github.com/elalish/manifold>

A fast and robust mesh boolean engine.

**Key Features**

-   Handles non-manifold input
-   Used by OpenSCAD
-   Performance-focused

#### OpenVDB [![GitHub Stars](https://img.shields.io/github/stars/AcademySoftwareFoundation/openvdb?style=social)](https://github.com/AcademySoftwareFoundation/openvdb)

<https://github.com/AcademySoftwareFoundation/openvdb>

A sparse volumetric representation library.

**Key Features**

-   Voxel-based booleans
-   CAD ↔ VFX pipelines
-   Extremely scalable

#### Crater [![GitHub Stars](https://img.shields.io/github/stars/UverseLabs/crater?style=social)](https://github.com/UverseLabs/crater)

<https://github.com/UverseLabs/crater>

A fast triangle-mesh geometry library in Rust that runs on the CPU, the GPU and in the browser. Mesh only, no B-Rep.

**Key Features**

-   Mesh booleans with exact predicates; closed inputs that do not cross themselves give closed results
-   Repair, simplification, offsets, slicing and distance queries
-   Vulkan, Metal, Direct3D 12 and WebGPU, with no CUDA required
-   Reads and writes STL, OBJ and PLY
-   Free browser editor, MIT licensed

## 🛠 Specialized CAD Tools

#### OpenVSP [![GitHub Stars](https://img.shields.io/github/stars/OpenVSP/OpenVSP?style=social)](https://github.com/OpenVSP/OpenVSP)

<https://github.com/OpenVSP/OpenVSP>

A parametric aircraft geometry modeling tool developed by NASA.

**Key Features**

-   Aircraft-specific parametric modeling
-   Aerospace-grade geometry
-   Industry & research usage

#### Fritzing [![GitHub Stars](https://img.shields.io/github/stars/fritzing/fritzing-app?style=social)](https://github.com/fritzing/fritzing-app)

<https://github.com/fritzing/fritzing-app>

An electronics CAD and prototyping tool.

**Key Features**

-   Schematic + PCB + breadboard views
-   Maker-friendly
-   Open hardware ecosystem

#### ModelViewer [![GitHub Stars](https://img.shields.io/github/stars/sharjith/ModelViewer-Qt?style=social)](https://github.com/sharjith/ModelViewer-Qt)

<https://github.com/sharjith/ModelViewer-Qt>

A free **3D CAD and mesh viewer** with analysis tools (a viewer, not a modeller), written in C++ and Qt 6.

**Key Features**

-   Opens STEP, IGES, BREP, glTF, OBJ, IFC, DXF and more, with true B-Rep edges (OpenCASCADE)
-   Ray tracing on the CPU or an NVIDIA GPU, with denoising
-   Measurement, annotation, section and exploded views, PDF reports
-   Mesh repair, shrink wrap, subdivision and surface analysis (CGAL)
-   Simulation-result viewer for VTK, CalculiX, Exodus, CGNS, MED and OpenFOAM data

#### caddiff [![GitHub Stars](https://img.shields.io/github/stars/angel291592/caddiff?style=social)](https://github.com/angel291592/caddiff)

<https://github.com/angel291592/caddiff>

A command-line tool that compares two STEP assemblies and reports what changed, with both a visual diff and a machine-readable change list. Reads exported STEP files only and runs headless.

**Key Features**

-   Visual diff image with the changed geometry highlighted
-   Machine-readable change list (`diff_manifest.json`) and exit codes for CI
-   Headless container image; Apache-2.0

#### Kenzap Nesting [![GitHub Stars](https://img.shields.io/github/stars/kenzap/nesting-app?style=social)](https://github.com/kenzap/nesting-app)

<https://github.com/kenzap/nesting-app>

An open-source (Apache-2.0) desktop app for **2D nesting of DXF parts** on sheets and strips.

**Key Features**

-   DXF in / DXF out with preserved layers
-   Live preview while nesting runs
-   Common-line cutting and engraving layers
-   Built for CNC, laser and plasma

#### Kelvin [![GitHub Stars](https://img.shields.io/github/stars/hridaya423/kelvin?style=social)](https://github.com/hridaya423/kelvin)

<https://github.com/hridaya423/kelvin>

An open-source (GPL-3.0-or-later) **electronics CAD suite for PCB design** written in Rust, which opens and saves standard KiCad 10 projects. It is an independent project in early beta, not affiliated with KiCad.

**Key Features**

-   Schematic, board, 3D, Gerber, footprint and symbol editors in one wgpu window
-   Reads and writes KiCad 10 files; the 767 KiCad 10 corpus files it was tested on re-save byte-identical
-   Imports Altium, Eagle, EasyEDA, LTspice and seven other formats
-   `kicad-cli`-compatible command line, with fabrication zips for JLCPCB, PCBWay and OSH Park
-   Native Rust autorouter for selected nets
-   Windows, macOS (Apple silicon) and Linux; works offline and needs no KiCad install

#### EasyPDM [![GitHub Stars](https://img.shields.io/github/stars/pawelcel/EasyPDM?style=social)](https://github.com/pawelcel/EasyPDM)

<https://github.com/pawelcel/EasyPDM>  
Website: <https://easypdm.celmer.info>

An open-source (MIT), self-hosted **product data management (PDM) server for CAD files**, made for small engineering teams and used from the browser and from CAD add-ons.

**Key Features**

-   Part numbers, revisions, release statuses, locks and change history for parts and assemblies
-   Multi-level BOM with CSV export
-   Add-ons for SolidWorks, FreeCAD, SolidCraft and MitCad upload and download whole assemblies
-   Drawing title blocks filled in from the item's data
-   3D preview of GLB and STL models in the browser
-   Runs on Windows, Linux or Docker with PostgreSQL

## 📊 CAD Datasets

CAD datasets organized by **representation and supervision type**, covering **mesh-based geometry**, **parametric / B-Rep CAD**, and **language-guided (Text-to-CAD)** datasets.

### 🔺 Mesh-Based CAD / Shape Datasets

Datasets where geometry is represented primarily as **triangle meshes or point clouds**.  
Commonly used in **3D vision**, **shape generation**, and **geometry learning**, but *not* ideal for parametric CAD reconstruction.

#### ShapeNet (CAD subset) [![GitHub Stars](https://img.shields.io/github/stars/ShapeNet/ShapeNet?style=social)](https://github.com/ShapeNet/ShapeNet)

<https://github.com/ShapeNet/ShapeNet>

A massive dataset of 3D shapes, including many CAD-like objects.

**Key Features**

-   Large-scale mesh dataset
-   Category-level annotations
-   Widely used ML benchmark
-   Not parametric or editable CAD

#### PartNet [![GitHub Stars](https://img.shields.io/github/stars/daerduoCarey/PartNet?style=social)](https://github.com/daerduoCarey/PartNet)

<https://github.com/daerduoCarey/PartNet>

A structured dataset with hierarchical part annotations built on ShapeNet.

**Key Features**

-   Fine-grained part decomposition
-   Semantic part labels
-   Assembly-aware structure
-   Mesh-based representation

#### Text2Shape [![GitHub Stars](https://img.shields.io/github/stars/kchen92/text2shape?style=social)](https://github.com/kchen92/text2shape)

[https://github.com/kchen92/text2shape]()

A dataset pairing natural language descriptions with 3D shapes.

**Key Features**

-   Text ↔ mesh pairs
-   Early benchmark for text-driven 3D generation
-   Useful for multimodal pretraining
-   Not parametric CAD

#### 3D-Printed Wall Shadow Lamp Specs & Fit Coupons [![GitHub Stars](https://img.shields.io/github/stars/forestelf/3d-printed-wall-shadow-lamp-specs?style=social)](https://github.com/forestelf/3d-printed-wall-shadow-lamp-specs)

<https://github.com/forestelf/3d-printed-wall-shadow-lamp-specs>

An open-source (MIT) benchmark pack of watertight `.3mf` FDM tolerance-calibration meshes paired with machine-readable JSON datasets for point-source wall-shadow optics and low-voltage hardware clearances.

**Key Features**

-   Three pre-centered `.3mf` calibration plates (`180 / 220 / 256 mm` beds) with verified vertex/triangle counts and SHA-256 manifests (`0.00 mm²` overhang, support-free)
-   Stepped `2.02 / 2.06 / 2.10 mm` mating slots, `0.73%`-strain in-plane XY leaf-spring snap, `Ø10.14 mm` 3-rib tube collet, and `Ø4.40 mm` cord gauge meshes
-   Machine-readable JSON specs (`optics-benchmarks.json`, `tolerance-coupons.json`, `dual-power-bom.json`) covering penumbra math and mutually exclusive Dual-Power: 5V USB Wired (smart-plug ready) or Cordless 3×AAA (rechargeable NiMH / alkaline) bounds
-   Zero-dependency Node.js (`>= 18`) CI validator (`npm run validate`) verifying 3MF ZIP/XML geometry, bed bounding boxes, and physics equations with no proprietary CAD install required

### 📐 Parametric / B-Rep CAD Datasets

Datasets that represent geometry as **procedural CAD programs**, **feature trees**, or **B-Rep solids**.  
These are critical for **editable CAD**, **design automation**, and **engineering-focused ML**.

#### ABC Dataset (Autodesk) [![GitHub Stars](https://img.shields.io/github/stars/AutodeskAILab/abc?style=social)](https://github.com/AutodeskAILab/abc)

<https://github.com/AutodeskAILab/abc>

A large-scale dataset of real-world CAD models.

**Key Features**

-   B-Rep + mesh representations
-   Industry-grade CAD geometry
-   High-quality solids
-   Popular benchmark for CAD reconstruction

#### Fusion 360 Gallery Dataset [![GitHub Stars](https://img.shields.io/github/stars/AutodeskAILab/Fusion360GalleryDataset?style=social)](https://github.com/AutodeskAILab/Fusion360GalleryDataset)

<https://github.com/AutodeskAILab/Fusion360GalleryDataset>

A dataset of parametric CAD models with full design history.

**Key Features**

-   Feature trees and construction sequences
-   Sketches + operations
-   Ideal for learning parametric modeling
-   Strong foundation for CAD ML research

#### DeepCAD [![GitHub Stars](https://img.shields.io/github/stars/ChrisWu1997/DeepCAD?style=social)](https://github.com/ChrisWu1997/DeepCAD)

<https://github.com/ChrisWu1997/DeepCAD>

A parametric CAD dataset with explicit procedural construction sequences.

**Key Features**

-   Programmatic CAD modeling steps
-   Sketch-based operations
-   Clean parametric representation
-   Ideal for sequence learning and CAD synthesis

#### WHUCAD [![GitHub Stars](https://img.shields.io/github/stars/fazhihe/WHUCAD?style=social)](https://github.com/fazhihe/WHUCAD)

<https://github.com/fazhihe/WHUCAD>  
Paper: <https://journals.sagepub.com/doi/10.3233/ICA-240744>

A large-scale **feature-level parametric CAD dataset** designed to model advanced CAD operations beyond simple sketch–extrude workflows.

**Key Features**

-   Parametric CAD programs with structured command sequences
-   Includes advanced modeling features
-   Bridges low-level commands and high-level feature representations
-   Suitable for procedural CAD generation and feature learning

#### Zero-To-CAD 1M

<https://huggingface.co/datasets/ADSKAILab/Zero-To-CAD-1m>  
Paper: <https://arxiv.org/abs/2604.24479>

A million-scale dataset of **executable CadQuery construction sequences** synthesized entirely without real-world CAD data, produced by an agentic LLM in a feedback-driven CadQuery environment.

**Key Features**

-   ~1M geometrically validated samples (train / validation / test splits)
-   Executable, interpretable CadQuery Python per sample with operation JSON metadata
-   Multi-view renders (8×256×256), plus STL and STEP exports per model
-   Broad operation coverage: booleans, fillets, chamfers, shells, lofts, sweeps, patterns, and more
-   65 synthetic part categories; precomputed DINOv3 embeddings and FAISS nearest-neighbor index
-   Apache 2.0 license (Autodesk AI Lab)

**Primary Use Cases**

-   Training CAD sequence and program-synthesis models
-   Image-to-CAD reconstruction from multi-view renders
-   Benchmarking generative CAD models on diverse, validated geometry

### 📝 Text-Guided / Text-to-CAD Datasets

Datasets that **align natural language with CAD models or CAD programs**, enabling research in  
**Text → CAD generation**, **language-guided modeling**, and **multimodal CAD understanding**.

#### Text2CAD Dataset

<https://sadilkhan.github.io/text2cad-project/>

A large-scale dataset explicitly designed for **Text-to-CAD research**, aligning natural language with parametric CAD models.

**Key Features**

-   Natural language ↔ parametric CAD pairs
-   CAD represented as procedural programs
-   Fine-grained design intent annotations
-   Supports Text → CAD and CAD → Text tasks

**Primary Use Cases**

-   Text-to-parametric CAD generation
-   Language-driven CAD editing
-   CAD retrieval from natural language
-   Multimodal representation learning

#### Omni-CAD Dataset

<https://huggingface.co/datasets/jingwei-xu-00/Omni-CAD>

A large-scale **multimodal CAD dataset** designed for unified learning across **geometry, CAD programs, and natural language**.

**Key Features**

-   Multimodal CAD representation (geometry + program + language)
-   Supports **Text ↔ CAD ↔ Geometry** tasks
-   Includes parametric CAD construction sequences
-   Designed for training **foundation models for CAD**
-   Suitable for **CAD generation, understanding, and editing**

**Primary Use Cases**

-   Text-to-CAD generation
-   CAD program synthesis
-   Multimodal CAD representation learning
-   CAD understanding with language supervision

#### ShapeTalk [![GitHub Stars](https://img.shields.io/github/stars/ShapeTalk/ShapeTalk?style=social)](https://github.com/ShapeTalk/ShapeTalk)

[https://github.com/ShapeTalk/ShapeTalk]()

A dataset of language grounded in 3D geometry.

**Key Features**

-   Referring expressions for shapes
-   Language grounding in geometry
-   Useful for semantic understanding
-   Often combined with CAD datasets

#### Fusion 360 Gallery + Language (Derived) [![GitHub Stars](https://img.shields.io/github/stars/AutodeskAILab/Fusion360GalleryDataset?style=social)](https://github.com/AutodeskAILab/Fusion360GalleryDataset)

<https://github.com/AutodeskAILab/Fusion360GalleryDataset>

While not natively textual, Fusion 360 Gallery is frequently **augmented with synthetic or human-written descriptions** for Text-to-CAD experiments.

**Key Features**

-   Parametric CAD + feature trees
-   Common base dataset for text annotation
-   Used in weakly supervised Text-to-CAD research
-   Bridges classic CAD ML and language models

## 🤝 Contributing

Contributions are welcome!

Please open an issue or submit a pull request to suggest a new project, correct an existing entry, or improve project descriptions.

### Adding a Project

Entries should follow the format already used throughout this list:

```markdown
#### Project Name [![GitHub Stars](https://img.shields.io/github/stars/owner/repo?style=social)](https://github.com/owner/repo)

<https://github.com/owner/repo>

A one- or two-sentence description of what the project is and why it matters.

**Key Features**

-   Feature one
-   Feature two
-   Feature three
```

-   Place the entry in the most relevant existing category.
-   Keep the repository URL on its own line as a bare link.
-   Write three to six short, factual key features focused on technical capabilities.
-   Match the surrounding formatting (heading level, spacing, and bullet style).

### Inclusion Criteria

Projects should meet most of the following criteria:

-   Open-source with a public repository and a clearly stated license.
-   Directly related to CAD, engineering design, geometry processing, CAD file formats, or CAD automation.
-   Practical and reusable — working code, a usable library, or a genuinely useful dataset rather than a concept or demo.
-   Have a meaningful README with documentation and basic usage or installation instructions.
-   Actively maintained, or historically / technically significant.
-   Preferably have more than 100 GitHub stars (indicative only, not a hard requirement).

### Project Classification

To keep the list organized:

-   **2D CAD Software** — desktop or browser-based drafting applications.
-   **3D CAD Modelers** — parametric, solid, or mesh-based modeling applications.
-   **Code-Driven / Scriptable CAD** — libraries and tools for modeling with code.
-   **Web-Based CAD / DXF Viewers** — in-browser viewing and rendering tools.
-   **DXF / DWG Parsers & Libraries** — file-format readers, writers, and parsers.
-   **CAD File Converters & Interoperability** — cross-format translation and exchange.
-   **CAD Libraries & Kernels** — geometry kernels, constraint solvers, and mesh processing engines.
-   **Specialized CAD Tools** — domain-specific tools such as aerospace or electronics CAD.
-   **CAD Datasets** — mesh-based, parametric / B-Rep, and text-guided CAD datasets.
-   **CAD Research & Related** — AI-assisted design, agents, and research projects.

A project may fit several categories. List it once in the category representing its main contribution, and add cross-references where useful.

### Quality Guidelines

-   Prefer projects with maintained, working code over abandoned forks or conceptual demos.
-   Clearly distinguish B-Rep / solid modeling from mesh-only geometry.
-   Mention supported CAD applications, file formats, and platforms.
-   Note whether the project depends on a proprietary or locally installed CAD application.
-   Keep descriptions factual and concise; avoid duplicate entries and unmaintained forks unless they add meaningful functionality.
-   Star counts are indicative and should not be treated as a permanent inclusion requirement.
