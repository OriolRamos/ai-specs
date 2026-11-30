## Purpose
Binds work to a human approval of the exact change scope and makes every path that builds or merges code check it.

## ADDED Requirements

### Requirement: ASP-120 — approve refuses in any known agent session
`ai-specs approve <repo> <issue>` SHALL refuse, before it checks the terminal or calls `gh`, when any variable of
`AGENT_SESSION_VARS` has a non-empty value in its environment. `AGENT_SESSION_VARS` is, in this order: `AI_AGENT_SESSION`
(the neutral marker that agent adapters set) and `CLAUDECODE` (set by Claude Code). Any non-empty value counts,
including `0` and `false`. The refusal SHALL exit 1 with "approval must be given by a person in their own terminal
(agent session detected: <VARIABLE>)", naming the first variable of the list that is set, and SHALL post nothing.
ASP-022's other conditions are unchanged.

#### Scenario: Neutral marker refuses
- **GIVEN** an approver logged in to `gh`, on a terminal, with `AI_AGENT_SESSION=1` and no `CLAUDECODE`
- **WHEN** `ai-specs approve . 12` runs
- **THEN** it exits 1 with "approval must be given by a person in their own terminal (agent session detected:
  AI_AGENT_SESSION)" and issue 12 has no new comment and no label change
- **Proof:** `python3 -m unittest tests.test_approval.ApproveTest.test_each_agent_variable_is_refused` in ai-specs passes

#### Scenario: Any non-empty value refuses
- **GIVEN** an approver on a terminal with `AI_AGENT_SESSION=0`
- **WHEN** `ai-specs approve . 12` runs
- **THEN** it exits 1 naming `AI_AGENT_SESSION` and posts nothing
- **Proof:** `python3 -m unittest tests.test_approval.ApproveTest.test_zero_value_is_refused` in ai-specs passes

#### Scenario: A person outside an agent session still approves
- **GIVEN** an approver on a terminal, every variable of `AGENT_SESSION_VARS` unset or empty, and a change with digest D
- **WHEN** they run `ai-specs approve . 12` and type the first 8 characters of D
- **THEN** the issue gets the `<!-- ai-specs:approval digest=D … -->` comment and `state:approved`, as in ASP-022
- **Proof:** `python3 -m unittest tests.test_approval.ApproveTest` in ai-specs passes, and
  `AI_AGENT_SESSION=1 CLAUDECODE=1 bash scripts/e2e.sh` exits 0 (its fixture clears every listed variable)
