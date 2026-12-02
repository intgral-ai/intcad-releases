<p align="center">
  <img src="assets/branding/open-skyfall-mark-1024.png" width="96" height="96" alt="Intcad" />
</p>

<h1 align="center">Intcad</h1>

<p align="center">
  <strong>A parametric 3D CAD application for Windows, macOS and Linux, built in Rust.</strong><br />
  Sketch, constrain, and build solids on a parametric feature timeline. Change a dimension
  and the model rebuilds. Automate the same command model from the headless CLI or through MCP.
</p>

<p align="center">
  An <a href="https://github.com/intgral-ai">Intgral</a> product. The CAD foundation is
  developed in the public <a href="https://github.com/intgral-ai/intcad-platform">IntCAD Platform</a>
  repository and derives from <a href="https://github.com/tangency-labs/solidcraft">SolidCraft</a>.
</p>

## Download

This repository distributes the packages; it does not contain product source. Installers are
published on the [Releases](https://github.com/intgral-ai/intcad-releases/releases) page.
Each release lists its packages together with `SHA256SUMS.txt` and its detached Minisign
signature. Check the checksum list before installing, and authenticate it with a release key
obtained independently of the download page.

The v0.1.3 release notes describe the published package set, operating-system signing
limits and update routes.

## What works

Early but usable for simple parts:

- **Sketches and constraints:** lines, arcs, splines, text and more, solved by the built-in
  constraint solver, with parameter-driven dimensions.
- **Features:** extrude, revolve, sweep, loft, fillet, chamfer, shell, draft, holes, threads,
  patterns, mirror, split and combine on an editable parametric timeline.
- **Parameters and configurations** with unit-aware expressions.
- **Assemblies** with joints, motion studies, contact sets, interference and mass properties.
- **Sheet metal** with flanges, hems, fold/unfold and flat patterns, and plastic enclosure
  features.
- **Files:** STEP, IGES, 3MF, STL, OBJ and glTF in and out where supported, URDF export,
  `.sc` designs. `.solidcraft` files from earlier releases still open.
- **Desktop app, headless CLI and MCP server** share the same command model.

## AI agents (MCP)

The headless CLI exposes a [Model Context Protocol](https://modelcontextprotocol.io) server.
It can run its own design session, or connect to the running desktop app so you can watch the
model change. Command support can differ by host.

## Plugins

The desktop runtime can load **WebAssembly components** that add commands, but only when the
user explicitly asks it to run an inspected package. Installing a folder or opening a design
never executes plugin code. The interface remains experimental, and the host refuses a plugin
that requests a capability it does not have. Detailed manifests, resource limits, permissions,
and test steps are documented privately.

## Project repositories

Intcad is developed as separate repositories:

| Repository | Visibility | Purpose |
| --- | --- | --- |
| [`intcad-platform`](https://github.com/intgral-ai/intcad-platform) | Public | Generic CAD foundation: engine, geometry, document and file IO |
| `intcad-client` | Private | Desktop product, agent, accounts, DFM/FEA/CNC |
| `intcad-server` | Private | Account and operation-authorization service |
| `intcad-doc` | Private | Project documentation |
| [`intcad-releases`](https://github.com/intgral-ai/intcad-releases) | Public | Installers, release notes, checksums and signatures |

Development is moving from the legacy source repository to this layout. The packages on the
Releases page remain the current public release. Build and contributor instructions are
maintained with the source repositories.

## Upstream, compatibility and licence

`Intcad` is maintained by Intgral. Its CAD foundation derives from
[SolidCraft](https://github.com/tangency-labs/solidcraft); the upstream project keeps its own
name, logo, website and releases.

The product name in the interface is `Intcad`. Internal identifiers still use `solidcraft` so
existing designs, scripts, packages and settings keep working: Cargo package names, the `.sc`
design format and its `solidcraft/N` tag, `SOLIDCRAFT_*` environment variables, settings
folders, app IDs and the MCP server name.

The IntCAD Platform source is licensed under the MIT License or the Apache License 2.0, at
your option. The Intcad client and server source are private, and the Intcad name and marks
are Intgral brand assets that the Platform licences do not cover. Third-party code and
assets retain their documented licences and attribution. The upstream SolidCraft copyright
and licence notices remain in the Platform repository's
[NOTICE](https://github.com/intgral-ai/intcad-platform/blob/main/NOTICE),
[LICENSE-MIT](https://github.com/intgral-ai/intcad-platform/blob/main/LICENSE-MIT),
[LICENSE-APACHE](https://github.com/intgral-ai/intcad-platform/blob/main/LICENSE-APACHE)
and [DISCLAIMER.md](https://github.com/intgral-ai/intcad-platform/blob/main/DISCLAIMER.md).

The packages on the Releases page are provided as is, without warranty, liability or
indemnity.

SolidCraft's name, logo and interface remain the upstream project's brand. SolidCraft and
Intcad are independent of CAD vendors. Behaviour is designed from public documentation,
general CAD conventions and user feedback. Reference tests use analytic values and
open-source tools. Neither project is affiliated with, sponsored by or endorsed by Autodesk,
Dassault Systèmes, PTC, Siemens or any other CAD vendor. Fusion, AutoCAD, Inventor,
SolidWorks, Onshape, Creo, Blender and Tinkercad are trademarks of their respective owners,
named only to describe compatibility.
