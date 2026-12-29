---
name: envi-mosaicking
description: Use when operating ENVI 5.6+ through its desktop GUI via Windows-MCP, running mosaic, pan-sharpening, radiation, or classification workflows, handling idlrt.exe or classic Motif dialogs, or capturing authentic ENVI screenshots.
---

# ENVI GUI Operation & Windows-MCP Workflow

Reusable operational guide for driving ENVI 5.6+ via desktop GUI and Windows-MCP while keeping numerical accuracy and authentic process evidence separated and verifiable.

**REQUIRED COMPANION SKILL:** Use `windows-mcp-desktop-operations` for English keyboard layout, `PowerShell` UIA batching, coordinate scaling, and mandatory `ControlStatus(release=true)` on exit.

## Workstation launch & readiness

- **Direct 64-bit executable**: `E:\Program Files\Harris\ENVI56\IDL88\bin\bin.x86_64\envi_idl.exe` (launch directly to bypass Start-Menu `idlrt.exe` `0xc000007b` application errors; dismiss any leftover error dialog if Start Menu was tried first).
- **Actual OS window title**: **`Envi_idl`** (NOT `ENVI 5.6`).
- **Ready gate**: `WaitFor(window_exists, "Envi_idl")` returns within ~1–3 s while ENVI is still loading modules. Wait until Toolbox UIA nodes (e.g., `Classification` or Toolbox search box, typically 20–30 s) are present before sending commands.

## Windows-MCP fast-path linkage

1. **Batch predictable GUI sequences**: Use a single Windows-MCP `PowerShell` call (`UIAutomationClient` + `Clipboard` + `Ctrl+O` + Win32 click + `Graphics.CopyFromScreen`) to load rasters/ROIs, search Toolbox, populate dialogs, capture clean screenshots, and submit—avoid turn-by-turn single-click loops.
2. **Classic IDL/Motif dialog strategy**: Legacy ENVI dialogs (`IsoData`, `Combine Classes`, `ROI Separability`, `Maximum Likelihood Parameters`) expose generic `ControlType.Pane` controls rather than named UIA buttons/listboxes, and intermediate dialog titles often differ from menu commands (e.g., `Compute ROI Separability` opens `Choose ROIs` first, not `Separability`). Capture one tight cropped `Screenshot(region=...)` around the dialog, compute desktop coordinates using `Screenshot Coordinate Scale` + `Screenshot Origin`, then batch the remaining clicks in `PowerShell`.
3. **Layer Manager & RGB bindings**: Clicking a raster's row text selects it without toggling its visibility checkbox—click the checkbox directly and confirm the map updates. In `Change Bands`, a highlighted row means selected, not assigned; verify actual R/G/B channel badges against band wavelengths before claiming natural or false color.
4. **Preserve raw data**: Never overwrite source rasters; inspect existing outputs before rerunning long processes, and reopen existing outputs by absolute path if ENVI restarted.

## Workflow checklists (hybrid compute + GUI)

### Classification (`ISODATA` / `Combine Classes` / `ROI` / `MLC`)

1. **External ground-truth prep**: Before clicking `Combine Classes` or drawing ROIs, inspect cluster spectral signatures and verify pure, spatially dispersed training polygons in Python/GDAL. Export standard ENVI ROI `.xml` rather than hand-drawing 30+ polygons click-by-click in GUI.
2. **ISODATA + Combine Classes**: Run `IsoData Classification` (e.g. 10 classes, 20 iterations), map clusters in `Combine Classes`, verify the output `Unsupervised.hdr` (`class names` and `class lookup` RGB palette), and inspect pixel counts against the raw raster.
3. **ROI Separability & MLC**: Open the base raster and `.xml` in `ROI Tool` (drag the floating `ROI Tool` away from the map center before capturing a screenshot). Run `Options → Compute ROI Separability`, save the text report (`roi_separability.txt`), and confirm all class pairs meet JM thresholds (`JM ≥ 1.9` strong separability; `> 1.8` acceptable) before running `Maximum Likelihood Classification` (`Threshold Probability = 0`).

### Pan-sharpening & display stretch

1. Keep radiometric/atmospheric products and each fusion product (`Weighted`, `HSV`, `Gram-Schmidt`) in separate files with unique method-prefixed screenshot names.
2. For Band Math weighted fusion, verify every variable-to-band binding and output RGB stack order; low saturation from high PAN weights is physically expected—check statistics before assuming failure.
3. **Zero-padding color-cast trap**: On rotated GeoTIFFs with black zero borders (e.g. `GS.dat`), ENVI's default `Linear 2%` stretch includes zero-border pixels and produces severe purple/magenta color cast. Switch ENVI's toolbar stretch to **`Optimized Linear`** for natural true-color display (note that stretch changes display only, never stored raster values).

## Authentic screenshot & exit hygiene

1. **Clean visible paths**: Stage inputs/outputs in a clean ASCII working folder (avoid `tmp\` or debug directory names) whenever file paths will appear inside captured parameter dialogs.
2. **Meaningful state captures**: Capture unobscured parameter dialogs before clicking `OK` and full-extent loaded outputs after completion; never label a parameter dialog or zoomed crop as a completed full-extent result.
3. **Masters vs derivatives**: Save original full captures untouched; generate taskbar-cropped derivatives separately (`y = 0..1504` on `2560×1600`; inspect status-bar bottom around `93.8%–95%` height on `1728×1080`).
4. **Clean exit**: Copy verified outputs out of any temporary staging directory before cleaning it up, close ENVI cleanly, and **ALWAYS call `ControlStatus(release=true)`** on completion or before pausing for the user.

## Common mistakes & fixes

| Mistake | Fix |
|---|---|
| `WaitFor("ENVI 5.6")` times out | Wait for OS window title `Envi_idl`, then confirm Toolbox UIA readiness. |
| Start Menu launch hits `idlrt.exe` `0xc000007b` | Launch `envi_idl.exe` directly from `IDL88\bin\bin.x86_64\`. |
| Waiting for `"Separability"` after clicking `Compute ROI Separability` | Handle the intermediate `Choose ROIs` dialog first. |
| Clicking scaled screenshot coordinates directly | Multiply by `Screenshot Coordinate Scale` and add `Screenshot Origin`; never rescale UIA rects. |
| Purple/magenta `GS.dat` blamed on bad fusion | Switch toolbar display stretch from `Linear 2%` to `Optimized Linear` and verify R/G/B band bindings. |
| `tmp\` paths or taskbar leaked into report screenshots | Use a clean staging folder for dialog captures and crop the taskbar in report derivatives. |
| Clicking `ROI Tool` while it covers the map center | Drag floating tool windows to the side before capturing full-extent map screenshots. |
