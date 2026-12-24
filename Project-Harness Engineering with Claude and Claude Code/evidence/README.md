# Full Submission Evidence

The written brief is [`../reflection-brief-template.md`](../reflection-brief-template.md).

## 1 — Insurance Claims Intake Agent

- Test evidence: `01-claims-intake/pytest.txt` — 30 passed.
- Required run artifacts: `summary.md`, eight trace JSONL files, routed queue JSONL files, and `escalations.jsonl`.
- Source run: `20261110_034530`.

## 2 — Retail Support Context Strategy

- Test evidence: `02-retail-context/pytest.txt` — 30 passed.
- Required run artifacts: `budget.json`, `context.md`, `eval.jsonl`, and `eval_control.jsonl`.
- Source run: `20261110-043345`.

## 3 — E-Commerce Team Claude Code Config

- Test evidence: `03-claude-config/pytest.txt` — 35 passed.
- Validator evidence: `03-claude-config/validator.txt` — `OK`.
- Full config snapshot: `03-claude-config/CLAUDE.md`, `03-claude-config/.claude/`, and the linked `03-claude-config/docs/plan-mode-vs-direct-execution.md`.
- Captured config artifacts: `03-claude-config/artifacts/`.

## 4 — Multi-Shift Quality Monitoring

- Test evidence: `04-shift-monitor/pytest.txt` — 33 passed.
- Recorded run evidence: `run-shift.txt` — Shift C selected 17 new defects out of 40 with `--since 2026-04-01T00:00:00Z`.
- State artifacts: `hot_state.json`, `warm.sqlite`, and `shift_scratchpad.jsonl`.
