# Agent notes for nodejs-goof

This repository is a fork of snyk-labs/nodejs-goof, a deliberately vulnerable Node.js app used to demo dependency remediation. The default branch is `main`. It is protected: every change goes through a pull request, and the `test` check (`.github/workflows/factory-demo-ci.yml`) must pass before merging. No approving review is required in GitHub, because a person approves each merge in Factory.

## GitHub access

- Use the GitHub CLI (`gh`) login on this machine for everything. Never ask for, print or save a token.
- Read a Dependabot alert with `gh api repos/factory-callum/nodejs-goof/dependabot/alerts/<number>`.

## Where to work

- Every task works in its own fresh clone: `gh repo clone factory-callum/nodejs-goof ~/factory-cve-demo/work/<task-id>`, using the task's id (such as `TASK-4`). Never reuse another task's clone or the main checkout: all agents run on the same laptop.
- After cloning, run `gh repo set-default factory-callum/nodejs-goof`.

## Validating a change

- Don't run `npm test`. It runs `snyk test`, which needs the Snyk CLI and a Snyk login.
- Run the same commands as the CI check, in this order:
  1. `npm ci --ignore-scripts --no-audit --no-fund`
  2. `npm ls --omit=dev --depth=0`
  3. `node --check` on `app.js`, `mongoose-db.js`, `typeorm-db.js` and each `routes/*.js` file.

## Pull requests

- Open pull requests only on `factory-callum/nodejs-goof`, with base `main`. Always pass `--repo factory-callum/nodejs-goof` to `gh pr` commands.
- Never push, open a pull request or issue, or write anything else to `snyk-labs/nodejs-goof` or any repository under `snyk-labs`.
- Never merge with an admin override, and never disable or weaken checks or branch protection.
