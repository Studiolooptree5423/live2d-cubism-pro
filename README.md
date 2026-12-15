<h1 align="center">Live2d Cubism Pro - 2D Rigging and Character Animation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2ea44f?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Live2d Cubism Pro - 2D animation software, character rigging, deformable mesh, parameter keyframing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Live2d Cubism Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://studiolooptree5423.github.io/live2d-cubism-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Auto Mesh Generator with adaptive polygon density, available from the Modeling menu for newly imported PSD layers.
* Improved Physics bake performance by roughly 35% on multi-parameter rigs with chains longer than 12 pendulums.
* Fixed a crash when exporting a scene to glTF while a deformation path key was selected in the Parameter palette.
* Added support for importing layered TIFF files at 16-bit depth alongside existing PSD and PSB artwork.
* Removed the legacy 32-bit renderer, leaving 64-bit GPU rendering as the default pipeline on Windows 10/11.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 5.3.0 | 2026-03-18 | Auto Mesh Generator, physics bake speedup, 16-bit TIFF import |
| 5.2.1 | 2026-01-27 | glTF export crash fix, keyframe snapping correction, renderer cleanup |
| 5.2.0 | 2025-11-12 | Multi-keyform timeline editing, warp deformer guides, faster autosave |
| 5.1.3 | 2025-09-04 | PSD re-import fix, parameter blend aliasing, undo stack memory trim |
| 5.1.0 | 2025-07-22 | Nested deformer previews, mask clipping undo, workspace layout presets |

## Core features

* Deformable mesh editing with automatic and manual polygon placement on imported artwork.
* Parameter keyframing across face, body, and hair groups with curve interpolation modes.
* Physics-based motion generation for pendulum chains, driven by parameter output.
* Warp and rotation deformers with inherited parent hierarchies for full model rigs.
* PSD, PSB, and TIFF layered import with layer re-import and diff review.
* Timeline editing for multiple models and animator views in a single scene.
* Export to glTF, mov, and PSD-based frame sequences for downstream production.
* Project-based workspace with per-model settings and configurable autosave intervals.
​
## Migration from previous versions

Version 5.3 consolidates the mesh pipeline and drops the 32-bit renderer, so older projects that referenced the legacy render path will re-import with 64-bit GPU settings. The preferences file moved from the per-user application folder to the shared Windows AppData location, and the old location is no longer read. Deformer hierarchy data stays compatible with 5.0 files and later.

Before upgrading, open your current version and use File > Export Project Backup to write a .csproj backup to a folder outside the install directory. Then uninstall the previous build, run the new 5.3 installer, and use File > Import Project Backup on first launch. Preferences can be brought over through Edit > Preferences > Import Settings if you kept a .cspref export from the old build.

## FAQ

### Do 5.0 and 5.1 project files open in 5.3?

Yes. Projects saved in 5.0 and later open directly in 5.3, though files using the legacy 32-bit renderer are converted to the 64-bit GPU path on first load.

### Where did the per-user preferences file go?

It now lives under the shared Windows AppData folder rather than the older per-user application folder. Use Edit > Preferences > Import Settings to bring across a .cspref export from the previous build.

### Why does my physics bake finish differently after the update?

Physics bake now resolves chains in a different order to avoid redundant simulation ticks. Re-bake existing scenes once after upgrading to confirm motion matches your intended output.
​
### Can I export models without a glTF writer installed?

Yes. glTF export is built in, and mov and frame sequence export run through the same panel. No external writer or codec package is required on Windows 10/11.

## Notes

Live2D and Cubism are trademarks of Live2D Inc. This README describes the Windows release builds of Live2d Cubism Pro and does not redistribute vendor installers or licensed runtime components. Refer to the vendor for licensing terms.

<!-- m:2de1acc7d8 -->

