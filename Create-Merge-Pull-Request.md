This workflow is used to open a pull request on the upstream of a repository belonging the Bonita platform lifecycle.

## Prerequisites

The opened pull request will use the auto merge feature which have some requirement:
* It must be enabled in the repository settings.
* It is required to configure branch protection and required checks to ensure that the pull request is valid before the automatic merge.

In addition, as this workflow create a pull request from an action, the `Allow GitHub Actions to create and approve pull requests` settings must be enabled in repository settings.

Check that a `automerge` label exists in the repository, create it otherwise. You may add additional labels if needed or use different label than `automerge`. For consistency across the organization, we recommend using at least `automerge` label.

## Usage

```yaml
name: Create Merge Pull Request Upstream

on:
  workflow_dispatch: 
  push:
    branches: 
      - '[0-9]+.[0-9]+.x'
      - 'master'
      - 'release-*'

jobs:
  create-merge-pr:
    uses: bonitasoft/github-workflows/.github/workflows/_reusable_create_merge_pr.yml@main
    secrets: inherit
    with:
      labels: automerge # default value, can be a comma separated list
```
**NOTE**: The branches list have to be maintained properly when support versions are removed or added. It is sadly currently not possible to use a variables at this location yet.

## Contributors

[@rbioteau](https://github.com/rbioteau)
