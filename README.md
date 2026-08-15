# glm-delegate

**Your Claude session does the thinking. GLM-5.3 on a z.ai coding plan does the typing.**

[English](./README.md) | [한국어](./README.ko.md)

A Claude Code skill that turns **GLM-5.3** — the model on z.ai's coding plan — into a headless implementation sub-agent. The [crush CLI](https://github.com/charmbracelet/crush) is only the harness; the model is the point. The lead Claude session keeps the work where judgment matters — specs, diff review, gates, commits — and delegates implementation, mechanical edits, numeric harnesses and code investigation to GLM-5.3, where tokens are close to free on the coding plan.

It is not a wrapper; it is an operating manual with receipts. The behavior profile inside was measured on delivered rounds, including a same-spec A/B against a frontier (Opus) arm — where GLM-5.3 matched it on pattern discovery, premise correction and FAIL-first discipline, and lost on exactly three describable gaps that the skill now closes at the spec level. See [Does it hold up?](#does-it-hold-up).

## Install

From the plugin marketplace:

```
/plugin marketplace add midagedev/claude-glm-skill
/plugin install glm-delegate@claude-glm-skill
```

Or with the install script (preferred if you'll use a local overlay):

```bash
git clone https://github.com/midagedev/claude-glm-skill
cd claude-glm-skill
./install.sh            # user scope: ~/.claude/skills/glm-delegate/
./install.sh --project  # project scope: ./.claude/skills/glm-delegate/
```

You'll need [Claude Code](https://claude.com/claude-code) and the `crush` CLI configured with a `zai` provider key (a z.ai coding plan).

Pairs with [claude-grok-skill](https://github.com/midagedev/claude-grok-skill): when that skill is installed, its shared implementer preamble (investigate-first, FAIL-first, report format) is prepended and this skill ships only the GLM-specific delta. Standalone works too — your spec then carries the shared rules itself.

## What you get

- **A launcher** (`bin/glm-run.sh`) that runs GLM-5.3 headlessly with an isolated config: auto-approval without touching your `~/.config/crush`, session data kept out of the repo, the API key read at load time and never written anywhere.
- **A git guard** (`bin/git-guard.sh`, a crush `PreToolUse` hook) that blocks every repository-state mutation however it is spelled — `git -C … commit`, `env … git push`, `sudo git …`, chained mutations — while deliberately keeping read-only git open for investigation. Regression-tested at 29 cases.
- **A measured behavior profile** of GLM-5.3 as an implementer: what you can trust without spending spec budget (sound code, honest disclosure, premise correction) and the six failure modes that actually happened, each mapped to the preamble rule that now blocks it (cold-start verification, numbers-carry-commands, quiet-machine attestation, recurrence-layer-as-file, artifact/code divergence detectors, tracker hygiene).
- **A lead review checklist** — because a delegated "done" is not done until the lead re-reads the diff and re-runs the gates.

## The one hard limit

GLM-5.3 has `supports_attachments: false`: it **cannot see images**, and (measured, not assumed) it correctly says so instead of guessing. Route screenshot verdicts and style/look/UI-interaction authoring to a vision-capable agent; GLM-5.3 still does the numeric half of visual work — pixel-decoding scripts, capture harnesses, gates.

## Does it hold up?

Measured on delivered rounds in a real repo (Go + Svelte, gated CI), 2026-08:

- **Three solo rounds, all shipped**: a CLI/MCP warning feature, a store-level schema-divergence repair with a FAIL-first test, and a docs-contract CI gate — each landed on main after lead review with no rework.
- **Same-spec A/B vs an Opus subagent (N=3)**: parity on finding the right shared pattern (both arms independently invented the same AST-based test workaround), on catching wrong spec premises, and on FAIL-first evidence. The Opus arm won all three artifact picks on three specific gaps — second-order UI state interactions, choosing test-invocations over greps as evidence, and designing around a failure mode (SIGPIPE) rather than dodging it silently. The skill turns each gap into a spec requirement, which is exactly where a cheap-model pipeline wants its quality enforced.

The honest summary: **GLM-5.3 is a trustworthy implementation arm when the spec writes the contract down; the gaps live in the judgment the spec leaves open.**

## Local overlay

`references/local-overlay.md` in the installed skill is yours: site-local routing rules, model overrides, extra bans. `install.sh` preserves it across upgrades and never ships one.

## License

MIT
