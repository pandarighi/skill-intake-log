# Decision record: youtube-agent-skill

Intake issue: #2. Notes and results only — no upstream code in this repository, audited code never executed here.

- Source: https://github.com/jakeschincariol/youtube-agent-skill
- Approved SHA under review: a2feb2104981a375ffd4f87ee04f4f5344ac43c6
- License: MIT (retain copyright + permission notice in any copy)
- READ mode: all 24 text files read 2026-12-19; manual checklist clean (stdlib-only Python, no network/telemetry/secrets/hooks/eval/base64/hidden Unicode; README install-to-agent text ignored; no sponsor/referral/star text).
- SkillSpector: v2.14.0 pinned c41a67a6e4a1832d0af964e4880f3f930863f602, disposable environment, scan --no-llm --fail-on-incomplete, 24/24 files, 100% coverage, complete, score 0, LOW, 0 issues. Evidence, not verdict.
- Recommendation: TRIAL subset — yt-script, yt-package, yt-retention, yt-viral, yt-comment, yt-seo, plus yt-edit (parser dependency of retention.py). Indonesian fork of hookscore word lists/bands required before scores are meaningful for Bocil Kepo; formulas are written guidance until then. Heuristic limit: low score = revise, high score is not a hit guarantee.
- This skill does not publish/upload. WoopSocial intake is separate (issue #3); no social account linking approved by this record.

Owner merge of the PR containing this file = approval to implement the trial subset from the SHA above (hash-bound; updates are a new intake). No merge = no install.
