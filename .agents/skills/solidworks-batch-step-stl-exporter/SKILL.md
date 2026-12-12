---
name: solidworks-batch-step-stl-exporter
description: "SOLIDWORKS Batch STEP AP214 / STL / IGES Multi-Configuration Exporter. Use when the user asks to automate solidworks batch step ap214 / stl / iges multi-configuration exporter, run solidworks cad workflows (win32com.client, SldWorks.Application, ModelDoc2.Extension.SaveAs), or generate validated engineering outputs (export_manifest.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Batch STEP AP214 / STL / IGES Multi-Configuration Exporter

## Purpose
Exporting dozens of SOLIDWORKS assembly configurations to neutral STEP/STL formats manually causes missed revision tags and wrong tessellation tolerances.

## Engineering Context
Automates SOLIDWORKS COM API SaveAs4/ExportToDWG2 across configurations (with full mock geometry manifest mode in CI) and logs export checksums.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `batch_export_cad.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/batch_export_cad.py`

| Flag | Description |
| --- | --- |
| `--manifest` | CLI parameter for `batch_export_cad.py` |
| `--formats` | CLI parameter for `batch_export_cad.py` |
| `--out-dir` | CLI parameter for `batch_export_cad.py` |
| `--dry-run` | CLI parameter for `batch_export_cad.py` |
| `--output` | CLI parameter for `batch_export_cad.py` |

Example invocation:
```bash
python .agents/skills/solidworks-batch-step-stl-exporter/scripts/batch_export_cad.py --input .agents/skills/solidworks-batch-step-stl-exporter/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `export_manifest.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
