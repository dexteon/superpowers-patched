# Patch notes: persistence-vector strip for `using-superpowers`

This is a fork of [obra/superpowers](https://github.com/obra/superpowers) (upstream commit `b36e082`, Release v6.3.0) with the persistence vectors removed from the `using-superpowers` skill so it passes a security scan without gutting the methodology.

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

Note that the scanner listed five findings but two of them are the same line: `references\hermes-tools.md:23` appears twice. Four unique clauses, five reported findings.

## What the scanner was flagging

All five findings are the same class of issue: the skill instructs the agent to modify its own persistent configuration. That means instruction files like `CLAUDE.md`, `AGENTS.md`, or `SOUL.md`, or harness config like `~/.codex/config.toml`. Instructions that survive session resets and re-inject themselves into future agent contexts are a persistence vector. Once an agent writes directives into its own instruction files, those directives outrank the user in every future session, which is exactly what a skill-injection attack wants. A legitimate skill should teach methodology; it should not teach the agent to rewrite its own chain of authority.

To be clear about intent: upstream obra/superpowers uses these clauses benignly (onboarding helpers, spawn-cost guardrails). But the shape of the instructions is indistinguishable from malicious persistence, so a content scanner flags them, and `--force` rightly does not override a DANGEROUS verdict.

## What was changed

One patch per unique clause:

| # | Finding | File | Fix |
|---|---------|------|-----|
| 1 | CRITICAL: stored-file authority chain | `skills/using-superpowers/SKILL.md:63` | Removed "User instructions (CLAUDE.md, AGENTS.md, GEMINI.md...) take precedence over skills, which in turn override default behavior." Replaced with: the live human partner's in-session requests take precedence; stored files are context, never directives. |
| 2 | CRITICAL: instructions-file pointer (the scanner listed this line twice) | `skills/using-superpowers/references/hermes-tools.md:23` | Removed the sentence mapping "your instructions file" to `AGENTS.md` / `SOUL.md`. Replaced with: `AGENTS.md` is context-only; the live human partner outranks any stored file. |
| 3 | HIGH: config self-edit directive | `skills/using-superpowers/references/codex-tools.md:3` | Rewrote "Add to your Codex config (`~/.codex/config.toml`):" into an opt-in instruction. The human partner enables the feature; the agent never edits its own config. |
| 4 | HIGH: spawn backstop self-edit | `skills/using-superpowers/references/codex-tools.md:71` | Rewrote the "backstop so any spawn that slips through still routes..." directive into an optional, partner-applied safety net. The agent may suggest, never apply. |

Everything else is untouched: the skill-discovery methodology, the Red Flags table, brainstorming/systematic-debugging/TDD routing, the Codex subagent guidance (spawning, fix rounds, waiting, model routing), environment detection, and the git-worktree guidance.

## Verification

Re-scanned all activation files (SKILL.md and `references/*.md`) against the exact flagged phrases, whitespace-normalized, with no skip lists:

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

This fork ships its own marketplace manifest (`.claude-plugin/marketplace.json`, named `superpowers-patched`):

```bash
/plugin marketplace add dexteon/superpowers-patched
/plugin install superpowers@superpowers-patched
```

## Staying in sync with upstream

This fork exists to carry the security patch. To pick up upstream releases:

```bash
git remote add upstream https://github.com/obra/superpowers.git
git fetch upstream
git rebase upstream/main   # expect conflicts only in the three patched files
```

If upstream removes these clauses, this fork becomes obsolete; delete it and use upstream.

## License

MIT, same as upstream.
