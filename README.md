# actions

This repository provides reusable GitHub Actions and workflow files that you can copy into your own repository.

- `activate-workflows`: Re-enable workflows that GitHub disabled due to inactivity.
- `perform-checks`: Run a configurable test command for pull requests and merge queues.
- `publish-package`: Build and push container images to a registry when a version tag is pushed.
- `update-dependencies`: Use [Renovate](https://github.com/renovatebot/renovate) to open and update dependency pull requests, with shared defaults in [renovate-base.json5](https://raw.githubusercontent.com/nedix/actions/main/renovate-base.json5).


## Getting started

1. Start out by copying `.github/workflows/*` to your repository.
1. Create [secrets](#secrets) containing GitHub app credentials or a personal access token.
1. Import the [rulesets](#rulesets) that protect the branches the workflows run on.


## Setup

### App permissions

1. Create a [GitHub App](https://github.com/settings/apps/new) in the developer settings.
1. Disable **Webhook**.
1. Under **Repository permissions**, grant the permissions listed below.
1. For organization-owned repositories, also grant **Members: Read-only** under **Organization permissions**, as documented in [Renovate's GitHub authentication guidance](https://docs.renovatebot.com/modules/platform/github/#authentication).
1. Install the app and give it access to the repository that runs the workflows.
1. In the app's settings, find the **App ID** and generate a private key (`.pem` file).
1. In the repository, navigate to **Settings > Secrets and variables > Actions** and add two repository secrets:
   - `GH_APP_ID`: The App ID.
   - `GH_APP_PEM`: The contents of the private key file.

| **Permission**    | **Access**     | **Purpose**                                                            |
|-------------------|----------------|------------------------------------------------------------------------|
| Actions           | Read and write | List and re-enable inactive workflows.                                 |
| Administration    | Read-only      | Read branch-protection settings for Renovate.                          |
| Checks            | Read and write | Read and report check results for Renovate's merge decisions.          |
| Commit statuses   | Read and write | Read and report Renovate commit statuses.                              |
| Contents          | Read and write | Push Renovate branches and create version tags.                        |
| Dependabot alerts | Read-only      | Read Dependabot alerts for Renovate security updates, if enabled.      |
| Issues            | Read and write | Create and update Renovate issues, including the Dependency Dashboard. |
| Merge queues      | Read and write | Only if Renovate adds pull requests to a merge queue.                  |
| Metadata          | Read-only      | Read repository metadata (automatically granted).                      |
| Pull requests     | Read and write | Open, update, and merge dependency pull requests.                      |
| Workflows         | Read and write | Update dependencies in `.github/workflows/`.                           |


### PAT permissions

1. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) in the developer settings.
1. Under **Resource owner**, choose the account or organization that owns the repository.
1. Under **Repository access**, choose **Only select repositories** or **All repositories**.
1. Under **Permissions** in the **Repositories** section, click **Add permissions** and use the table below.
1. For organization-owned repositories, also grant **Members: Read-only** under **Organization permissions**, as listed in [Renovate's fine-grained token permissions](https://docs.renovatebot.com/modules/platform/github/#running-using-a-fine-grained-token).
1. Press **Generate token**.
1. In the repository, navigate to **Settings > Secrets and variables > Actions** and add the token as a repository secret named `GH_PAT`.

| **Permission**    | **Access**     | **Purpose**                                                            |
|-------------------|----------------|------------------------------------------------------------------------|
| Actions           | Read and write | List and re-enable inactive workflows.                                 |
| Commit statuses   | Read and write | Read and report Renovate commit statuses.                              |
| Contents          | Read and write | Push Renovate branches and create version tags.                        |
| Dependabot alerts | Read-only      | Read Dependabot alerts for Renovate security updates, if enabled.      |
| Issues            | Read and write | Create and update Renovate issues, including the Dependency Dashboard. |
| Merge queues      | Read and write | Only if Renovate adds pull requests to a merge queue.                  |
| Metadata          | Read-only      | Read repository metadata (automatically granted).                      |
| Pull requests     | Read and write | Open, update, and merge dependency pull requests.                      |
| Workflows         | Read and write | Update dependencies in `.github/workflows/`.                           |


### Policies

A policy is needed because the `update-dependencies` workflow uses the `pull_request_target` event.

1. In the repository, navigate to **Settings > Actions > Policies.**
1. Press **New policy**.
1. Name the new policy `update-dependencies`.
1. Add workflow target `.github/workflows/update-dependencies.yml`.
1. Restrict events to `pull_request_target`, `merge_group`, `schedule` and `workflow_dispatch`.
1. Press **create**.


## Rulesets

Each file in `.github/rulesets/` is a repository ruleset in the import format.

| **File**                                                                                                                 | **Purpose**                                                                       |
|--------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [run-checks-ruleset.json](https://raw.githubusercontent.com/nedix/actions/main/.github/rulesets/run-checks-ruleset.json) | Requires the `Run checks` status check on `main` before a pull request can merge. |

1. Download a file from the table with whichever tool you prefer.
1. In the repository, navigate to **Settings > Rulesets**.
1. Press **New ruleset**
1. Press **Import a ruleset**.
1. Select the downloaded JSON file.
1. Press **Create**.


### Secrets

| **Name**          | **Purpose**           | **Default**       | **Required**      |
|-------------------|-----------------------|-------------------|-------------------|
| GH_PAT            | GitHub authentication |                   | Without GH_APP_ID |
| GH_APP_ID         | GitHub authentication |                   | Without GH_PAT    |
| GH_APP_PEM        | GitHub authentication |                   | With GH_APP_ID    |
| REGISTRY_DOMAIN   | Package publication   | 'ghcr.io'         | No                |
| REGISTRY_PATH     | Package publication   | github.repository | No                |
| REGISTRY_USERNAME | Package publication   | github.author     | No                |
| REGISTRY_PASSWORD | Package publication   | github.token      | No                |
