# Intake decision: dev_method (trial dengan adaptasi orisinal)

Notes-only decision record for intake issue #8. No upstream or
third-party skill code is committed in this repository, and no audited
code was executed here.

## Evidence

- Source: dev_method candidate received from Asashi's Muse via Muse
  Network, claimed original adaptation of a subset of obra/superpowers
  patterns at pinned commit 522986dabe61efd8bee711a6ffe30df679cf6195.
- Package zip SHA-256:
  fba28715b2c567f998264461de2882ef85a9a49dd59c0b10f46f8c3c1cd2daf0
  (3 text files only; no scripts, installer, binary, hook, MCP,
  telemetry, or credential request).
- READ mode complete; manual checklist recorded in issue #8.
- SkillSpector (disposable environment, pinned, --no-llm): score 0,
  severity LOW, recommendation SAFE, 0 issues, analysis complete,
  coverage 100%. Full result commented on issue #8. Evidence, not
  verdict.
- Upstream license verified 2026-12-22 from the LICENSE file at the
  pinned commit itself: MIT License, Copyright (c) 2025 Jesse Vincent
  (LICENSE blob abf0390320aa14406af7a520b9b0739fdda9bf08). MIT
  attribution must accompany any shared copy.

## Decision proposed

Owner decision 2026-12-22: trial dev_method with an original
adaptation for Arighi (not a raw copy): approval gates renamed to
Arighi, local skill references adjusted, five method parts kept
(brainstorm before building, bite-sized implementation plans,
systematic debugging, test-first for risky logic, verification before
claiming completion).

Trial boundaries:

- Arighi's explicit approval stays above the method for commit, push,
  merge, deploy, install, external sends, and schedule/access changes.
- No global hook, no invoke obligation, no autonomous long-running
  workflow, no automatic commits, no mandatory worktree.
- Rollback = delete the trial skill folder; nothing else is left
  behind.
- Upstream pattern updates = a new full intake, not a silent update.

## Gate

Install happens only after the owner merges this PR. No merge = no
install. Internal staging paths are [REDACTED].
