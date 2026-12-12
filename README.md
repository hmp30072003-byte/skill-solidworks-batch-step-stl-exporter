# SOLIDWORKS Batch STEP AP214 / STL / IGES Multi-Configuration Exporter

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Exporting dozens of SOLIDWORKS assembly configurations to neutral STEP/STL formats manually causes missed revision tags and wrong tessellation tolerances.

## Engineering Context
Automates SOLIDWORKS COM API SaveAs4/ExportToDWG2 across configurations (with full mock geometry manifest mode in CI) and logs export checksums.

Key integrated APIs and concepts:
- `win32com.client`
- `SldWorks.Application`
- `ModelDoc2.Extension.SaveAs`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-batch-step-stl-exporter/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/batch_export_cad.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (win32com.client, SldWorks.Application)"]
    M --> O["Structured Artifacts (export_manifest.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-batch-step-stl-exporter` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-batch-step-stl-exporter ~/.gemini/antigravity/skills/solidworks-batch-step-stl-exporter
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-batch-step-stl-exporter .claude/skills/solidworks-batch-step-stl-exporter
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-batch-step-stl-exporter ~/.codex/skills/solidworks-batch-step-stl-exporter
```

## Usage Example

```bash
python .agents/skills/solidworks-batch-step-stl-exporter/scripts/batch_export_cad.py --input .agents/skills/solidworks-batch-step-stl-exporter/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-batch-step-stl-exporter/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-batch-step-stl-exporter/scripts/batch_export_cad.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-batch-step-stl-exporter/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-batch-step-stl-exporter/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
