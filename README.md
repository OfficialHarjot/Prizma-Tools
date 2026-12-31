<p align="center">
  <img src="assets/prizma-logo.svg" alt="Prizma Tools logo" width="112" />
</p>

<h1 align="center">Prizma Tools</h1>

<p align="center"><strong>Your Rig. Your Creativity. Your Rules.</strong></p>
<p align="center">A modern, viewport-native animation picker for Autodesk Maya.</p>

<p align="center">
  <strong>0.1.0 Beta</strong> &nbsp;·&nbsp; Maya 2027 &nbsp;·&nbsp; Windows x64
</p>
<p align="center">
  <a href="https://github.com/OfficialHarjot/Prizma-Tools/archive/refs/heads/main.zip"><strong>Download ZIP</strong></a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#usage">Usage</a> &nbsp;·&nbsp;
  <a href="https://github.com/OfficialHarjot/Prizma-Tools/issues">Report an issue</a> &nbsp;·&nbsp;
  <a href="https://harjotsinghproductions.com/">Website</a>
</p>

---

## Overview

Prizma Tools brings customizable rig-control selection directly into the Maya viewport. Designed for character animators, riggers, and technical artists, it combines an aurora-inspired radial menu, a flexible pickable editor, and a visual preset gallery in one cohesive workflow.

Rather than adapting your workflow to a fixed picker layout, create custom shapes, connect them to your rig controls, and arrange them where they make sense for your animation process.

## Features

| Tool | Functionality |
| --- | --- |
| **Viewport pickables** | Create and interact with custom-shaped rig controls directly in the viewport. Arrange pickables freely, rename them, and link them to your chosen scene controls. |
| **Radial menu** | Quickly switch between Add/Remove Pickables, Edit Pickables, and Presets using an animated aurora-inspired wheel. |
| **Shape editing** | Build custom polygons by editing vertices and edges; customize shape, color, size, opacity, rotation, and placement. |
| **Edit mode** | Edit individual or multiple pickables, apply shared properties, and use Undo, Cancel, or Finish to manage your edits. |
| **Preset gallery** | Save, rename, update, and delete layouts with visual previews. Drag and drop presets into the viewport and position them before confirming. |
| **Flexible shortcuts** | Choose your preferred keyboard shortcut; receive a warning when it conflicts with an existing Maya assignment. |
| **Visibility toggle** | Show or hide pickables without affecting the rig controls they are linked to. |
| **Maya integration** | Automatically creates the Prizma shelf, with contextual animated guidance for the main tools. |

## Compatibility

| Requirement | Details |
| --- | --- |
| Prizma Tools | 0.1.0 Beta |
| Autodesk Maya | Maya 2027 (tested on 2027.1) |
| Operating system | Windows 64-bit |
| Installation | Drag-and-drop Python installer |
| Additional dependencies | No separate Python installation, pip packages, Maya SDK, compiler, or external application required for normal plugin use. |

A working installation of Autodesk Maya is required. Other Maya versions and operating systems have not been verified for this beta.

## Installation

1. [Download the repository as a ZIP](https://github.com/OfficialHarjot/Prizma-Tools/archive/refs/heads/main.zip) and extract it to a folder.
2. Open Autodesk Maya 2027.
3. Drag **Prizma Tools Installer.py** from the extracted folder into the Maya viewport.
4. Select **Install / Update** in the Prizma setup window and wait for it to complete.
5. Open the automatically created **Prizma** shelf to access the tools.

See [START HERE.txt](START%20HERE.txt) for the included setup and usage notes. To remove the plugin, drag **Prizma Tools Uninstaller.py** into Maya and follow the prompts.

## Usage

| Shelf tool | Getting started |
| --- | --- |
| **Add/Remove Pickables** | Choose a shape, place it in the viewport, and associate it with a scene control. Add, rename, or remove pickables as needed. |
| **Edit Pickables** | Select one or more pickables. Adjust their appearance, geometry, and position; use Finish to save or Cancel to discard changes. |
| **Preset Gallery** | Save your layout as a previewable preset. Drag an existing preset into the viewport, position it, then confirm placement. |
| **Shortcut** | Assign your own radial menu shortcut. Review any conflict warning before replacing an existing assignment. |
| **About Prizma** | View version information, preferences, support options, and project credits. |

Use the viewport visibility control when you want to focus on animation without the pickables visible. Re-enable it whenever you need the picker again.

## Repository structure

| File or directory | Purpose |
| --- | --- |
| [Prizma Tools Installer.py](Prizma%20Tools%20Installer.py) | Self-contained drag-and-drop installer and updater. |
| [Prizma Tools Uninstaller.py](Prizma%20Tools%20Uninstaller.py) | Removes the installed Prizma Tools plugin. |
| [START HERE.txt](START%20HERE.txt) | Setup information included with the distribution. |
| [LICENSE.txt](LICENSE.txt) | Applicable licensing information and third-party notices. |
| [assets/](assets/) | Official Prizma project branding. |

## Beta status and support

Prizma Tools is currently in beta. Feedback from real animation and rigging workflows will help guide its development. Dense scenes and certain viewport display configurations may behave differently across hardware; please test important production scenes using a saved copy first.

For bugs or feature requests, use the [GitHub Issues](https://github.com/OfficialHarjot/Prizma-Tools/issues) page or the in-plugin **Report a Problem** option. When reporting an issue, include your Prizma version, Maya version, operating system, steps to reproduce, and expected versus actual behavior. Share only screenshots or scene files you are permitted to disclose.

## Credits

**Created by Harjot Singh**  
Harjot Singh Productions

[Official Website](https://harjotsinghproductions.com/) · [LinkedIn](https://www.linkedin.com/in/officialharjotsingh/) · [ArtStation](https://www.artstation.com/officialharjotsingh)

## License and notices

Refer to the included [LICENSE.txt](LICENSE.txt) for applicable licensing information and third-party notices.

---

<p align="center"><strong>Prizma Tools</strong> — Rethinking how animators interact with their rigs.</p>
