# Codehaus Plexus shared GitHub Actions and configuration


# Usage github build action

Create `.github/workflows/maven.yml`. Replace `master` with a tag to pin a release.

```yaml
name: Verify
on: [push, pull_request]
jobs:
  build:
    uses: codehaus-plexus/.github/.github/workflows/maven.yml@master
```

Add `with` alongside `uses` in the build job. Both matrix inputs take JSON arrays.
This example skips JDK 8 on Windows and adds JDK 17 on Ubuntu.

```yaml
with:
  matrix-exclude: '[{"jdk": "8", "os": "windows-latest"}]'
  matrix-include: '[{"jdk": "17", "os": "ubuntu-26.04", "distribution": "temurin"}]'
```

To exclude JDK 8 on every OS, use `[{"jdk": "8"}]`. To exclude all Windows jobs,
use `[{"os": "windows-latest"}]`.

The optional early-access Linux job defaults to `28-ea`. Set `jdk-ea` under the same
`with` key to select another version or disable the job with an empty string.

```yaml
with:
  jdk-ea: ''
```

# Usage release-drafter

Set the project tag format in `.github/release-drafter.yml`.
```yaml
_extends: .github
tag-template: plexus-utils-$NEXT_MINOR_VERSION
```

Call the shared workflow from `.github/workflows/release-drafter.yml`.

```yaml
name: Release Drafter
on:
  push:
    branches:
      - master
jobs:
   update_release_draft:
      uses: codehaus-plexus/.github/.github/workflows/release-drafter.yml@master
```

# Resources

- [Workflow syntax](https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions)
- [Reusing workflows](https://docs.github.com/en/actions/learn-github-actions/reusing-workflows)

