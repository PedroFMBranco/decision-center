# Contributing

Thanks for helping. This is a small project with one maintainer, so focused changes are the easiest to review.

## Reporting a bug

Open an issue and include your operating system, Node version, tmux version, which tool the session ran in (Claude Code or Codex) and what you saw.

## Suggesting a change

For anything bigger than a small fix, open an issue first so we can agree on the approach before you write code.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep the pull request to one change, and add or update tests where there are any.
3. Run the checks:

```sh
npm ci
npm test
```

This needs Node 22 or later and tmux. `npm test` type-checks, runs the tests and checks the bundle.

4. Say in the pull request what changed and why.

By contributing, you agree that your work is released under this repository's license (MIT, see [LICENSE](LICENSE)).

## Security

Please don't open a public issue for a security problem. Report it privately: on this repository's **Security** tab, choose **Report a vulnerability**, and say how to reproduce it.

## Code of conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
