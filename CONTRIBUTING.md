# Contributing to dotfiles

Thanks for your interest in dotfiles! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

These are personal dotfiles, so most changes are made by the owner. Issues and suggestions are welcome, and small fixes (bugs in the scripts, typos, broken links) are welcome too. Please never include secrets or work-related config: this repo is public.

## Development

Tools for working on the repo are pinned in the root `mise.toml` (gitleaks, lefthook, shellcheck).

```sh
mise install        # installs the tools and the lefthook pre-commit hook
mise run check      # gitleaks secret scan + shellcheck on install.sh and the mise tasks
mise run plan       # show what `mise bootstrap` would change on this machine
```

The pre-commit hook (`lefthook.yml`) runs gitleaks and shellcheck on staged files. There is no CI, so please run `mise run check` before opening a PR.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
