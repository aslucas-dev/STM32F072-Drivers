# Contributing

Keep changes focused on the documented scope and distinguish implemented behavior from development objectives and possible future work.

## GitFlow

| Branch | Purpose | Integration |
| --- | --- | --- |
| `main` | Published versions | Receives releases and hotfixes |
| `develop` | Integration of ongoing work | Receives features, release changes, and hotfixes |
| `feature/*` | A focused implementation or documentation change | Created from and merged into `develop` |
| `release/*` | Version preparation and final corrections | Created from `develop`, merged into `main` and back into `develop` |
| `hotfix/*` | A correction to a published version | Created from `main`, merged into `main` and `develop`, or the active release branch when applicable |

1. Create a descriptive branch from the appropriate base.
2. Make focused commits and open a pull request to the appropriate target.
3. Describe the resulting behavior, validation performed, and remaining limitations.
4. Use a merge commit to preserve the branch history. Give new merge commits a Conventional Commit subject as well.
5. Remove completed feature branches after confirming their commits are integrated.

For a release, finalize its changelog entry, merge the release branch into `main`, and tag the resulting commit as `vX.Y.Z`. Merge the release branch back into `develop` before removing it. Keep the release description consistent with the documented validation status.

## Commit messages

Use the Conventional Commits format:

```text
type(optional-scope): short description
```

Examples:

```text
docs(readme): clarify project purpose and development principles
fix(usart): validate circular buffer configuration
test(pwm): cover frequency calculation boundaries
ci(build): add driver compilation checks
chore(release): prepare v0.1.0
chore(merge): integrate repository presentation into develop
```

Choose the type that describes the actual change. Use `!` or a `BREAKING CHANGE:` footer when a change breaks the public API. Preserve the published history; apply these conventions to new commits rather than rewriting older ones.

## Validation and documentation

- For documentation changes, check links, paths, API names, and consistency with the source.
- For code changes, record the checks actually performed and the toolchain or hardware used when relevant.
- When bench tests are performed, record the board/device, clock configuration, procedure, and observed results so they can be reproduced.
- Describe efficiency and memory usage as objectives unless measurements are available to support specific results.
- Keep future work separate from current functionality and avoid assigning delivery dates unless explicitly planned.

The repository currently has no standalone build or automated test workflow. Do not report compilation, functional correctness, or performance validation without corresponding evidence.
