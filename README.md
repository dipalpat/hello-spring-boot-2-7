# hello-spring-boot-2-7

A small Spring Boot application, based on open-source Spring Boot **2.7.18**, used to demonstrate how easy it can be to upgrade a Spring Boot application to a new version.

## Goal of the demo

Show that moving an application from Spring Boot 2.7 to 3.5 and then 4.1 does not have to be a big-bang rewrite. With Application Advisor:

- the upgrade is planned for you (`upgrade-plan get`),
- each step is applied as an automated, reviewable **pull request**,
- steps can be squashed into a few PRs of whatever size suits you, and
- the results show up in TrueSource Hub (Spring Insights) after every step.

## The flow

![Demo flow](docs/demo-flow.png)

| # | Step | Command |
|---|------|---------|
| 1 | Baseline: publish the build config of the app on open-source Spring Boot 2.7.18 | `advisor build-config publish` |
| 2 | Patch to the latest 2.7.x release | `advisor patch apply --push` |
| 3 | Review the upgrade plan | `advisor upgrade-plan get` |
| 4 | Upgrade to Spring Boot 3.5 (first 8 plan steps, squashed) | `advisor upgrade-plan apply --squash 8 --push` |
| 5 | Upgrade to Spring Boot 4.1 (next 2 plan steps, squashed) | `advisor upgrade-plan apply --squash 2 --push` |

Every `apply` opens a pull request. The demo merges it, resets the local clone to the merged branch, and re-publishes the build config to TrueSource Hub.

## Running the demo

The demo is scripted with [demo-magic](https://github.com/paxtonhare/demo-magic):

```sh
./demo.sh        # typed-out commands; press Enter to advance each step
./demo.sh -n     # no simulated typing
```

`demo.sh` downloads `demo-magic.sh` next to itself on first run (it is git-ignored).

### Prerequisites

- The `advisor` (Application Advisor) CLI, logged in to TrueSource Hub
- [SDKMAN](https://sdkman.io/) (the script runs `sdk env install` to get the JDK from `.sdkmanrc`)
- `git` with SSH access to GitHub
- [`gh`](https://cli.github.com/), authenticated against github.com (`gh auth login -h github.com`)
- `curl`

### What the script touches

- It clones the repo into a **temporary directory**, which is deleted when the script exits.
- It creates and pushes a throwaway branch, `demo/advisor-<timestamp>`, so `main` is never modified.
- Advisor opens pull requests against that branch, and the script merges them with `gh pr merge`.
- At the end, the demo branch is deleted from `origin`.

Each run leaves its merged pull requests in the repository's history.
