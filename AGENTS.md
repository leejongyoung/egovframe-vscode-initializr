# Fork collaboration: eGovFrame VS Code Initializr

This file governs work in `leejongyoung/egovframe-vscode-initializr`. It is
fork-only and must be excluded from submissions to
`eGovFramework/egovframe-vscode-initializr`.

## Branches and review

- `main` mirrors upstream `main` byte for byte. Never commit to it directly.
  `.github/workflows/sync-upstream-main.yml` fast-forwards it daily and on
  manual dispatch. A non-fast-forward fails without force-pushing.
- `work` is this fork's default integration branch. Fork-only automation and
  guidance live here. Start upstream-bound topics from current `main`; start
  fork-infrastructure topics from `work`. Open fork PRs against `work`, run
  checks, and review before considering an upstream submission.
- `main` and numeric `x.y.x` release branches are mirrored. `legacy` preserves the previous fork's `work`;
  `legacy/heads/*` and `legacy/tags/*` tags preserve its other branches and
  releases. Use the [legacy records](https://github.com/leejongyoung/egovframe-vscode-initializr/tree/legacy-records)
  for pre-migration issues, PRs and comments. Do not merge either archive
  branch into `work` or `main`.

The fork CI runs root and Webview tests, type checking, lint, and the
production build on `work` PRs and pushes using `.nvmrc`. It is a code build,
not an Extension Development Host UI test. A UI change still needs manual
F5 verification and screenshots or a reproducible observation.

## Upstream submission

Run from a full clone. Start with a fork issue, reference it in the fork PR body, and merge into `work` after review. Preview only the selected PRs (repeat `--pr` to batch):

```sh
scripts/open_upstream_pr.sh work main --pr "$PR" --issue "$ISSUE" --title "$TITLE" --body-file /path/to/body.md
```

Review the diff against the current upstream base, then add `--publish` to create a new submission. The pinned [shared policy](https://github.com/leejongyoung/egovframe-docs/blob/4b1a7b774dd30bb1f3203733e887090ff9a41a4a/scripts/submission_policy.py) excludes fork automation and assistant files. Never publish directly from `work` or update an existing PR head. Only `upstream-submit`, `upstream-submit-<id>` and `upstream-submit/<id>` are submission heads. The [daily monitor](https://github.com/leejongyoung/egovframe-vscode-initializr/issues/2) checks our open PR heads and changed paths.

Opening a PR, marking it ready, passing CI, and merging are separate events.
Record version or branch dependencies and required merge order in PR bodies.
Only upstream maintainers can merge there.

## Issues and project

File issues for verified findings with reproduction steps or command output.
Use a `type:*` and `area:*` label, a fitting milestone, and the
[contribution roadmap](https://github.com/users/leejongyoung/projects/4).
The upstream issue templates still apply their default `bug`/`enhancement`
labels, so keep those as well when a template uses them. Check an issue box
only after a specific commit implements it. Link full upstream PR URLs,
identify closed or superseded PRs, and close the issue only after all work
and upstream merges are complete. A fork PR alone does not close an
upstream-bound task.

## Repository-specific verification

- Follow `CONTRIBUTING.md` and `.github/PULL_REQUEST_TEMPLATE.md` for
  upstream contribution format. Use the Node.js version in `.nvmrc`.
- Run `npm ci` at the root and in `webview-ui`, then `npm test` in both,
  followed by `npm run package` at the root. The root package script checks
  types, builds the Webview, lints, and bundles the extension.
- Keep Git LFS assets intact, particularly `templates/projects/examples/*.zip`.
  A normal pointer file is not a usable project template.
- This repository is a VS Code extension; there is no Hugo or GitHub Pages
  preview. Use the built extension and Extension Development Host for UI and
  template behavior checks.
