# Contributing to ARA 2745 — Tracker · Bees

Thank you for improving this local-first, trilingual (EN/PT/ES) bee Tracker agent. Contributions should help people observe bees carefully, record honestly and disturb colonies as little as possible.

## Before you change anything
- Open `index.html` in a browser and try the page in English, Portuguese and Spanish.
- Read `docs/guide.md` and `examples/scenarios.md` so new text matches the Tracker workflow: fixed observation points, timed counts, pollen colours, flight directions and conservative identification.
- Keep the project local-first: no accounts, trackers, external fonts, analytics or network calls for core features. Notes belong on the user's device unless they deliberately export them.

## Making a change
1. Keep each change focused: one fix, one translation improvement or one new scenario per commit/pull request.
2. **i18n parity is mandatory.** Any user-visible string added or changed in one language must be added or changed in all three (EN, PT-BR, ES) in the same change. Check `README.md`, `README.pt-BR.md` and `README.es.md` stay equivalent too.
3. Prefer plain HTML/CSS/JavaScript already used by the page; avoid new dependencies and build steps.
4. Write bee guidance that is safe and ethical: observe from the side of flight lines, never open wild nests, do not publish exact vulnerable nest locations, and warn about sting allergy where relevant.
5. Mark illustrative counts and places as examples; never present invented records as real observations.

## Tests
Run the test suite before submitting:

```bash
node tests/run.mjs
```

All checks must pass. The tests verify required files (including `docs/banner.svg` and `tests/run.mjs`), trilingual content and basic page structure. If you add a required file or a new language string, extend `tests/run.mjs` in the same change.

## Commit messages
Use a short imperative summary, for example `Add pollen-colour field to tracker summary` or `Fix Spanish label for flight-line count`. Explain *why* in the body when the reason is not obvious.

## Reporting problems
Describe the browser, language selected, steps to reproduce, what you expected and what happened. For content corrections, cite the bee behaviour or identification trait involved so reviewers can verify without guessing.
