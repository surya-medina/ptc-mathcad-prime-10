<h1 align="center">PTC Mathcad Prime 10 - Engineering Calculation Software on Windows 10/11</h1>

<p align="center"><i>PTC Mathcad Prime 10 is a worksheet-based engineering calculation environment for Windows that combines live math notation, unit-aware formulas, plotting, and documentation in a single document. It is aimed at mechanical, electrical, and civil engineers plus reviewers who need traceable, sharable calculation files. This page covers requirements, configuration paths, worksheet and file comparisons, keyboard shortcuts, command-line switches, and troubleshooting for the desktop build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="PTC Mathcad Prime 10 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://surya-medina.github.io/ptc-mathcad-prime-10/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

PTC Mathcad Prime 10 evaluates live math regions while preserving the worksheet as a readable engineering record. Equations, text, images, and plots live in the same `*.mcdx` document, so a calculation and its justification travel together.

### What It Does

The worksheet engine typesets and evaluates expressions with automatic unit checking, solves systems symbolically and numerically, and renders 2D/3D plots from the same variable definitions. Results recalculate when inputs change, and the document can be exported or published for review.

### Who It Is For

Design engineers, stress and thermal analysts, and technical reviewers who must hand off calculations that another engineer can audit line by line. It fits teams that already exchange worksheets, spreadsheets of formulas, or scanned calculation packets.

### What Ships in the Build

The installer delivers the Mathcad Prime worksheet editor, the calculation engine, a unit library, symbolics and numerics solvers, 2D/3D plotting, and PTC Mathcad Prime worksheet conversion for legacy `.mcd` files. Excel component exchange and the Prime API (COM automation) are included in the standard desktop install.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 21H2+) | Windows 11 (64-bit, current release) |
| CPU | 2.0 GHz dual-core x64 | 3.0 GHz quad-core or faster x64 |
| RAM | 8 GB | 16 GB or more for large worksheets |
| Display | 1366 x 768, 100% scaling | 1920 x 1080 or higher, 125% scaling |
| Storage | 4 GB free on system drive | 8 GB free SSD for cache and temp files |
| Product-specific | .NET Framework 4.8, Microsoft Edge WebView2 Runtime | Same plus Excel 2016+ for component exchange |

## Key Features

* **Live math regions**, evaluate expressions in place and recalculate dependents when an input changes.
* **Unit-aware formulas**, enforce dimensional consistency and flag mismatched units before a result is accepted.
* **Symbolic and numeric solvers**, solve, factor, and optimize expressions alongside numeric root and ODE solving.
* **2D and 3D plotting**, generate XY, polar, contour, and surface plots directly from worksheet variables.
* **Worksheet documentation**, mix formatted text, images, and equations in one paginated document.
* **Excel component exchange**, read and write ranges to and from `.xlsx` workbooks from inside a worksheet.
* **Prime API automation**, drive worksheet open, calculation, and export from external COM-capable tools.
* **Legacy conversion**, import `.mcd` worksheets and convert them to the `.mcdx` format.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\PTC\Mathcad Prime\10.0\` | Per-user preferences, ribbon customization, recent files |
| `%LOCALAPPDATA%\PTC\Mathcad Prime\10.0\Cache\` | Worksheet render cache and temporary calculation objects |
| `%LOCALAPPDATA%\PTC\Mathcad Prime\10.0\Logs\` | Application and calculation engine logs |
| `%PROGRAMDATA%\PTC\Mathcad Prime\10.0\` | Machine-wide templates, unit library, and shared defaults |
| `%PROGRAMDATA%\PTC\Mathcad Prime\10.0\Options\` | Locked administrator settings applied to all users |
| `%USERPROFILE%\Documents\Mathcad Prime\` | Default worksheet save location and user templates |

| Setting | Default | Notes |
|---|---|---|
| Auto-recalculation | On | Switch to manual for large worksheets to reduce CPU spikes |
| Recalculate on file open | On | Disable to open large `.mcdx` files faster |
| Unit system | SI | Change to USCS or custom in Worksheet Options |
| Symbolic engine | MuPad-compatible | Select legacy behavior for old worksheets if conversion differs |
| Decimal places display | 3 | Affects display only, engine keeps full precision |
| Update check | On, weekly | Set to manual on air-gapped engineering workstations |
| Telemetry | On | Toggle under Help, Privacy to disable usage reporting |
| Undo depth | 100 steps | Reduce for memory-constrained sessions on large files |

## Engine Comparison

| Worksheet source | Engine path | Typical open time (5 MB file) | Unit checking | When to pick |
|---|---|---|---|---|
| Native `.mcdx` (Prime 10) | Prime numeric + symbolic | 2 to 4 s | Full | New worksheets and active design work |
| Converted `.mcd` (legacy) | Legacy-compat symbolic mode | 4 to 8 s | Full after conversion | Auditing historical calculation packets |
| Excel component import | Prime + Excel bridge | 3 to 6 s (plus Excel launch) | On imported values only | Reusing tabular data already in `.xlsx` |
| Prime API automated run | Headless COM automation | 1 to 3 s per file | Full | Batch recalculation of worksheet sets |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Insert math region | `Shift` + `7` (`&`) |
| Insert text region | `"` (double quote) |
| Insert unit | `Ctrl` + `U` |
| Evaluate region | `=` (equals) |
| Symbolic evaluate | `Ctrl` + `.` |
| Insert definition | `:` (colon) |
| Global definition | `~` (tilde) |
| Recalculate worksheet | `Ctrl` + `F9` |
| Save as `.mcdx` | `Ctrl` + `Shift` + `S` |
| Open Worksheet Options | `Ctrl` + `O` (with focus on worksheet) |
| Zoom to fit | `Ctrl` + `0` |

