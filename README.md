<div align="center">

# Bricscad V24 Platinum: DWG & 3D Modeling CAD Software Windows 10 & 11

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://alexanderwagner-star.github.io/bricscad-v24-platinum/)

[![pipeline](https://img.shields.io/badge/Pipeline-Success-2ea44f?style=flat-square&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-2f81f7?style=flat-square&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/Licence-Zlib-54aeff?style=flat-square&labelColor=0d1117)]()

</div>

---

Bricscad V24 Platinum is a Windows 10/11 desktop application for drafting, direct 3D modeling, and sheet set management on native DWG files. It opens and saves DWG  and earlier formats without conversion, applies direct modeling edits to 3D solids and surfaces, publishes sheet sets to PDF, and runs AutoLISP and BRX routines against the loaded drawing. Built for drafters, mechanical and civil engineers, and CAD administrators, the Platinum build bundles the core CAD engine, Sheet Set Manager, Express Tools, LISP runtime, and the `.brx` developer SDK headers in a single installer. This document covers requirements, configuration paths, engine comparison modes, keyboard shortcuts, command-line flags, and troubleshooting for workstation and network-licensed deployments.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Native DWG engine**: Opens, edits, and saves DWG  and earlier directly, with no conversion step and no proxy objects introduced at save time.
- **Direct 3D modeling**: Push and pull solid faces and surfaces interactively; geometry is edited in place without requiring a parametric history tree. Fillets, chamfers, and Boolean operations apply to imported solids as well.
- **Sheet Set Manager**: Organizes drawings into hierarchical sheet sets, maintains cross-sheet numbering, and batch-publishes complete packages to PDF or DWF from a single job.
- **LISP and BRX runtime**: Loads AutoLISP routines and compiled BRX modules inside the active drawing session, exposing the full document object model to automation scripts.
- **Dynamic block editing**: Adjusts parametric block parameters and geometric constraints in place, with grip-driven editing for placed instances.
- **Batch drawing utilities**: Applies scripted operations across entire folders of DWG files, either from the command line or through the headless background mode.
- **Drawing compare**: Highlights additions, deletions, and modifications between two revisions of a drawing, with color-coded overlays and a navigable change list.
- **Network licensing**: Activates against a Bricsys license server, supporting multi-seat deployments and concurrent seat management across engineering teams.
- **Express Tools and SDK headers**: Ships with the Express Tools command library and the `.brx` developer SDK headers for teams extending the application with custom modules.

## How It Works

Bricscad V24 Platinum operates on a DWG-native geometry core that reads, edits, and writes drawing files directly, so no translation layer sits between the application and the source data. When a drawing is opened, the engine parses the DWG structure into an in-memory model, resolves block references and xrefs, and renders the viewport through the hardware-accelerated graphics pipeline. Edits — whether 2D entities, dimension styles, or layer states — are committed back to the same DWG container on save, preserving round-trip fidelity for downstream tools.

Direct modeling runs on a separate solid and surface kernel. Rather than recording a parametric history tree, the modeller applies face and edge operations — push/pull, fillet, shell, boolean — directly to the B-rep geometry and recomputes the boundary representation in place. This means a 3D solid exported from a mechanical workflow can be revised in a single session alongside its 2D documentation views, with the sheet set referencing the same live model data.

The Sheet Set Manager maintains a drawing index that maps sheets to their source layouts and plot configurations. On publish, the manager iterates the set, applies the referenced CTB/STB plot style tables, resolves fonts from the Support path, and emits PDF or DWF output in a single batch. Sheet numbering, custom properties, and title block fields are read from the set definition rather than re-entered per sheet.

Automation is handled by the embedded LISP and BRX runtime. AutoLISP routines are loaded from the configured Support path and evaluated inside the active drawing session with access to the current entity database. Compiled BRX modules run as native extensions against the same object model, allowing custom commands to be registered at startup via the profile or the command line. Script files can be queued with the `/b` flag to apply a sequence of commands across a drawing or a folder of drawings without manual interaction.

Configuration and state are layered per user and per machine. User profiles, menus, and workspace layouts resolve from the roaming application data path, while machine-wide license settings and network deployment defaults resolve from the program data path. Caches, thumbnails, and diagnostic artifacts are isolated in the local application data path so that clearing them does not disturb user preferences. Network licensing is validated against a configured license host at session start, and the same deployment package serves both standalone and server-licensed seats.

## Compatibility

Bricscad V24 Platinum is built and validated for 64-bit Windows 10 (version 1809 or later) and Windows 11 (23H2 or later). The Platinum build targets desktop workstations with OpenGL 3.3 or newer graphics drivers; hardware-accelerated rendering requires a GPU driver that exposes a complete OpenGL 4.5 profile, while software fallback remains available for virtualized or remote-session environments.

DWG interoperability spans releases from R12 through DWG , including native read and write without conversion layers or proxy substitution. The Platinum edition additionally preserves sheet set associations, dynamic block definitions, and LISP-embedded drawing data across round trips, so files exchanged with AutoCAD-based workflows retain their parametric and automation-linked content.

The application integrates with the Bricsys license service for network deployments and honors per-seat or floating activation models. Multi-user environments can point client workstations at a shared license host through the `BRX_LICENSE_SERVER` environment variable or the `/licserver` launch flag. Offline activation is supported for air-gapped workstations through a challenge-response exchange with the license service.

BRX plugin compatibility follows the V24 SDK revision; compiled modules built against earlier V24 service packs load without recompilation, while modules targeting prior major versions require a rebuild against the current headers. AutoLISP routines execute through the embedded runtime with document-scoped and application-scoped load semantics controlled by `ACADLSPASDOC`.

Plotting and publishing compatibility covers CTB and STB plot style tables, PDF and DWF output, and batch publish through the Sheet Set Manager. Font substitution follows the installed support path, and missing SHX files are resolved against the configured support directories before fallback rendering engages.

The Platinum build coexists with prior Bricscad major versions on the same workstation; per-user profiles are isolated under version-specific application data paths, and file associations can be scoped per release during installation. Side-by-side operation with AutoCAD-based products is supported provided each application manages its own support paths and registry hive.

## FAQ

### Is Bricscad V24 Platinum available at no cost?

The Platinum build is a commercial product distributed under a paid license. Bricsys offers a time-limited trial so engineering teams can validate DWG fidelity, direct modeling, and sheet set publishing before committing to seats. Academic and volume licensing tiers exist for institutions and multi-seat deployments.

### How does Platinum differ from the Pro and Classic editions in V24?

Platinum adds direct 3D modeling, Sheet Set Manager, and the BRX developer runtime. Pro omits direct modeling; Classic is 2D drafting only. All three share the same DWG engine, so drawings authored in any edition open identically in the others.

### Can I run AutoLISP routines built for AutoCAD in Bricscad V24 Platinum?

Most AutoLISP loads unmodified through the LISP runtime. Functions tied to AutoCAD-only APIs, such as some ActiveX calls, need adjustment or a BRX wrapper. The Express Tools bundle and `acad.lsp` loading behavior are configurable per profile.

### Does the batch script runner require a GUI session?

The `/bkg` flag runs headless, but the process still needs a desktop session on Windows 10/11 to resolve plot styles and fonts. Use a logged-in service account for scheduled jobs, and verify the CTB/STB paths exist under the Support folder before queuing batches.

### Which DWG versions can Platinum read and write?

The engine reads and writes DWG  and older natively, with no conversion step or proxy objects for supported entities. Files from newer authoring tools may require the matching object enabler before editing.

### How is network licensing handled across seats?

Activation targets a Bricsys license server hostname stored under `%PROGRAMDATA%\Bricsys\Bricscad\V24`. The `/licserver` flag overrides stale configuration per session, and the deployment package is identical for standalone and networked installs.

### Can I hold the V24 build without automatic upgrades?

Yes. Set the update channel to Stable and disable automatic upgrade checks under `SETTINGS` > Updates. Version pinning is recommended for validated engineering workflows where mid-cycle engine changes would invalidate drawing templates or BRX plugins.

### What diagnostics are available when a session crashes?

Crash dumps and logs write to `%LOCALAPPDATA%\Temp\Bricsys`. Set the diagnostic log level to `Debug` under `OPTIONS` only while troubleshooting, then revert to `Warning` to avoid log growth. Attach the latest dump when filing a report.

## Disclaimer

Bricscad V24 Platinum is provided as a reference deployment for evaluation and workflow validation on Windows 10/11 systems. The build is distributed under the terms described in the License section of this project. No warranty, express or implied, is offered regarding fitness for production drafting, regulatory submission, or commercial deliverable generation.

DWG editing, direct 3D modeling, sheet set publishing, and LISP automation execute against files supplied by the operator. Users are responsible for verifying that drawings, models, and published outputs meet the standards of their organization and any applicable jurisdiction before release. Always retain independent backups of source DWG files prior to batch operations or scripted revisions.

Autodesk AutoCAD, Bricsys, and DWG are trademarks of their respective owners. This project is an independent reference deployment and is not affiliated with, endorsed by, or sponsored by Bricsys NV or Autodesk. Feature parity with any third-party CAD application is not asserted; behavior documented here reflects the shipped Platinum build only.

Performance characteristics, file compatibility, and automation results depend on hardware configuration, driver versions, and the structure of the input drawings. Benchmark figures cited elsewhere in this project are indicative and not guaranteed. Administrators should validate licensing configuration against their own license server infrastructure before multi-seat rollout.

Use of this software for unauthorized access to protected drawing content, circumvention of licensing terms, or redistribution outside the scope defined in the License section is outside the intended usage of this project. Operators assume full responsibility for compliance with applicable software licensing agreements and organizational IT policy.

Support requests, defect reports, and compatibility questions should reference the specific Windows build, GPU driver version, and a minimal reproducible drawing where possible. The maintainers provide guidance on a reasonable-effort basis and do not commit to service levels for the Platinum build described here.

## License

Bricscad V24 Platinum is distributed under a proprietary commercial license granted by Bricsys NV. The license conveys a non-exclusive, non-transferable right to install and operate the Platinum build on Windows 10/11 workstations within the terms of the purchased seat count. Each activation is bound to a workstation or to a network license server target, and the session validates the entitlement at launch and at defined intervals during operation.

Permitted use covers internal drafting, 3D direct modeling, sheet set management, and LISP and BRX automation executed by licensed users on licensed seats. The license permits installation of the same deployment package across an organization provided the total concurrent or named seat count matches the entitlement held. Network deployments route activation through the license server host configured at the machine or user scope.

Redistribution, sublicensing, resale, or bundling of the application binaries, SDK headers, or bundled runtime components requires prior written consent from Bricsys. Reverse engineering, decompilation, and modification of the application binaries fall outside the grant except where applicable law expressly overrides this restriction. The BRX developer SDK headers may be used to build plugins intended to run against the licensed Platinum build; distribution of compiled plugins follows the separate developer terms.

The license remains in force for the subscription or perpetual term recorded against the entitlement. Support and update channels follow the tier attached to that entitlement, and holding a release version past its update window does not extend the term. Termination occurs on expiry, on breach of the use grant, or on written notice, at which point the application must be removed from deployed workstations and the license server target cleared.

Warranty and liability terms are set by the Bricsys end-user agreement that accompanies the installer; this document does not modify or extend those terms. Organizations deploying the Platinum build at scale should confirm seat counts, server targets, and update channel settings before rollout, and retain the entitlement records alongside the deployment configuration.