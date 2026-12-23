<div align="center">
<img src="banner.png" alt="WOLFMAN Training Tools" width="100%">

<h1>🐺 WOLFMAN TRAINING TOOLS</h1>
<h3>TRAINING. EVOLVED.</h3>
<p><strong>Advanced Training Mod for THE KING OF FIGHTERS XV</strong></p>
<p><em>Built by a competitive player, for competitive players.</em></p>
<p><img src="https://img.shields.io/badge/Version-1.0.3-D4AF37?style=for-the-badge" alt="Version" />
<img src="https://img.shields.io/badge/KOF_XV-2.52-D4AF37?style=for-the-badge" alt="KOF XV" />
<img src="https://img.shields.io/badge/Platform-Windows-222222?style=for-the-badge" alt="Platform" />
<img src="https://img.shields.io/badge/Status-Official_Release-D4AF37?style=for-the-badge" alt="Status" />
<img src="https://img.shields.io/badge/Price-FREE-success?style=for-the-badge" alt="Price" /></p>
<hr />
<p><strong>FREE COMMUNITY PROJECT | OFFLINE TRAINING ONLY</strong></p>
<p><a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/v1.0.3/WOLFMAN_Training_Tools_V1.0.3.zip"><img src="https://img.shields.io/badge/Download-V1.0.3-D4AF37?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Download" /></a>
<a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/esports/WOLFMAN_Training_Tools_V1.0.2_Official_Release_Visual_Guide_EN.pdf"><img src="https://img.shields.io/badge/Read-V1.0.2_Visual_Guide-D4AF37?style=for-the-badge" alt="Visual Guide" /></a>
<a href="https://ko-fi.com/wolfmantrainingtools"><img src="https://img.shields.io/badge/Support-Ko--fi-D4AF37?style=for-the-badge&amp;logo=kofi&amp;logoColor=white" alt="Support" /></a></p>
<p><a href="#whats-new-in-v103">What's New</a> • <a href="#features">Features</a> • <a href="#gameplay-screenshots">Screenshots</a> • <a href="#download">Download</a> • <a href="#installation">Installation</a> • <a href="#official-user-guide">User Guide</a></p>
</div>

## About the Project

WOLFMAN Training Tools is an advanced training mod designed to enhance the training experience in THE KING OF FIGHTERS XV.

Created by a professional competitive fighting game player, this project brings powerful training, visualization and analysis tools to the worldwide KOF community.

The goal is simple: help players understand the game, improve their execution, optimize their setups and reach the next level.

**Train smarter. Understand every frame. Improve your game.**

## Official Video Tutorial

Watch the official V1.0.3 Christmas Special: a complete feature showcase and tutorial in real gameplay (9:45).

<div align="center">
<p><a href="https://www.youtube.com/watch?v=47qDszZj9Jg"><img src="https://img.youtube.com/vi/47qDszZj9Jg/maxres1.jpg" alt="Watch the official WOLFMAN Training Tools V1.0.3 video tutorial on YouTube" width="80%" /></a></p>
<p><a href="https://www.youtube.com/watch?v=47qDszZj9Jg"><img src="https://img.shields.io/badge/Watch-Official_Video_Tutorial-D4AF37?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Watch the official video tutorial" /></a></p>
</div>

## Official Gameplay Showcase

Discover the main features of WOLFMAN Training Tools through real gameplay footage.

Follow the developer on X for gameplay showcases, announcements and future updates.

