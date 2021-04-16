RepoSense primarily uses GitHub Actions for continuous integration and testing. This page documents the various components that form part of the DevOps infrastructure that RepoSense uses.

## GitHub Actions

[GitHub Actions](https://docs.github.com/en/actions) is a platform that is used by RepoSense for running the test suite and is stored in `.github/workflows/`. The test suite comprises of:

- Unit tests (in `src/tests/`)
- System tests (in `src/systemtest/`)
- Frontend tests (in `frontend/cypress/tests/`)

### Continuous Integration

All three types of tests in the test suite are run in a single GitHub Actions workflow called "Continuous Integration". The steps are defined in [`integration.yml`](https://github.com/reposense/RepoSense/blob/master/.github/workflows/integration.yml) and are split into 3 types of jobs:

1. Ubuntu 16.04 JDK 8 (`ubuntu-1604`) - Runs both unit tests and system tests on JDK 1.8 running on Ubuntu 16.04 LTS. This job also produces a RepoSense report that is used for previews.
2. macOS 10.15 JDK 8 (`macos-1015`) - Runs both unit tests and system tests on JDK 1.8 running on macOS Catalina 10.15.
3. Cypress frontend tests (`cypress`) - Runs only the frontend tests on JDK 1.8 running on Ubuntu 18.04 LTS.

These jobs should be updated regularly whenever RepoSense supports newer versions of the Java Development Kit (JDK) as well as when new OS versions are made available. The list of supported OS versions are [available on the GitHub Docs website](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources). Frontend tests are run separately to take advantage of parallel jobs.

Some of the jobs execute some commands that are too complicated to be included in the workflow configuration files. Such commands are written in the form of a bash script and are located in the [`config/gh-actions`](https://github.com/reposense/RepoSense/tree/master/config/gh-actions) folder.

This workflow is run for both incoming pull requests to any branch as well as direct commits to any branch in the repository.

### Report and Documentation previews

For each pull request to any branch in the repository, a RepoSense report and the MarkBind documentation website is generated based on the code submitted in the pull request. This task is to facilitate pull request reviewers in being able to quickly preview how the RepoSense report and/or the documentation website will change after the pull request is merge.

Due to [security considerations in preventing pwn requests](https://securitylab.github.com/research/github-actions-preventing-pwn-requests), the deployment of the report and documentation previews are split across two workflows in [pull request #1411](https://github.com/reposense/RepoSense/pull/1411):

1. Surge.sh pending build (defined in [`pending.yml`](https://github.com/reposense/RepoSense/blob/master/.github/workflows/pending.yml)) - Used for gathering information about the pull request and update the pull request checklist to indicate that the previews are pending.
2. Surge.sh build preview (defined in [`surge.yml`](https://github.com/reposense/RepoSense/blob/master/.github/workflows/surge.yml)) - Used for actually deploying the RepoSense report and documentation website to Surge.sh and updating the pull request checklist to link to the preview websites.

The previews are recognised as GitHub deployments and are named `dashboard-$PRNUMBER` and `docs-$PRNUMBER`, where `$PRNUMBER` is the pull request number. Once a preview is ready, the reviewer would be able to click on "View deployment" or "Show environments" in the pull request to open the preview websites.

Both the "Surge.sh pending build" and "Continuous Integration" workflows produce an artifact respectively, which is then downloaded by the "Surge.sh build preview" workflow to be deployed to Surge.sh. Due to limitations in GitHub Actions in determining the workflow execution order, the "Surge.sh pending build" workflow is assumed to complete before the "Continuous Integration" workflow is completed.

This task is not performed on commits to the repository, as there is no need to do so.

### GitHub Pages

This task builds the MarkBind documentation website on every push to the `master` branch. The steps are defined in [`gh-pages.yml`](https://github.com/reposense/RepoSense/blob/master/.github/workflows/gh-pages.yml).

## Codecov

[Codecov](https://app.codecov.io/gh/reposense/RepoSense) is a platform for checking the code coverage status of the project and the pull request patch. It runs automatically on each pull request and the settings are located in [`codecov.yml`](https://github.com/reposense/RepoSense/blob/master/codecov.yml).

## Appveyor

[Appveyor](https://ci.appveyor.com/project/eugenepeh/reposense) is another platform used for running continuous integration tasks on both commits and pull requests, primarily used for running the test suite on the Windows platform. The settings are located in [`appveyor.yml`](https://github.com/reposense/RepoSense/blob/master/appveyor.yml).

## Surge.sh

Surge.sh is a platform for hosting the RepoSense report and documentation preview builds. The deployment is automatically performed by the "Surge.sh build preview" job using the [`deploy.sh`](https://github.com/reposense/RepoSense/blob/master/config/gh-actions/deploy.sh) script in the `config/gh-actions/` folder.

For authentication, two secrets are used in GitHub Actions:

1. `SURGE_LOGIN` - Holds the email address to use for the Surge.sh account
2. `SURGE_TOKEN` - Holds the secret account token generated for the above account (generated using `surge token`)

The `surge` command automatically detects the existence of these two environment variables and use them for authentication when deploying the RepoSense report and documentation build previews.

Currently, deployments are kept forever, even after the pull request is merged or closed. There is currently no existing functionality to automatically clean up deployments after they are no longer useful.