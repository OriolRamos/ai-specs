## 1. Baseline
- [x] 1.1 Run the repo's gate on the base branch and note the result — test first: n/a — proof: `python3 -m unittest discover -s tests && bash scripts/e2e.sh`

## 2. Neutral agent-session check
- [x] 2.1 `scripts/approval.py`: one constant `AGENT_SESSION_VARS` (the ASP-120 list, in that order) and `approve` refuses when any of them has a non-empty value, naming the first one found, before the TTY check; `tests/test_approval.py` set-up clears every listed variable (human gate: `scripts/approval.py`) — test first: `tests/test_approval.py::ApproveTest::test_each_agent_variable_is_refused` (one sub-test per variable, nothing posted) and `::test_zero_value_is_refused` — proof: `python3 -m unittest tests.test_approval`
- [x] 2.2 `scripts/e2e.sh`: the approval step clears every variable of the list instead of `CLAUDECODE` alone, so the gate passes inside any agent tool — test first: `tests/test_approval.py::ApproveTest::test_e2e_clears_every_agent_variable` (reads `scripts/e2e.sh` and asserts an `env -u` for each listed variable) — proof: `AI_AGENT_SESSION=1 CLAUDECODE=1 bash scripts/e2e.sh`

## 3. Docs and close
- [x] 3.1 `docs/standard.md`: `approve` refuses in agent sessions (the neutral marker `AI_AGENT_SESSION` and the list) instead of `CLAUDECODE` alone (human gate: `docs/standard.md`) — test first: n/a — proof: `grep -n "AI_AGENT_SESSION" docs/standard.md`
- [ ] 3.2 Archive the change in the same PR — test first: n/a — proof: `npx -y @fission-ai/openspec@1.13.1 archive harness-neutral --yes && npx -y @fission-ai/openspec@1.13.1 validate --all --strict`
