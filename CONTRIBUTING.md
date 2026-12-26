# Contributing to modelith

Thanks for your interest in contributing! modelith is released under the
Apache 2.0 license. See the [README](./README.md) and [`docs/`](./docs/) for
what the tool does, and [`CLAUDE.md`](./CLAUDE.md) for repository layout and
conventions you should know before making structural changes (the example
fixture, schema/struct sync, and docs numbering rules all have CI checks
behind them).

## Code of conduct

This project adheres to the [Contributor Covenant](./CODE_OF_CONDUCT.md). By
participating, you're expected to uphold it. Report unacceptable behavior to
[code-of-conduct@stacklok.com](mailto:code-of-conduct@stacklok.com).

## Reporting security vulnerabilities

Please don't report security vulnerabilities using GitHub issues. Instead,
follow the process in [`SECURITY.md`](./SECURITY.md).

## Developer Certificate of Origin (DCO)

All commits must include a `Signed-off-by` trailer certifying that you agree to
the [Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/)
and have the right to submit the code under this project's open source license.

### Signing off commits

Add the `-s` (or `--signoff`) flag when committing:

```sh
git commit -s -m "feat: add example"
```

Git appends a trailer using your configured `user.name` and `user.email`:

```text
Signed-off-by: Jane Doe <jane@example.org>
```

GitHub private `users.noreply.github.com` addresses are accepted as long as the
name and email in `Signed-off-by` match the commit author or committer. Commits
made through the GitHub web UI are signed off automatically.

### Fixing commits that failed the DCO check

If you forgot `-s` on your most recent commit:

```sh
git commit --amend --no-edit --signoff
git push --force-with-lease
```

If multiple commits on your branch are missing a sign-off (replace `N` with the
number of commits on your branch):

```sh
git rebase --signoff HEAD~N
git push --force-with-lease
```

## How to contribute

Use [GitHub Issues](https://github.com/stacklok/modelith/issues) for bugs and
feature requests. For small, obvious fixes, feel free to just open a pull
request directly.

## Pull request process

- All commits must include a `Signed-off-by` trailer certifying the
  [Developer Certificate of Origin (DCO)](#developer-certificate-of-origin-dco). Use `git commit -s`.
- Fork the repo, branch, and make your changes.
- Run `task check` before pushing — it runs the same checks as CI
  (vet, staticcheck, tests, model lint, render-check) plus local plugin
  validation. See [`docs/09-local-development.md`](./docs/09-local-development.md).
- Follow the commit message guidelines below.
- Open a PR; ensure CI passes.
- PRs are squash-merged.

## Commit message guidelines

We follow the conventions from
[Chris Beams' "How to Write a Git Commit Message"](https://chris.beams.io/posts/git-commit/):

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Use the body to explain what and why, not how
