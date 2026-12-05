# Working on Arbor

## One-time setup

```sh
brew bundle                              # installs everything in the Brewfile
git config core.hooksPath .githooks      # turns on the commit-msg check
```

Full machine setup: [docs/setup-mac.md](docs/setup-mac.md).

## Branches and pull requests

- `develop` is the integration branch. `main` only receives releases merged from `develop`.
- One roadmap task, one branch, one pull request into `develop`. Name branches after the stage and task: `feat/s1-exec-endpoint`, `docs/s0-gvisor-notes`.
- Pull requests say which roadmap task they close, how it was tested, and any numbers measured.

## Commit messages

- Imperative mood, under 72 characters for the first line: `Add exec endpoint with streaming output`.
- No AI attribution: no `Co-Authored-By` lines naming Claude or Anthropic and no "Generated with" notes. The commit-msg hook and the CI check reject them.

## Working habits

- **Write the hard parts yourself first** (YAML, the first controller, the snapshot logic), then ask Claude to review. Interviewers will ask about anything in this repo.
- **End every session by updating the tracker**: tick finished tasks, log hours and one line on what you learned, and add the PR link as the stage's evidence. Claude can do this if you ask.
- **Record decisions** in [docs/decisions.md](docs/decisions.md) when you choose one approach over another.
- **Record numbers** in [docs/benchmarks.md](docs/benchmarks.md) with the method, so they can be reproduced.
- **Keep GKE short**: create the cluster, run the demo or measurement, `terraform destroy` the same day, and log the spend. The budget is the $300 free credit.
- **Stay private**: no public endpoints, API keys for auth, nothing secret in git.
