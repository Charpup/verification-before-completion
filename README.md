# verification-before-completion

Cross-cutting evidence gate for AI agent workflows. Runs before every completion claim.

**Iron Law**:
```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this message, you cannot claim it passes.

## Why

AI agents (Claude, Cursor, GPT-4o) have a well-documented failure mode: claiming work is complete without actually verifying it — "Tests should pass", "Looks correct", "Build succeeds (linter passed)". These claims look confident but aren't backed by fresh evidence. In a solo-PM or autonomous workflow, no stakeholder catches the discrepancy.

This skill is a **prompt-level protocol** that forces the agent to pass a 5-step evidence gate before any claim of completion, correctness, or success.

## Installation

```bash
# Claude Code (workspace-local)
git clone https://github.com/Charpup/verification-before-completion.git \
  .claude/skills/verification-before-completion

# Claude Code (user-global)
git clone https://github.com/Charpup/verification-before-completion.git \
  ~/.claude/skills/verification-before-completion
```

Claude Code auto-discovers skills via `SKILL.md` frontmatter — no registration needed.

## Quick Reference

| When about to claim... | Verification |
|---|---|
| Tests pass | Run test command, read output (not "should pass") |
| Coverage ≥ 80% | Coverage script exits 0 (not "wrote more tests") |
| Bug fixed | Run test for the original symptom |
| Task complete in state file | Re-read state file after write, validate against schema |
| Phase transition legal | Match rule in your workflow's state machine |

## The 5-Step Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN:      Execute the FULL command (fresh, complete)
3. READ:     Full output, check exit code, count failures
4. VERIFY:   Does output confirm the claim?
5. ONLY THEN: Make the claim WITH evidence

Skip any step = lying, not verifying
```

Full Gate Function + Common Failures table + Red Flags + Rationalization Prevention patterns: see [`SKILL.md`](SKILL.md).

## Integration with TriaDev

This skill is cross-referenced by the [TriaDev](https://github.com/Charpup/triadev) Golden Triangle:

| Calling skill | Cross-reference point |
|---|---|
| [`triadev`](https://github.com/Charpup/triadev) | Phase 5 Completion — before `current_phase=complete` |
| [`tdd-sdd-development`](https://github.com/Charpup/openclaw-tdd-sdd-skill) | Phase 4 Complete — before marking TDD cycle done |
| [`value-first-gate`](https://github.com/Charpup/value-first-gate) | Section 6 Go/No-Go — before `verdict=GO` in handoff |
| [`task-workflow`](https://github.com/Charpup/openclaw-task-workflow) | Step 5 Track Progress — before marking batch complete |

Each calling skill's SKILL.md specifies the exact verification command for its completion point.

## Standalone Usage

Works standalone without TriaDev. The Iron Law + Gate Function + Common Failures table are framework-agnostic — apply the protocol to any "agent claims completion" workflow.

## Adaptation note

Adapted in spirit from [obra/superpowers](https://github.com/obra/superpowers) `skills/verification-before-completion/`, with TriaDev-specific completion points added to the Common Failures table (handoff JSON state, sidecar validation, phase-transition legality).

## Files

```
verification-before-completion/
├── SKILL.md       # Main workflow — Iron Law + Gate Function + Common failures + Rationalization Prevention
├── README.md      # This file (repo-level overview)
└── LICENSE        # MIT
```

## Why not a Python package?

This is a **prompt-level skill**, not a library. It works by injecting discipline into the agent's reasoning, not by running code. Zero runtime dependencies.

## Contributing

Issues and PRs welcome. The skill's power comes from its tight text — if you can propose a Common Failure pattern that's been observed in real agent sessions and isn't yet in `SKILL.md`, open a PR.

## License

MIT
