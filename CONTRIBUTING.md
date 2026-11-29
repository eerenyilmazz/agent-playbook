# Contributing

agent-playbook is proprietary software; see [`LICENSE`](LICENSE). Contributions are accepted only from people who have the owner's written permission. Pull requests from others are closed without review. Bug reports are welcome.

## Before you start

- Read [`README.md`](README.md), in particular *File format* and *Adding or changing a file*.
- Agents follow [`AGENTS.md`](AGENTS.md).

## Workflow

1. Branch from `main`: `docs/<scope>-<short-name>` or `feat/<short-name>`. `main` is protected: no direct pushes and no force pushes.
2. Edit following README → *Adding or changing a file*: one topic per file, English, tight bullets.
3. Run `python3 scripts/check.py` and commit the regenerated `INDEX.md`.
4. Open a pull request using the template. Write the title in Conventional Commits form, for example `docs(backend): add caching rules`.
5. CI (`check`) must pass and the code owner (@eerenyilmazz) must approve. Pull requests are squash-merged.

## What reviewers check

- No duplicated rule: link instead of copying.
- The `when:` trigger is specific enough for the loader to pick the file.
- Token budgets and ArkeLab limits pass (`check.py`).
- `review: expert-required` files: every fact has a source in `docs/compliance-sources.md`, and `status: approved` is set only with a named expert.
- Downstream impact: ArkeLab imports this repository, so renaming or moving a file changes its document identity there. Call this out in the pull request.

## Releases

Tag `main` as `vX.Y.Z` when ArkeLab should import a new version. Breaking structure changes (folder layout, frontmatter fields) bump MAJOR.

## Reporting bugs and vulnerabilities

- Wrong or outdated rules: open an issue using the bug report template and cite the source.
- Security problems: never in a public issue. Follow [`SECURITY.md`](SECURITY.md).
