# Contributing

Thank you for helping improve **rnokpp**! 💙

Bug reports, feature ideas, documentation fixes and pull requests are all welcome.
This guide keeps code review quick for everyone.

## Reporting issues

- Search [existing issues](https://github.com/fre5h/rnokpp/issues) first, so the same problem is not filed twice.
- Include the Go version (`go version`), the library version, and a minimal code snippet that reproduces the problem.
- If an RNOKPP value is involved, use a generated one rather than a real person's number.

## Development setup

Requirements: **Go 1.20 or newer** and, optionally, [golangci-lint](https://golangci-lint.run/welcome/install/).

```bash
git clone https://github.com/<your-username>/rnokpp.git
cd rnokpp
git remote add upstream https://github.com/fre5h/rnokpp.git
go mod download
```

## Before you open a pull request

Run the same checks CI runs:

```bash
go build ./...
go test -race -cover ./...
golangci-lint run
```

Make sure that:

- [ ] all tests pass and the linter reports no issues;
- [ ] new or changed behaviour is covered by unit tests;
- [ ] exported identifiers have doc comments, and the `README.md` is updated if the public API changes;
- [ ] the code is formatted with `gofmt` (or `goimports`).

## Pull request workflow

1. Fork the repository and create a branch from `main`, for example `fix/gender-check` or `feat/new-helper`.
2. Keep each pull request focused on one change.
3. Write clear commit messages. [Conventional Commits](https://www.conventionalcommits.org/) are encouraged, for example
   `feat: add birth date validation` or `fix: handle leading zeros`.
4. Rebase on the latest `main` before submitting:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```
5. Open the pull request with a short description of **what** changed and **why**, and link related issues
   (`Closes #123`).

A maintainer may ask you to squash commits so the history stays clean (no `fix tests`, `fix 2`, `fix 3`).

## License

By contributing, you agree that your contributions will be licensed under the project's [LICENSE](../LICENSE).

Thank you! 💙💛