## Command-Line Options

The Mathcad Prime executable (`MathcadPrime.exe`) and the Prime API helper accept switches for scripted open, calculation, and export. Values shown are the switches used by the desktop binary and its COM helper wrapper.

| Flag | Argument | Purpose |
|---|---|---|
| `/open` | `<file.mcdx>` | Open a worksheet at launch from a shortcut or scheduler |
| `/recalc` | none | Force full recalculation after `/open` |
| `/export` | `<format>` | Export worksheet after calc (`pdf`, `xps`, `rtf`) |
| `/out` | `<path>` | Destination path for `/export` output |
| `/convert` | `<file.mcd>` | Convert legacy worksheet to `.mcdx` on launch |
| `/profile` | `<name>` | Load a named preferences profile instead of default |
| `/silent` | none | Suppress splash and interactive prompts |
| `/log` | `<level>` | Set log verbosity (`error`, `warn`, `info`, `debug`) |

```bash
MathcadPrime.exe /silent /open "C:\Eng\beam_check.mcdx" /recalc /export pdf /out "C:\Eng\out\beam_check.pdf"
```

| Exit Code | Meaning |
|---|---|
| `0` | Success, worksheet opened or exported |
| `1` | File not found or unreadable |
| `2` | Recalculation failed, worksheet has error regions |
| `3` | Export format unsupported or output path unwritable |
| `4` | Legacy conversion failed on the source `.mcd` |

## Troubleshooting

### Worksheet opens but regions do not recalculate

Opening a large worksheet shows stale results or grayed output regions.

1. Press `Ctrl` + `F9` to force a full recalculation.
2. Check Worksheet Options and confirm Auto-recalculation is enabled.
3. Look for red error flags beside units, and correct any dimension mismatch in the offending region.
4. If the file was converted from `.mcd`, switch Symbolic engine to legacy-compat mode and recalc again.

### Legacy `.mcd` conversion throws a symbolic error

Converted worksheets show unresolved symbolics or shifted math regions after opening.

1. Re-run the conversion with `/convert` and `/log info` to capture the failing region index.
2. Open the converted `.mcdx` and search for regions flagged with symbolic warnings.
3. Fall back to the legacy symbolic engine in Worksheet Options for that session.
4. Save the corrected file under a new name so the original conversion remains untouched.

### Excel component fails to read or write ranges

An embedded Excel component returns an error or a blank range when calculated.

1. Confirm Excel 2016 or later is installed and activated on the machine.
2. Check that the `.xlsx` path has no unsaved changes and is not open exclusively by another process.
3. Recalculate the component region with `Ctrl` + `F9` after closing Excel.
4. If the range is on a protected sheet, unprotect it or link to an unprotected output sheet.

### Prime API automation hangs or times out

Scripted open and calculation via COM stalls without returning.

1. Kill any lingering `MathcadPrime.exe` process in Task Manager before rerunning.
2. Add `/silent` to the launch call to suppress modal prompts that block automation.
3. Verify the caller runs in the same user session (not a service account) so license checkout succeeds.
4. Increase the COM call timeout and retry with a smaller worksheet to isolate the slow region.

## FAQ

### Can a Prime 10 worksheet be reviewed without a full Mathcad license?

Yes. PTC Mathcad Prime ships a free viewer that opens `.mcdx` files read-only, so reviewers can inspect equations and results without editing or recalculating. Recipients who need to change inputs require a licensed seat or a trial.

### How does the Prime API interact with an already open worksheet?

The COM API attaches to the running `MathcadPrime.exe` instance and can read, write, and recalculate regions in the open document. If no instance exists it launches a hidden one, applies `/silent`, and closes it on release, which is why batch scripts should set the silent switch.

### Do converted legacy worksheets keep their original number formatting?

Most formatting is preserved, but symbolics rewritten under the Prime engine may display trailing digits differently. Pin decimal places in Worksheet Options after conversion and compare against the legacy printout before circulating the file.

## Notes

PTC and Mathcad are trademarks of PTC Inc. or its subsidiaries. Windows is a trademark of Microsoft Corporation. This page documents the Mathcad Prime 10 desktop build for Windows 10 and 11; feature availability follows the licensing tier and update channel in use.