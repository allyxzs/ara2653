# Contributing to ARA 2653 — Seasons Chronicler · Plains

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of seasonal and phenology knowledge — rain turnings, frost, flowering, migration, fire and drought markers on plains — are especially welcome.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no accounts, trackers, analytics or network calls. Chronicle entries stay in browser storage.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits text in one language must update the other two in the same pull request, keeping meaning equivalent. Seasonal terms need care: local wind and season names (minuano, pampero, seca, águas) should be explained, not translated away.
- **Honesty:** a chronicle is observation, not forecast. Guidance for planting, burning or travel must point to official forecasts, fire bans and severe-weather warnings.
- **No build step:** plain HTML, CSS and JavaScript only.

## Running the tests
```bash
node tests/run.mjs
```
The suite checks that the page, the three READMEs, the banner and the workflows exist and stay consistent. It must pass before and after your change; CI runs the same command on every push and pull request.

## Making a change
1. Fork and branch from `main`, e.g. `fix/frost-marker-wording`.
2. Keep each commit focused, imperative messages: "Add burn-window chronicle steps".
3. Update `docs/guide.md` and `examples/scenarios.md` when advice changes.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Open a pull request in any of the three languages, describing what changed, why, and how you tested it.

## Style
- Dated, placed, observed: every marker example should say when and where.
- Concrete signs over abstractions: "frogs calling from new pans", not "wet season beginning".
- Metric units; state hemisphere when seasons are named, since plains span both.

## Reporting problems
Open an issue with language, browser, the entries you made, the agent's chronicle reading, and what the season actually did. Region matters enormously — include it.
