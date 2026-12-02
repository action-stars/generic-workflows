# Action Stars Generic Workflows for GitHub Actions

![GitHub Release (latest SemVer)](https://img.shields.io/github/v/release/action-stars/generic-workflows?sort=semver)
![Validate](https://github.com/action-stars/generic-workflows/actions/workflows/_validate.yaml/badge.svg?branch=main)

The following GitHub Actions workflows are provided by this repository:

- [Dependabot Changelog](#dependabot-changelog-workflow-dependabot-changelogyaml)
- [Publish Release](#publish-release-workflow-publish-releaseyaml)
- [OSSF Scorecard](#ossf-scorecard-workflow-scorecardyaml)
- [Validate GitHub Action](#validate-github-action-workflow-validate-gh-actionyaml)
- [Validate GitHub Workflows](#validate-github-workflows-workflow-validate-gh-workflowsyaml)

## Dependabot Changelog Workflow (_dependabot-changelog.yaml_)

This GitHub Actions workflow generates a changelog for Dependabot.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/generic-workflows/.github/workflows/dependabot-changelog.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      contents: read
      id-token: write
```

<!-- actdocs:start:dependabot-changelog -->
### Permissions

| Scope | Access |
| :--- | :---- |
| contents | read |
| id-token | write |

<!-- actdocs:end:dependabot-changelog -->

## Publish Release Workflow (_publish-release.yaml_)

This GitHub Actions workflow publishes a release.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/generic-workflows/.github/workflows/publish-release.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      contents: write
```

<!-- actdocs:start:release -->
### Inputs

| Name | Description | Type | Default | Required |
| :--- | :---------- | :--- | :------ | :------: |
| artifacts | Comma separated list of artifact path to be uploaded to the release; this supports globs. | `string` | n/a | no |
| changelog_path | Path to the CHANGELOG file used if `generate_release_notes` is `false`; this needs to follow the Keep a Changelog pattern. | `string` | `./CHANGELOG.md` | no |
| generate_release_notes | Whether to generate release notes or use the changelog. | `boolean` | `true` | no |
| immutable | Whether the release should be immutable. | `boolean` | `false` | no |
| make_latest | Whether to make the release the latest release. | `boolean` | `true` | no |
| name | The name of the release. | `string` | n/a | no |
| version | The version to be released. | `string` | `${{ github.ref_name }}` | no |

### Permissions

| Scope | Access |
| :--- | :---- |
| contents | write |

<!-- actdocs:end:release -->

## OSSF Scorecard Workflow (_scorecard.yaml_)

This GitHub Actions workflow runs the OSSF Scorecard.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/generic-workflows/.github/workflows/scorecard.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      contents: read
      id-token: write
      security-events: write
```

<!-- actdocs:start:scorecard -->
### Inputs

| Name | Description | Type | Default | Required |
| :--- | :---------- | :--- | :------ | :------: |
| retention_days | Number of days to retain the scorecard artifact. | `number` | `7` | no |

### Permissions

| Scope | Access |
| :--- | :---- |
| contents | read |
| id-token | write |
| security-events | write |

<!-- actdocs:end:scorecard -->

## Validate GitHub Action Workflow (_validate-gh-action.yaml_)

This workflow validates the GitHub Action in the repository.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/generic-workflows/.github/workflows/validate-gh-action.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      contents: read
```

<!-- actdocs:start:validate-gh-action -->
### Inputs

| Name | Description | Type | Default | Required |
| :--- | :---------- | :--- | :------ | :------: |
| actdoc | If actdoc should be run. | `boolean` | `false` | no |
| actdoc_script | The script to run actdoc. | `string` | n/a | no |
| rumdl | If rumdl should be run. | `boolean` | `false` | no |
| shellcheck | If shellcheck should be run. | `boolean` | `false` | no |
| yamlfmt | If yamlfmt should be run. | `boolean` | `false` | no |

### Permissions

| Scope | Access |
| :--- | :---- |
| contents | read |

<!-- actdocs:end:validate-gh-action -->

## Validate GitHub Workflows Workflow (_validate-gh-workflows.yaml_)

This workflow validates the GitHub Workflows in the repository.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/generic-workflows/.github/workflows/validate-gh-workflows.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      contents: read
```

<!-- actdocs:start:validate-gh-workflows -->
### Inputs

| Name | Description | Type | Default | Required |
| :--- | :---------- | :--- | :------ | :------: |
| actdoc | If actdoc should be run. | `boolean` | `false` | no |
| actdoc_script | The script to run actdoc. | `string` | n/a | no |
| rumdl | If rumdl should be run. | `boolean` | `false` | no |
| shellcheck | If shellcheck should be run. | `boolean` | `false` | no |
| yamlfmt | If yamlfmt should be run. | `boolean` | `false` | no |

### Permissions

| Scope | Access |
| :--- | :---- |
| contents | read |

<!-- actdocs:end:validate-gh-workflows -->