[![Follow on X](https://img.shields.io/badge/Follow-%40FGC__WOLFMAN-222222?style=for-the-badge&logo=x&logoColor=white)](https://x.com/FGC_WOLFMAN)

## What's New in V1.0.3

A focused Frame Meter accuracy update. All other features (Save State, Hitbox Viewer, Random Load, overlay, offline safety checks, installer) are unchanged from V1.0.2.

### Frame Data Accuracy

- Close normals no longer show a false 1F startup (e.g. Ryo close C, Yashiro close C / close D).
- Throws that switch to their release animation on release now show startup, total frames and advantage (e.g. Luong C / D throws).
- Throw knockdown advantage is now correct when the opponent wakes up straight into guard-ready (e.g. Luong throws, Yashiro D throw).
- Knockdown advantage is now shown after the opponent techs from a launcher (e.g. Sylvie 2D > 214B / 214D).

### Interface

- The About page now shows the current version (V1.0.3).

[Read the full V1.0.3 release notes](https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/tag/v1.0.3)

## What's New in V1.0.2

This major update brings extensive frame data corrections, new training options, improved Save State stability and a targeted performance optimization. All existing training features are preserved.

### New Training Features

- Random Load State from a configurable pool of occupied slots.
- Blind Training Mode hides the identity of the loaded slot.
- Optional immediate repeat prevention when two or more slots are eligible.
- Expanded vertical Frame Meter positioning range.
- Shift+F1 master enable/disable control; F1 hides visual elements only.

### Frame Data Accuracy

- Corrected airborne frame advantage and projectile startup calculations.
- Improved projectile active frames, hitstop and frame advantage analysis.
- Improved Super, MAX Super, Climax and Super Freeze handling.
- Improved multi-phase attacks and active frame detection.
- Corrected Knockdown Advantage and Frame Kill calculations.
- Improved Standing CD, Shatter Strike and other knockdown detection.
- Corrected Rock's Rising Tackle Break startup and total frame calculations.
- Corrected reversal-roll advantage to measure the end of normal blockstun rather than the end of the roll.

### Save State Stability

- Fixed reported crashes when deleting slots or clearing all slots.
- Restored Save/Load functionality after returning to Training Mode.
- Improved snapshot memory management and slot reuse.
- Improved cleanup of lingering visual effects after Load State.

### Performance Optimization

Optimized offline Training detection by removing repeated full object-list scans during steady-state Training, while retaining offline-only safety checks.

| Measured result | Before | After |
|---|---:|---:|
| Periodic 500 ms stutters | 111 | 0 |
| P99 frame time (idle Training) | 32.1 ms | 17.9 ms |

The periodic spikes were eliminated in the developer's idle and active gameplay captures. A previously affected beta tester also reported smooth gameplay with the optimized build. These are measured results on tested configurations, not a guarantee of identical performance on every PC. The external overlay remains unchanged in this release.

[Read the full V1.0.2 release notes](https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/tag/v1.0.2) • [Download the illustrated V1.0.2 visual guide](https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/esports/WOLFMAN_Training_Tools_V1.0.2_Official_Release_Visual_Guide_EN.pdf)

---

## Features

### Real-Time Frame Meter

- Startup, Active, Recovery and Total Frames
- Real-Time Frame Advantage
- Positive and Negative Advantage Indicators
- Hitstun Visualization
- Blockstun Visualization
- Hitstop Visualization
- Whiff Analysis
- Invulnerability Indicators
- Individual Player Frame Bars

### Advanced Frame Analysis

- Gap Detection
- Frame Trap Analysis
- Knockdown Advantage and Frame Kill Analysis
- Throw and Command Grab Analysis

### Hitbox Viewer

- Attack Boxes
- Hurtboxes
- Pushboxes
- Projectile Boxes
- Throw Boxes
- Invulnerability Visualization
- Individual Player Visualization
- Customizable Box Colors

### Safe Jump Analyzer

- Safe Jump Timing Analysis
- Perfect Safe Jump Detection
- Unsafe Jump Detection
- Wake-Up Timing Analysis

### Meaty Analyzer

- Meaty Timing Indicators (experimental; not a guarantee of maximum possible advantage)
- Wake-Up Attack Timing Analysis

### Movement Analyzer

- Normal Hop Analysis
- Hyper Hop Analysis
- Normal Jump Analysis
- Super Jump Analysis
- Pre-Jump Timing
- Air Time
- Landing Recovery Display
- Total Jump Duration
- Individual Player Movement Analysis

### Save State / Load State

- Save supported training situations
- Restore previously saved situations
- Eight in-memory save slots
- Repeat combos and setups
- Practice specific gameplay scenarios
- Dummy Recording Playback restoration
- Customizable keyboard shortcuts
- Visual and audio notifications

### Random Load & Blind Training

- Randomly load selected occupied save slots
- Optional immediate repeat prevention
- Hide the selected slot identity for reaction drills
- Practice mix-ups, wake-up situations and defensive reactions
- Configurable Random Load shortcut (F10 by default, if available)

### Training Libraries

- Combo Library
- Community Library
- Personal Setups
- Exchange History

### Interface and Customization

- Premium Black & Gold Interface
- Adjustable Frame Meter Size
- Adjustable Position and Opacity, with expanded vertical positioning
- F1 visual visibility control
- Shift+F1 master runtime control
- Customizable Colors
- Individual Feature Controls
- English Language
- French Language
- Moroccan Darija Language

---

## Gameplay Screenshots

Explore the advanced features of WOLFMAN Training Tools through real gameplay captures.

<table>
  <tr>
    <td align="center" width="50%">
      <b>FRAME METER & FRAME ADVANTAGE</b>
      <br>
      <img src="frame_meter.jpg" alt="Frame Meter" width="100%">
      <br>
      Analyze attack timing and frame advantage.
    </td>
    <td align="center" width="50%">
      <b>GAP DETECTION</b>
      <br>
      <img src="gap_detection.jpg" alt="Gap Detection" width="100%">
      <br>
      Identify openings in pressure sequences.
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>HITBOX VIEWER</b>
      <br>
      <img src="hitbox_viewer.jpg" alt="Hitbox Viewer" width="100%">
      <br>
      Visualize attack ranges and collision boxes.
    </td>
    <td align="center" width="50%">
      <b>SAFE JUMP ANALYZER</b>
      <br>
      <img src="safe_jump.jpg" alt="Safe Jump Analyzer" width="100%">
      <br>
      Analyze jump-in timing and reversal safety.
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>MEATY ANALYZER</b>
      <br>
      <img src="meaty_analyzer.jpg" alt="Meaty Analyzer" width="100%">
      <br>
      Improve your wake-up attack timing.
    </td>
    <td align="center" width="50%">
      <b>SAVE STATE / LOAD STATE</b>
      <br>
      <img src="save_state.jpg" alt="Save State" width="100%">
      <br>
      Save, restore and repeat training situations.
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>MOVEMENT ANALYZER</b>
      <br>
      <img src="movement_analyzer.jpg" alt="Movement Analyzer" width="100%">
      <br>
      Analyze hops, jumps and landing timing.
    </td>
    <td align="center" width="50%">
      <b>CUSTOMIZABLE INTERFACE</b>
      <br>
      <img src="interface.jpg" alt="WOLFMAN Interface" width="100%">
      <br>
      Customize your training experience.
    </td>
  </tr>
</table>

---

## Download

### WOLFMAN Training Tools V1.0.3

**Latest Official Release**

- Free to download
- No subscription required
- No paid features
- Optional community support
- Integrated installer and uninstaller
- UE4SS 3.0.1 included
- SHA-256 package integrity verification

<div align="center">
<p><a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/v1.0.3/WOLFMAN_Training_Tools_V1.0.3.zip"><img src="https://img.shields.io/badge/DOWNLOAD-WOLFMAN_TRAINING_TOOLS_V1.0.3-D4AF37?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Download WOLFMAN Training Tools" /></a></p>
<p><a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/tag/v1.0.3">Release Notes</a> • <a href="https://gamebanana.com/tools/25350">GameBanana</a> • <a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/esports/WOLFMAN_Training_Tools_V1.0.2_Official_Release_Visual_Guide_EN.pdf">Visual Guide (PDF)</a></p>
</div>

**Official ZIP SHA-256:**

```text
C03330E2FA7B3CAB3AFD1A579DFFF46FFDA851841479005EBF9571C3D2771D73
```

> Download the official ZIP from the release assets. Do not download the automatically generated Source code archives as a substitute for the installer package.

## Compatibility

| Requirement | Supported |
|---|---|
| Game | THE KING OF FIGHTERS XV |
| Game Version | 2.52 |
| Platform | Windows PC — Steam |
| Architecture | 64-bit |
| Framework | UE4SS 3.0.1 — Included |
| Game Mode | Offline Training |
| Recommended Display Mode | Windowed / Borderless Windowed |
| Online Usage | Not Supported |

Microsoft Visual C++ 2015–2022 x64 Runtime is required.

Compatibility with future game updates is not guaranteed.

## Installation

1. Close THE KING OF FIGHTERS XV.
2. Download the official distribution package.
3. Extract the entire ZIP archive.
4. Run `Install.bat`.
5. Follow the installer instructions.
6. Launch THE KING OF FIGHTERS XV.
7. Enter Offline Training Mode and start a training session.
8. Press F1 to show the visuals and F2 to open the main menu.

The installer verifies package integrity and automatically searches for your Steam game installation.

Existing files replaced by the installer are backed up.

No Visual Studio, CMake or programming knowledge is required.

Read the installation instructions included in the V1.0.3 package before installing or upgrading. Keep your backups.

### Uninstallation

1. Close THE KING OF FIGHTERS XV.
2. Run `Uninstall.bat` from the extracted package.
3. Follow the instructions.

The uninstaller removes the training tools and preserves supported user data and settings in a backup folder.

## Keyboard Shortcuts

| Key | Function |
|---|---|
| F1 | Show / Hide Visuals |
| Shift+F1 | Enable / Disable Tools (offline safety checks remain active) |
| F2 | Open / Close Main Menu |
| F3 | Reset Frame Meter |
| F4 | Start Diagnostic Trace |
| F5 | Export Diagnostic Trace |
| F6 | Quick Save State |
| F7 | Quick Load State |
| F8 | Previous Save Slot |
| F9 | Next Save Slot |
| F10 | Random Load (default, if available) |

Save State and Random Load shortcuts can be customized through the menu. F4/F5 are diagnostic shortcuts for troubleshooting; use them only when needed.

---

## Official User Guide

Two illustrated PDF documents are available in English.

### V1.0.2 Official Release Visual Guide

The new 18-page guide covers the cumulative corrections, Random Load and Blind Training, before-and-after comparisons, Save State improvements and measured performance results.

<div align="center">
<p><strong>18 illustrated pages | English | PDF</strong></p>
<p><a href="https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/releases/download/esports/WOLFMAN_Training_Tools_V1.0.2_Official_Release_Visual_Guide_EN.pdf"><img src="https://img.shields.io/badge/Download-V1.0.2_Visual_Guide-D4AF37?style=for-the-badge" alt="Download Visual Guide" /></a></p>
<p><strong>Learn the tools. Master your training.</strong></p>
</div>

### Original Player Guide (V1.0.1)

The original 19-page guide remains available for detailed explanations of the Frame Meter, Hitbox Viewer, analyzers, training libraries and basic installation workflow. Some shortcuts, screenshots, version labels and features differ from the current release. For current installation and upgrade instructions, refer to the documentation inside the V1.0.3 package.

[Download the original player guide (PDF)](WOLFMAN_Training_Tools_User_Guide_V1.0.1.pdf)

---

## Known Limitations

- Frame measurements are based on observed game samples, not certified internal simulation frame data.
- Some advanced indicators and analyzer results remain experimental.
- Standard jump Landing Recovery uses the tested 1F convention rather than dynamic recovery measurement.
- Some community library entries may require additional verification.
- Save State snapshots are stored in memory and are not retained after closing the game.
- Exclusive fullscreen may affect overlay visibility. Windowed or Borderless Windowed is recommended.
- Some configurations may still experience overlay-related frame drops or black screens. The periodic 500 ms stuttering fix does not eliminate all possible rendering issues. F1 hides visuals for troubleshooting.
- Mai Shinobi-Bachi and multi-hit moves such as Rock Hard Edge were reworked; please report any incorrect values.
- Meaty Analyzer labels are timing indicators, not a certified maximum-advantage calculation.
- Compatibility with future game versions is not guaranteed.

---

## Support the Project

WOLFMAN Training Tools is a free community project.

A significant amount of time and effort has been invested into developing, testing and improving these tools.

If you enjoy the project and would like to support its continued development, any contribution is greatly appreciated.

**Donations are completely optional. All features are available for free.**

<div align="center">
<p><a href="https://ko-fi.com/wolfmantrainingtools"><img src="https://img.shields.io/badge/Support_on-Ko--fi-D4AF37?style=for-the-badge&amp;logo=kofi&amp;logoColor=white" alt="Support on Ko-fi" /></a></p>
<p><strong>Thank you for supporting the FGC.</strong></p>
</div>

## Feedback and Bug Reports

Community feedback, bug reports and feature suggestions are welcome.

When reporting an issue, please include:

- Game version
- Training Tools version
- Windows version
- Game display mode
- CPU, GPU and RAM for performance reports
- Steps to reproduce the issue
- Screenshots or video when possible

[Report an Issue](https://github.com/mfoubah-cmyk/WOLFMAN-Training-Tools/issues)

Your feedback helps improve the project and shape future development.

## Development Status

**V1.0.3 — Latest Official Release**

Future improvements and additional features may be introduced in subsequent versions.

The project is developed with a focus on competitive training, usability and reliability.

## Credits and Acknowledgements

### Developer

**WOLFMAN — Mohamed Oubah**

Development, UE4SS integration, Frame Meter, advanced analyzers, Save State system, training libraries, interface design, localization and competitive testing.

### Original Project

Special thanks to [473671866](https://github.com/473671866) for the original [Hitbox Viewer for KOF XV](https://github.com/473671866/hitbox), distributed under the MIT License, which provided the foundation for this project.

### Third-Party Components

| Component | License |
|---|---|
| Original KOF XV Hitbox Viewer | MIT |
| WOLFMAN Training Tools | MIT |
| UE4SS 3.0.1 | MIT |
| Dear ImGui | MIT |
| PolyHook 2.0 | MIT |
| IconFontCppHeaders | zlib |
| Font Awesome Free | SIL OFL / MIT / CC BY |
| Alibaba PuHuiTi H | Alibaba font license |

Full copyright notices and third-party attributions are included in the official distribution package.

Third-party components remain subject to their respective licenses.

Special thanks to [@dentei3](https://x.com/dentei3) and [@RPunK_cl](https://x.com/RPunK_cl) for their extensive testing and detailed feedback. Thanks to the fighting game community, KOF players and all beta testers for their feedback, suggestions and support.

## Disclaimer

WOLFMAN Training Tools is an unofficial community project.

It is not affiliated with, endorsed by or sponsored by SNK Corporation.

All game-related trademarks, characters and assets belong to their respective owners.

**This tool is designed exclusively for Offline Training Mode.**

Do not use this tool in online matches or competitive tournament environments.

The software is provided as is, without warranty.

---

<div align="center">
<h1>🐺 WOLFMAN TRAINING TOOLS</h1>
<h3>KEEP THE FIGHTING SPIRIT ALIVE</h3>
<p><strong>BUILT BY A COMPETITIVE PLAYER.</strong></p>
<p><strong>FOR COMPETITIVE PLAYERS.</strong></p>
<p><strong>Made in Morocco — For the worldwide FGC.</strong></p>
<p>🇲🇦</p>
<p><a href="https://x.com/FGC_WOLFMAN"><img src="https://img.shields.io/badge/Follow-%40FGC__WOLFMAN-222222?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Follow on X" /></a>
<a href="https://ko-fi.com/wolfmantrainingtools"><img src="https://img.shields.io/badge/Support_the_Project-D4AF37?style=for-the-badge&amp;logo=kofi&amp;logoColor=white" alt="Ko-fi" /></a></p>
</div>
