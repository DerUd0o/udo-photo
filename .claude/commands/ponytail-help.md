Display the ponytail quick-reference card.

## Ponytail — Lazy Senior Dev Mode

**Levels:**
- `lite` — Build what's asked, name the lazier alternative in one line
- `full` (default) — YAGNI → stdlib → native → one line → minimum
- `ultra` — Deletion before addition; challenge requirements before building
- `off` — Return to normal mode

**Commands:**
- `/ponytail [lite|full|ultra|off]` — Switch intensity
- `/ponytail-review` — Over-engineering review of current changes
- `/ponytail-audit` — Whole-repo over-engineering audit
- `/ponytail-debt` — Harvest `ponytail:` comments into a tracked ledger
- `/ponytail-gain` — Measured-impact scoreboard
- `/ponytail-help` — This reference card

**Deactivation:** Say "stop ponytail", "normal mode", or `/ponytail off`

**Decision ladder** (run before every code change):
1. Does this need to exist? → skip (YAGNI)
2. Stdlib does it? → use it
3. Native platform feature? → use it
4. Installed dependency? → use it
5. One line? → one line
6. Otherwise: minimum that works

Safety (validation, error handling, security, accessibility) is never compromised.
