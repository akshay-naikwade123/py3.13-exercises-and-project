# Reflection Brief — Harness Engineering Capstone

**Name:** Akshay Naikwade
**Date:** 24/12/2026

Every answer below is grounded in the named local run artifact or implementation file.

**Environment**

- Model: `claude-haiku-4-5-20251001` (Claude Haiku 4.5)
- OS / Python: Linux / Python 3.13.18
- Actual Claims Intake run cost: $0.1520 USD

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** The `claim_03_water_damage` trace in `runs/20261110_034530/traces/claim_03_water_damage.jsonl` records `stop_reason` as `tool_use` for turns 1–8 and `end_turn` for turn 9. The control flow is implemented by `claims_intake/loop.py::run()`: it continues only on `tool_use`, executes each tool call, appends the tool results, and starts another model turn. It returns `FinalState` immediately on `end_turn` and raises `UnexpectedStopReason` for any other value. This is a model-controlled loop bounded by the `Budget` object, not by generated text or a fixed `while`-turn count.

2. **Anti-pattern.** `tests/test_antipatterns.py` rejects control flow based on magic-string membership in model text, a literal integer loop cap, or a missing `stop_reason` exit. Replacing `stop_reason` with text matching would make assistant wording become the protocol and could continue after a completed response or stop on incidental text. It could also reroute or duplicate terminal actions. `claims_intake/loop.py` instead makes `tool_use` and `end_turn` explicit; the suite's static AST checks verify that contract.

3. **Tool design.** `claims_intake/tools.py` distinguishes fact collection with `record_claim_fact` from actions that commit a decision, such as `classify_claim`, `assess_severity`, `route_to_adjuster`, and `escalate_to_human`. Descriptions define when and once-per-case to use each tool, while enums constrain claim and severity values. The structured routing error also prevents premature routing: `test_routing_requires_classification_and_severity` in `tests/test_tools.py` returns `{"is_error": true, "error_category": "permanent", ...}` until classification and severity exist. The model can react to that machine-readable result and call the missing tools; an unstructured string would provide less reliable recovery.

4. **Your numbers and the README comparison.** In `runs/20261110_034530/summary.md`, `claim_03_water_damage` took 9 turns, used 34,786 input tokens and 1,517 output tokens, and cost an estimated $0.0424. It was routed as `property_damage` with `high` severity after 2 clarifications. This exceeds the other claims' typical 2–5 turns because the model had to collect facts, ask both type-disambiguating questions, classify, assess severity, and route. The exercise README expects 7 routed and 1 escalated for approximately $0.05; my run produced 5 routed and 3 escalated at $0.1520. Claims 01, 06, and 07 ended without a terminal tool action and were escalated by the deterministic backstop. The README estimates cost on Haiku 4.5, and my run used `claude-haiku-4-5-20251001` from the same model family, so the difference reflects this run's outcomes and token usage rather than a different model; its longer routed cases and extra model turns increased the total.

### System 2 — Context strategy

5. **The reduction.** `runs/20261110-043345/budget.json` reports a baseline of 47,144 tokens and an assembled context of 20,580 tokens, a 56.35% reduction. The `active` section dominates at 19,538 tokens, compared with 149 for `case_facts`, 421 for `resolved_refund`, and 470 for `resolved_subscription`. It is kept verbatim because it contains the latest user statements and unresolved turn-by-turn details needed for a correct next response.

6. **Summarize vs preserve.** The retention rule is to summarize older resolved segments and preserve structured facts plus the current active conversation. `budget.json` shows the refund and subscription summaries consuming 421 and 470 tokens, while extracted `case_facts` consume 149 and `active` remains at 19,538 tokens. The compression results also show work performed before assembly: the refund history used 12,334 input tokens to produce 426 output tokens, and the subscription history used 11,475 input tokens to produce 459 output tokens. Exact identifiers, values, and status tokens remain in the case-facts block rather than being left only to a prose summary.

7. **Facts block.** In `runs/20261110-043345/eval.jsonl`, all 6 evaluation questions passed. In `eval_control.jsonl`, Q6 alone failed after the Case Facts block was removed: the full run answered `in_progress`, while the control said the formal status was unknown and assigned no status token. This proves that summarization and active-context text can preserve a narrative but lose a downstream-required exact value.

### System 3 — Claude Code config

8. **Path-scoped rules.** `.claude/rules/tests.md` begins with these globs:

   ```yaml
   paths:
     - "**/*.test.tsx"
     - "**/*.test.ts"
   ```

   Test files are co-located next to the code they test and are therefore spread across many folders. A directory-level `CLAUDE.md` applies only within its own folder; covering all tests that way would require copying the testing rules into every folder containing tests and keeping those copies in sync. These globs match test files anywhere in the monorepo, so one path-scoped rule covers them all.

9. **Forked skill.** `.claude/skills/deploy-check/SKILL.md` declares `context: fork` and an `allowed-tools` list containing read-only inspection tools plus narrowly scoped `git` and `gh` commands. Forking keeps verbose discovery, diffs, and logs out of the parent session, while the allowlist prevents file writes, pushes, migrations, and deployment. Without the fork, intermediate deployment data would consume main-session context; without the allowlist, a check could accidentally mutate repository or remote state.

10. **Scope.** The project-level `CLAUDE.md` in the solution loads shared standards and declares `.claude/rules/` for repository-wide conventions. `./.claude/rules/api.md`, `.claude/rules/tests.md`, and `.claude/skills/deploy-check/SKILL.md` are project-level examples and would be committed for the whole team. The scope description in that file gives `~/.claude/CLAUDE.md`, `~/.claude/commands/`, and `~/.claude/skills/` as user-level examples. The system's validator contract requires `35 passed` and `OK`; evidence is the solution hierarchy under `.claude/` plus the final-exercise README.

