# Branching and commit rules

## Branches

| Branch | Purpose | Created from | Merges into | Merge method |
|---|---|---|---|---|
| `main` | Released, stable | - | - | - |
| `dev` | Integration | `main` | `main` (release PR) | merge commit |
| `feature/<name>` | One feature | `dev` | `dev` | squash |
| `fix/<name>` | Non-urgent bug | `dev` | `dev` | squash |
| `hotfix/<name>` | Production bug | `main` | `main`, then `main` into `dev` | merge commit |

## Rules

- No direct push, force push or deletion on `main` and `dev`; changes go through a pull request (enforced by GitHub rulesets).
- Resolve all review conversations before merging.
- Branch names are lowercase kebab-case.
- Update your branch from `dev` before opening a pull request.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/), in English: `type(scope): summary`, with `type` one of `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

## Daily flow

```sh
git switch feature/<name>
git pull
git merge origin/dev
# work, commit
git push
# open a pull request into dev
```

Delete the branch after its pull request is merged.
