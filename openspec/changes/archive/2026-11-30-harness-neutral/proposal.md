**Size:** S

## Why
`ai-specs approve` is the act that frees a change for work, so it must come from a person in their own terminal
(ASP-022). Today it detects an agent session only through `CLAUDECODE`, the variable Claude Code sets. AI-HQ is
becoming harness-neutral (AI-HQ workspace ADR-021, ai-hq ADR-0002): the owner will also work from Gemini CLI,
Antigravity and opencode. Inside those tools `CLAUDECODE` is not set, so the first guard of `approve` does not fire
and only the TTY check is left. Agent tools that run commands in a pseudo-terminal pass that check too. This change
makes the agent-session check neutral before any other tool is wired in.

## What Changes
- `approve` refuses when **any** of these environment variables has a non-empty value: the neutral marker
  `AI_AGENT_SESSION` and `CLAUDECODE` (ASP-120). The refusal names the variable it found and posts nothing.
- Only documented variables go on the list. Claude Code documents `CLAUDECODE=1` in the commands it runs
  (code.claude.com/docs/en/env-vars). Antigravity and opencode document no such variable, so for them the ai-harness
  adapters set `AI_AGENT_SESSION=1` (opencode's `shell.env` plugin hook; the Antigravity launcher and hooks). Gemini CLI
  is out of v1: Google stopped serving it to consumer accounts on 2026-06-18.
- The list is one constant in `scripts/approval.py`, so adding a tool is a one-line change with its test.
- `docs/standard.md` describes the neutral marker and the list instead of `CLAUDECODE` alone.
- The test fixtures that call `approve` on purpose (`tests/test_approval.py` set-up and the `scripts/e2e.sh`
  approval step) clear every listed variable instead of `CLAUDECODE` alone, so the gate still runs inside any agent
  tool.
- **Excludes:**
  - Who sets `AI_AGENT_SESSION`. The ai-harness adapters and the ai-hq shims set it in agent sessions; that is their
    change, not this one.
  - `check-approval`, the approval card and the digest: unchanged.
  - Any new way to approve, and any change to ASP-022's other conditions (approvers list, TTY, typed digest).

## Not to add
- A way to bypass the check (a `--force` flag, an allow-list variable, an "I am a person" variable).
- Detection by process tree, parent process name or terminal title.
- Treating a value such as `0` or `false` as "not set": any non-empty value refuses.
- Any network call or new dependency.

## Security note
Environment detection is a speed bump, not a boundary: an agent can run `env -u`. The boundary stays ASP-022's
interactive terminal, typed digest prefix and `gh` identity. In AI-HQ the shims (ai-hq) block `ai-specs approve` in
agent sessions as a second layer.
