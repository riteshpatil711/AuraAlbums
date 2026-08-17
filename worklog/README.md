# Work log

Mandatory. A day without a log is a day that did not happen.

```
worklog/
├─ daily/YYYY-MM-DD.md          one per working day — use TEMPLATE-daily.md
├─ weekly/YYYY-Www.md           one per week — use TEMPLATE-weekly.md
├─ evidence/YYYY-MM-DD/         raw command output. Never summarised, never edited
├─ proposals/                   spec-change proposals — never edit docs/ directly
├─ spikes/                      spike reports U1–U9
├─ decisions/                   ADR-NNN-<slug>.md
└─ incidents/                   every crash and every instance of lost work
```

## The one rule

**Every claim is accompanied by the raw output of a command that could have
failed.** Output goes in `evidence/`, unedited. The log links to it.

If a check would pass whether or not the work was done, it is not evidence.

"Not verified" is an acceptable status. A fabricated pass is not — every claim
in these logs will be independently re-run.
