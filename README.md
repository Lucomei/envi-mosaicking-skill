# ENVI GUI Operation & Windows-MCP Skill (`envi-mosaicking`)

Reusable operational guide for driving **ENVI 5.6+** through its desktop GUI via **Windows-MCP**, covering mosaic, pan-sharpening, radiometric/atmospheric workflows, classification (`ISODATA` / `Combine Classes` / `ROI` / `MLC`), classic IDL/Motif dialogs, and authentic process screenshot capture.

## Files

- `SKILL.md` — Core skill instructions and workflow checklists.
- `agents/openai.yaml` — Agent display metadata and default prompt.

## Companion Skill

This skill references **`windows-mcp-desktop-operations`** for English keyboard layout, `PowerShell` UIA batching, coordinate scaling, and mandatory `ControlStatus(release=true)` on exit.

## Usage on Another Machine

1. Clone this repository or copy this folder into your agent's skills directory (e.g., `~/.agents/skills/envi-mosaicking/`).
2. Ensure **Windows-MCP** is configured and connected.
3. Adjust the ENVI executable path in `SKILL.md` if your installation path differs from:
   ```
   E:\Program Files\Harris\ENVI56\IDL88\bin\bin.x86_64\envi_idl.exe
   ```
4. Prompt your agent to follow `SKILL.md` (or `$envi-mosaicking`) when operating ENVI via Windows-MCP.
