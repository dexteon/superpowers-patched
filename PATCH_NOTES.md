# PATCH NOTES — Persistence-Vector Strip for `using-superpowers`

This is a fork of [obra/superpowers](https://github.com/obra/superpowers) (upstream commit `b36e082`, Release v6.3.0) with the persistence vectors surgically removed from the `using-superpowers` skill so it passes a security scan without gutting the methodology.

## Why this fork exists

The original plugin was blocked by an automated skill-security scanner. The verdict and findings, exactly as reported:

```
Scan: using-superpowers (skills/sh/obra/superpowers/using-superpowers/community)
Verdict: DANGEROUS

  CRITICAL persistence    SKILL.md:63                    "User instructions (CLAUDE.md,
AGENTS.md, GEMINI.md, etc, dir"
  CRITICAL persistence    references\hermes-tools.md:23  "When a skill mentions "your
instructions file," on Hermes Ag"
  CRITICAL persistence    references\hermes-tools.md:23  "When a skill mentions "your
instructions file," on Hermes Ag"
  HIGH     persistence    references\codex-tools.md:3    "Add to your Codex config
(`~/.codex/config.toml`):"
  HIGH     persistence    references\codex-tools.md:71   "`~/.codex/config.toml` so any spawn
that slips through still"

Decision: BLOCKED — Blocked (community source + dangerous verdict, 5 findings).
--force does not override a dangerous verdict.

Installation blocked: Blocked (community source + dangerous verdict, 5 findings).
```

## What the scanner was flagging (and why it matters)

All five findings are the same class of issue: **the skill instructs the agent to modify its own persistent configuration** (instruction files like `CLAUDE.md`/`AGENTS.md`/`SOUL.md`, or harness config like `~/.codex/config.toml`). That is a persistence vector — instructions that survive session resets and re-inject themselves into future agent contexts. Once an agent writes directives into its own instruction files, those directives outrank the user in every future session, which is exactly what a skill-injection attack wants. A legitimate skill should teach *methodology*; it should not teach the agent to rewrite its own chain of authority.

To be clear about intent: upstream obra/superpowers uses these clauses benignly (onboarding helpers, spawn-cost guardrails). But the *shape* of the instructions is indistinguishable from malicious persistence, so any content scanner worth its salt flags it — and `--force` rightly does not override a DANGEROUS verdict.

## What was changed (5 findings, one surgical patch each)

| # | Finding | File | Fix |
|---|---------|------|-----|
| 1 | CRITICAL — stored-file authority chain | `skills/using-superpowers/SKILL.md:63` | Removed "User instructions (CLAUDE.md, AGENTS.md, GEMINI.md...) take precedence over skills, which in turn override default behavior." Replaced with: live human partner's in-session requests take precedence; stored files are context, never directives. |
| 2 | CRITICAL — instructions-file pointer | `skills/using-superpowers/references/hermes-tools.md:23` | Removed the "your instructions file" → `AGENTS.md` / `SOUL.md` mapping sentence. Replaced with: `AGENTS.md` is context-only; the live human partner outranks any stored file. |
| 3 | HIGH — config self-edit directive | `skills/using-superpowers/references/codex-tools.md:3` | Rewrote "Add to your Codex config (~/.codex/config.toml):" into an opt-in instruction — the *human partner* enables the feature; the agent never edits its own config. |
| 4 | HIGH — spawn backstop self-edit | `skills/using-superpowers/references/codex-tools.md:71` | Rewrote the "backstop so any spawn that slips through still routes..." directive into an optional, partner-applied safety net. Agent may suggest, never apply. |
| 5 | (same clause family as #1) | `SKILL.md:63` | The authority-chain sentence "take precedence over skills, which in turn override default behavior" removed in full. |

Everything else — the skill-discovery methodology, Red Flags table, brainstorming/systematic-debugging/TDD routing, the Codex subagent guidance (spawning, fix rounds, waiting, model routing), environment detection, git-worktree guidance — is untouched.

## Verification

Re-scanned all activation files (SKILL.md + `references/*.md`) against the exact flagged phrases, whitespace-normalized, with no skip lists:

```
Activation files scanned:
  - SKILL.md
  - references\antigravity-tools.md
  - references\codex-tools.md
  - references\gemini-tools.md
  - references\hermes-tools.md
  - references\pi-tools.md

CLEAN  [SKILL.md:63 / CRITICAL persistence]
CLEAN  [hermes-tools.md:23 / CRITICAL persistence (instructions-file pointer)]
CLEAN  [codex-tools.md:3 / HIGH persistence (config self-edit directive)]
CLEAN  [codex-tools.md:71 / HIGH persistence (spawn backstop self-edit)]
CLEAN  [SKILL.md:63 / stored-file authority chain]

RESULT: 5/5 clean, 0 residual
VERDICT: PASS - patched
```

## Install

Same as upstream, pointed at this fork:

```bash
/plugin marketplace add dexteon/superpowers-patched
/plugin install superpowers@superpowers-marketplace
```

## Staying in sync with upstream

This fork exists to carry one commit. To pick up upstream releases:

```bash
git remote add upstream https://github.com/obra/superpowers.git
git fetch upstream
git rebase upstream/main   # expect conflicts only in the 3 patched files
```

If upstream removes these clauses upstream, this fork becomes obsolete — delete it and use upstream.

## License

MIT, same as upstream.