### System 4 — Orchestration

11. **Push work down.** `shift_monitor/warm.py::WarmStore.defects_since()` executes `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`. The warm SQLite database contains 40 rows; the Shift C run with `--since 2026-04-01T00:00:00Z` selected 17 new defects, as shown in `evidence/04-shift-monitor/run-shift.txt`. `EXPLAIN QUERY PLAN` uses `idx_defects_ts (ts>?)`, so SQLite filters and limits before results reach `pipeline.py` or the model. The model sees only the filtered `new_defects` list, never the full warm history.

12. **Crash recovery.** `shift_monitor/recovery.py` sets `STALE_RESUME_THRESHOLD_MINUTES = 30`. `decide()` resumes an incomplete manifest only if its latest step is at most 30 minutes old; complete manifests and stale manifests start fresh. The fresh decision injects previously captured findings as a summary rather than replaying untrusted or uncertain intermediate work. This avoids resuming a partially written execution whose steps may be incomplete or inconsistent.

**Fork isolation.** `shift_monitor/fork.py::fork_for_hypothesis()` copies hot state into its own `forks/<id>/` directory without changing the base; each fork writes only to its own scratchpad. `merge_findings()` only appends findings to the main scratchpad. This is verified by `test_fork_for_hypothesis_copies_state_without_mutating_base`, `test_two_forks_produce_independent_scratchpads`, and `test_merge_findings_appends_without_rewriting_existing` in `tests/test_us04_fork_scratchpad.py`.

13. **Small state.** After the corrected Shift C run, `evidence/04-shift-monitor/artifacts/hot_state.json` is 965 bytes, under the `5,120`-byte `HOT_STATE_BYTE_BUDGET` in `shift_monitor/state.py`. The append-only `shift_scratchpad.jsonl` is 1,491 bytes and its latest entry records 17 defects analyzed since `2026-04-01T00:00:00Z`. `HotState.write_atomic()` rejects an over-budget payload and replaces the target only after serialization and `fsync`. Historical defects remain in the 40-row SQLite warm tier while hot state retains only recent hashes, summaries, alerts, and threshold statuses.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** The **model** layer is represented by `claims_intake/loop.py`, which interprets Claude's stop reason and tool calls. The **harness** layer is represented by `tests/test_antipatterns.py` and `tests/test_tools.py`, which enforce control-flow and tool contracts, plus `.claude/rules/tests.md`, which enforces test-file conventions. The **orchestration** layer is represented by `shift_monitor/pipeline.py` and `shift_monitor/recovery.py`, which coordinate database filtering, model invocation, atomic state updates, and crash decisions. These layers separate model judgment, mechanical enforcement, and cross-call workflow.

15. **Deterministic vs prompt.** `shift_monitor/state.py` deterministically rejects a hot-state serialization above 5,120 bytes, and `.claude/skills/deploy-check/SKILL.md` deterministically restricts deployment checks to its read-only allowlist. Deterministic code is right for safety boundaries, budgets, routing preconditions, and atomic writes. By contrast, `claims_intake/tools.py` guides the model to classify a claim and assess severity through prompt descriptions and enums, with Python mainly validating and recording the result. Prompt guidance is right for ambiguous language, while code must enforce consequences.

16. **Context, two faces.** System 2 reduces one session from 47,144 to 20,580 tokens, selectively preserving 19,538 active tokens and summarizing resolved history. After the corrected run, System 4 keeps cross-shift state to 965 bytes against a 5,120-byte budget, with all 40 historical rows held separately in SQLite and 17 selected for this shift. Both systems preserve decision-critical state and remove irrelevant history. The mechanisms differ: System 2 compresses and locates facts inside a conversation, while System 4 persists compact state and pushes timestamp filtering into an indexed database.

17. **Reliability you can't see in one run.** `tests/test_antipatterns.py` checks forbidden loop designs, and `tests/test_us03_crash_recovery.py::test_recovery_decide_truth_table` exercises recovery decisions that one successful shift will not reveal. In particular, `shift_monitor/recovery.py` must distinguish no steps, complete state, recent incomplete state, and stale incomplete state. A passing one-shot run proves only the happy path; tests prove the system's behavior after interrupts, stale state, and terminal conditions.

18. **Blast radius.** In System 4, a wrong defect interpretation or recovery decision can miss a defect, recommend an unsafe quarantine, or overwrite hot state. The blast radius is limited by SQL filtering in `warm.py`, the 30-minute recovery rule in `recovery.py`, the 5,120-byte and atomic-write boundary in `state.py`, and scratchpad/pipeline separation in `pipeline.py`. The kill switch is to stop scheduled `run-shift` execution and require manual review before further model calls or state writes. Existing warm data and the prior hot state remain available for diagnosis rather than being erased.

---

## Part 3 — Honest assessment

19. **What broke.** The first environment pass encountered missing Python tooling/dependencies and SDK compatibility issues. The repository's token fallback and dependency setup in `retail_context/tokens.py`, plus the result in `runs/20261110-043345/budget.json`, show that the eventual run obtained model-authoritative token counts successfully. The final Claims Intake run also produced a complete eight-claim summary and trace set. These artifacts verify the repair more strongly than the setup failure itself.

20. **What you'd change.** I would centralize backend and capability selection for the SDK/CLI paths instead of allowing independent feature modules to discover API availability. `retail_context/client.py` and `retail_context/tokens.py` currently make separate backend choices, so a selected SDK can lack a method needed by the token counter. I would add one capability-checked backend abstraction and focused tests for both SDK and CLI modes. This would reduce environment-specific failures and make the context-strategy run's accounting path deterministic.
