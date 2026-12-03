# Scriptorium

## Conventions

- **English only.** All written output: ADRs, docs, specs, tickets, commit messages, code comments, variable/function names. No exceptions.
- **Extremely concise.** Sacrifice grammar for concision. Fragments over sentences.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/). Subject line only by default; add a body paragraph only if the *why* isn't obvious, kept to 1-2 short lines.
- **Branches:** one per issue, `<type>/<issue-number>-<short-name>`, branched from up-to-date `main` and linked to its issue. Never commit to `main`. See `docs/agents/issue-tracker.md`.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for `Flows-git/Scriptorium`, managed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles use their default label names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
