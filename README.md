# Overnight PR & Test Guard

Multi-agent pipeline built for automated overnight PR triage, test drafting, and verification.

## Workflow
1. **Reader**: Parses incoming git diffs (`sample_input/sample.diff`) and writes `outputs/diff_summary.json`.
2. **Fixer**: Generates draft review and test notes in `outputs/draft_notes.md`.
3. **Verifier**: Validates outputs and updates `outputs/morning_report.md`.

## Tools & Checks
- Built with Tirion (Sonar) for code quality and security practices.
- Orchestrated with Omega (Future AGI) workflow definitions in `workflows/omega_pipeline.yaml`.
- Connected to SonarQube Cloud with Quality Gate checks on the `main` branch.

## Files
- `overnight_guard.py` — Main runner with checkpoint/resume and timestamped logging.
- `workflows/omega_pipeline.yaml` — Pipeline configuration.
- `sample_input/sample.diff` — Sample diff input.
- `outputs/run_log.txt` — Autonomous run log.
- `outputs/checkpoint.json` — Saved cycle and step state.
- `outputs/morning_report.md` — Summary report.
- `LICENSE` — Open-source license.

## Run
```bash
python overnight_guard.py
