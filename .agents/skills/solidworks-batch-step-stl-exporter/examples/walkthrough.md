# Prompt Walkthrough: SOLIDWORKS Batch STEP AP214 / STL / IGES Multi-Configuration Exporter

## Example User Prompt
> "Use `solidworks-batch-step-stl-exporter` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-batch-step-stl-exporter` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-batch-step-stl-exporter/scripts/batch_export_cad.py --input .agents/skills/solidworks-batch-step-stl-exporter/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
