# Changelog

## 0.1.0 — 2026-08-16

First public release, extracted from a private user-scope skill after two
weeks of field use.

- `glm-run.sh` launcher: isolated `CRUSH_GLOBAL_CONFIG` directory per track,
  scratch data dir (keeps `.crush/` out of the edited tree), API key read
  from the user's crush config at load time only, `SESSION <id>` emitted for
  resume.
- `git-guard.sh` PreToolUse hook: blocks repository-state git and publishing
  `gh` verbs by parsing the command string (29 regression cases); read-only
  git stays open.
- Spec preamble §1–§11: the GLM-5.3 runtime delta (no images, hooks not
  flags, no sub-agents) plus evidence rules measured from delivered rounds —
  cold-start verification, numbers-carry-commands, quiet-machine
  attestation, recurrence-layer-as-file, artifact/code divergence detectors,
  tracker hygiene.
- SKILL.md: measured behavior profile, same-spec A/B findings vs a frontier
  arm (three spec-level rails), standalone-mode caveat, lead review
  checklist.
