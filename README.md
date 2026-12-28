# Incident Command Starter

Free MIT starter from On-Call & Incident Command Kit.
Use it when an incident has already started and you need a one-page response card, a short severity table, a blank postmortem, and one synthetic timeline.

This repository contains **only** the free starter. Paid Standard and Pro files, commercial licenses, scripts, and ZIP archives are not included.

**Need role sheets, communication templates, and a timeline spreadsheet?** Standard ($29) and Pro ($39) are on Gumroad: [On-Call & Incident Command Kit](https://grokbotuser62.gumroad.com/l/oncall-incident-command-kit).

## What this starter includes

- `LICENSE` — MIT
- `README.md` — this file
- `first-10-minutes-card.md` — first 10 minutes response card
- `severity-levels-short.md` — SEV1–SEV4 short table
- `postmortem-template.md` — blank postmortem template
- `examples/synthetic-timeline-01.md` — synthetic incident timeline

## How to use it

1. Open `first-10-minutes-card.md` and start the timeline with UTC times.
2. Pick a working severity from `severity-levels-short.md`.
3. After the incident, copy `postmortem-template.md` and compare the timeline shape with `examples/synthetic-timeline-01.md`.

Use role names only: Incident Commander, Ops, Comms, Scribe.
Do not paste secrets or webhook URLs into incident notes.

## Free vs paid kits

| Capability | Free MIT starter | Paid Standard / Pro |
| --- | --- | --- |
| First 10 minutes response card, short SEV1–SEV4 table, blank postmortem template, synthetic timeline | Yes | Not listed in this README |
| Role sheets, communication templates, timeline spreadsheet | No | Yes |
| Local scripts that turn a timeline into a postmortem draft | No | Yes |
| License | MIT | Commercial (not included here) |

## Paid kits

Standard ($29) and Pro ($39) add role sheets, communication templates, a timeline spreadsheet, and local scripts that turn a timeline into a postmortem draft.
Product page: https://grokbotuser62.gumroad.com/l/oncall-incident-command-kit

## Related tools

Prevent incidents before release: Release Gate & Rollback Kit checks release risk before you ship. Get both developer tools together in the Developer Safety Pair.

- Release Gate & Rollback Kit: https://grokbotuser62.gumroad.com/l/release-gate-rollback-kit
- Developer Safety Pair: https://grokbotuser62.gumroad.com/l/developer-safety-pair
- AI Coding Guardrails Kit: https://grokbotuser62.gumroad.com/l/ai-coding-guardrails-kit

Free starters in the ops and reliability set:

- [Database Incident Runbook Kit (free starter)](https://github.com/a6304212002/db-incident-starter): free MIT starter with a first-10-minutes triage card and one small read-only quick-health SQL check each for PostgreSQL and MySQL.
- [Git Disaster Recovery Kit (free starter)](https://github.com/a6304212002/git-recovery-starter): free MIT starter with a read-only snapshot script and a recovery command card for the first hour after losing work in Git.
- [Release Gate & Rollback Kit (free starter)](https://github.com/a6304212002/release-gate-starter): free offline MIT starter for a local pre-release check and a short rollback plan template.
- [AI Coding Guardrails Kit (free starter)](https://github.com/a6304212002/agent-guardrails-starter): free MIT starter with plain-text AI coding guardrail rules and a zero-dependency Python pre-commit checker.

## Support

Contact the seller through the Gumroad product page or your Gumroad receipt.

## License

MIT. See `LICENSE`.

## Related Field Guides & Companion Kits

- [On-call incident command first 10 minutes: field guide](https://github.com/a6304212002/dev-incident-tools/blob/main/guides/03-oncall-incident-command-first-10-min.md)
- [All field guides](https://github.com/a6304212002/dev-incident-tools/tree/main/guides)
- [SRE Incident 3-Pack (companion kit bundle)](https://grokbotuser62.gumroad.com/l/sre-incident-3-pack?utm_source=github&utm_medium=readme&utm_campaign=incident_command_starter)
