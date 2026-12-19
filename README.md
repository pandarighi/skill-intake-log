# skill-intake-log

Intake records, scan reports, and decision-record PRs for third-party skills and services evaluated for Muse.

Rules (owner, 2026-12-19):
- One issue per intake: `intake: <skill-name>`. No gate labels.
- Only results and notes live here. Audited skill code is never executed here and upstream skill code is never committed here.
- SkillSpector runs per intake in a disposable environment; its report is evidence, not a verdict.
- Owner merges the decision-record PR. No merge = no install/connect.
- No secrets, tokens, cookies, or internal file paths in issues or PRs; redact as [REDACTED].
