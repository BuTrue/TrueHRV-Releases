<p align="center">
  <img src="assets/banner.svg" alt="TrueHRV — multi-domain physiology workbench" width="100%" />
</p>

<h1 align="center">TrueHRV</h1>

<p align="center">
  A local-first workbench for ECG · respiration · sleep · drinking analysis on Windows.
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TrueHRV-Releases/releases"><img alt="release" src="https://img.shields.io/github/v/release/BuTrue/TrueHRV-Releases?include_prereleases&label=release&color=22D3EE"></a>
  <a href="https://github.com/BuTrue/TrueHRV-Releases/releases"><img alt="downloads" src="https://img.shields.io/github/downloads/BuTrue/TrueHRV-Releases/total?color=34D399"></a>
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?logo=windows11&logoColor=white">
  <img alt="built with" src="https://img.shields.io/badge/built%20with-Tauri%202%20%C2%B7%20Rust%20%C2%B7%20React-24C8DB">
  <img alt="status" src="https://img.shields.io/badge/status-beta-FBBF24">
  <img alt="license" src="https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey">
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

> [!IMPORTANT]
> **Public builds are not published yet.** This repository is the official binary
> channel for TrueHRV. When the first signed installer is ready it will appear under
> [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases).
> Watch the repository (Watch → Releases only) to be notified.

---

## Why TrueHRV

Laboratory physiology data rarely lives in one format or one analysis tool. TrueHRV
puts the four domains of a typical experiment into a single window, so a session can
move from raw recording to annotated metrics and an Excel workbook without switching
applications or re-exporting files.

- **One workbench, four domains** — ECG/HRV, respiration, sleep, and drinking.
- **Local by design** — recordings, annotations, and results stay on your machine.
  There is no telemetry, no account, and no upload.
- **Real lab formats** — ADICHT (`.adicht`), EDF/BDF, TXT/MKT, and DB3 scoring files.
- **Reproducible outputs** — per-epoch metrics, transition matrices, bout statistics,
  and multi-sheet Excel exports that keep numbers as numbers.

## What it does

| Domain | Analysis highlights |
|---|---|
| **ECG / HRV** | R-peak detection with editable annotations, RR/HRV metrics (time, frequency, Poincaré), pNN at the configured threshold, rich metric tables, beat and RR exports |
| **Respiration** | Respiration and sniff event detection, behavior annotation with long-press labeling, spectrum window selection, per-label bout/gap statistics |
| **Sleep** | EDF/DB3 import, threshold or ONNX staging, manual scoring and label editing, hypnogram, transition matrix, bout durations, day/night and time-bin workbooks |
| **Lick / drinking** | Dual-bottle lick detection, per-bottle counts/durations/volumes, burst and meal microstructure, ILI distribution, preference index with confidence intervals, multi-channel batch analysis |

| Formats | |
|---|---|
| Recordings | `.adicht` (ADICHT), `.edf` / `.bdf`, `.txt` / `.mkt` |
| Scoring / annotations | DB3, same-name behavior `.xlsx`, companion annotation files |
| Projects | `.sl` project files (tabs, per-tab views, models, thresholds, unsaved annotations) |
| Exports | Excel workbooks (multi-sheet), CSV, JSON, vector waveform copy |

## Download & install

> Public builds are **not published yet**. The steps below describe the intended
> release layout.

1. Open [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases).
2. Download the latest `TrueHRV_<version>_x64-setup.exe` (installer) or
   `TrueHRV_<version>_portable.zip` (no-install build).
3. Verify the download against the attached `SHA256SUMS.txt`.
4. Run the installer. Windows SmartScreen may warn about a new publisher; the
   SHA-256 checksum is the authoritative integrity check.

**Requirements:** Windows 10 or 11 (x64), 8 GB RAM minimum (16 GB recommended for
24 h multi-channel recordings), a GPU is not required.

## Quick start

1. **Open a recording** — `File → Open recording…` (Ctrl+O). The analysis domain is
   suggested from the file type and metadata; you can switch domains at any time
   without losing the waveform view.
2. **Pick channels** — multi-channel files let you choose the analysis channel and
   the lane order.
3. **Run analysis** — one entry point per domain. Threshold and model changes are
   kept in the settings center and project file.
4. **Review and annotate** — every domain supports editable annotations; the results
   dock updates with the annotation.
5. **Export** — Excel workbook, CSV, or JSON from the results card, or copy the
   selected waveform as a vector for Illustrator/PowerPoint.
6. **Save a project** — `File → Save project…` (Ctrl+Shift+S) writes a `.sl` file with
   tabs, views, models, thresholds and unsaved annotations. Reopening restores the
   session; missing source files open as an offline project with a visible warning.

## Workbench layout

<p align="center">
  <img src="assets/workbench-schematic.svg" alt="TrueHRV workbench layout schematic" width="100%" />
</p>

<sub>Schematic of the window layout — not a screenshot. File tabs, domain sidebar,
multi-channel waveform with hypnogram, results dock, and status bar.</sub>

## Roadmap

| Status | Item |
|---|---|
| ✅ | Multi-domain analysis, annotation, project files, settings center |
| ✅ | Per-domain view memory, channel order and lane colors, settings search |
| 🔄 | Inference score cache with threshold-only recoloring (no re-inference) |
| 🔄 | Extended compatibility matrix (all EDF/BDF variants, DB3 variants, ADI records) |
| 🔄 | Internationalization (English UI in addition to Chinese) |
| 📋 | Startup splash and progress polish, signed installers, automatic updates |

Roadmap items are plans, not promises. The [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases)
page is the source of truth for what shipped.

## FAQ

<details>
<summary><b>Does TrueHRV upload my data?</b></summary>

No. All processing is local. There is no telemetry, no analytics, and no network
request carrying recording contents. The application works offline.
</details>

<details>
<summary><b>Why is there no source code in this repository?</b></summary>

This repository is the public binary channel only. The source is maintained in a
private repository. Bug reports and feature requests are welcome here; source pull
requests are not accepted.
</details>

<details>
<summary><b>Which Windows versions are supported?</b></summary>

Windows 10 and Windows 11, x64. Builds are not yet published.
</details>

<details>
<summary><b>Can I use it for clinical diagnosis?</b></summary>

No. TrueHRV is a research and analysis tool. It is not a medical device and must not
be used for clinical diagnosis or treatment decisions.
</details>

## Community & support

- **Bug reports** — use the [bug report form](https://github.com/BuTrue/TrueHRV-Releases/issues/new?template=bug_report.yml).
  Include the version, Windows build, domain, file type, and the exact steps. Do not
  attach sensitive subject data; use a synthetic or minimal reproduction.
- **Feature requests** — use the [feature request form](https://github.com/BuTrue/TrueHRV-Releases/issues/new?template=feature_request.yml).
- **Questions and workflows** — open a [Discussion](https://github.com/BuTrue/TrueHRV-Releases/discussions).
- **Security** — please report privately; see [SECURITY.md](SECURITY.md).

## Repository scope

This repository intentionally contains **only documentation, templates, and released
binaries**. No product source code, no research data, and no test recordings are
stored here. Release assets are attached to tagged releases, not committed.

## License

Copyright © 2026 TrueHRV Project. All rights reserved. Compiled binaries are provided
for personal and academic research use. Redistribution, modification, or commercial
use requires written permission. See [LICENSE.md](LICENSE.md) for details.
