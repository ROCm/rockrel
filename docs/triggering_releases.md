# Triggering releases

Table of contents:

* [About release triggering](#about-release-triggering)
  * [Permissions for triggering releases](#permissions-for-triggering-releases)
  * [Re-running release workflow runs](#re-running-release-workflow-runs)
* [Triggering for each release type](#triggering-for-each-release-type)
  * [Triggering release type 'dev'](#triggering-release-type-dev)
  * [Triggering release type 'nightly'](#triggering-release-type-nightly)
  * [Triggering release type 'nightly-bkc'](#triggering-release-type-nightly-bkc)
  * [Triggering release type 'prerelease'](#triggering-release-type-prerelease)

## About release triggering

This repository is used to build various types of ROCm releases.

The key entry point workflows are:
* [`.github/workflows/multi_arch_release.yml`](/.github/workflows/multi_arch_release.yml)
* [`.github/workflows/multi_arch_release_asan.yml`](/.github/workflows/multi_arch_release_asan.yml)

These workflows then trigger downstream ROCm tests:
* [`.github/workflows/test_native_linux_packages_install.yml`](/.github/workflows/test_native_linux_packages_install.yml)
* [`.github/workflows/test_native_windows_packages_install.yml`](/.github/workflows/test_native_windows_packages_install.yml)
* [`.github/workflows/test_artifacts.yml`](/.github/workflows/test_artifacts.yml)

...and framework builds/tests:
* [`.github/workflows/multi_arch_release_linux_jax_wheels.yml`](/.github/workflows/multi_arch_release_linux_jax_wheels.yml)
* [`.github/workflows/multi_arch_release_linux_pytorch_wheels.yml`](/.github/workflows/multi_arch_release_linux_pytorch_wheels.yml)
* [`.github/workflows/multi_arch_release_windows_pytorch_wheels.yml`](/.github/workflows/multi_arch_release_windows_pytorch_wheels.yml)
* [`.github/workflows/test_pytorch_wheels_full.yml`](/.github/workflows/test_pytorch_wheels_full.yml)

### Permissions for triggering releases

Developers with write access to https://github.com/ROCm/TheRock may trigger
'dev' releases there. Other release types can only be triggered here in
https://github.com/ROCm/rockrel using separate permissions.

### Re-running release workflow runs

> [!CAUTION]
> Old release workflow runs are generally **not safe** to re-run.
>
> Treat releases as **immutable** once published.

When a release workflow is re-run it **overwrites** files in release buckets.
This occurs because:
1. Releases use versions (see
   [versioning.md](https://github.com/ROCm/TheRock/blob/main/docs/packaging/versioning.md))
   with static versions like `X.Y.Z.aYYYYMMDD` that do _not_ also contain a
   dynamic "build id" component (note how this also limits us to one "nightly"
   release per day).
2. Workflows first upload to a run-id scoped "workflow outputs" folder
   (see
   [workflow_outputs.md](https://github.com/ROCm/TheRock/blob/main/docs/development/workflow_outputs.md))
   location in one of the `*-artifacts` s3 buckets (see
   [s3_buckets.md](https://github.com/ROCm/TheRock/blob/main/docs/development/s3_buckets.md)).
3. Workflows then copy to the common release stream buckets
   (e.g. `therock-nightly-packages`).

While *most* of the core release jobs use fixed commits and would produce
*similar* (if not identical) artifacts on a re-run, framework package builds
(notably PyTorch and JAX) may use floating references that drift over time,
see [TheRock#1236](https://github.com/ROCm/TheRock/issues/1236). Re-running an
old release could pick up new commits and then publish _different packages with
the same version_.

> [!NOTE]
> If a build job for a "nightly" release workflow run fails due to flaky code
> or infrastructure, retrying failed jobs is acceptable within hours-days of the
> failure to complete the build, but keep the overwriting behavior in mind.

## Triggering for each release type

### Triggering release type 'dev'

Dev releases (published to https://dev.repo.amd.com/rocm/) are how we either:
* Test that release workflows are working as expected
* Run broader tests than what standard CI workflows provide

Dev releases can be triggered via `workflow_dispatch` either in
https://github.com/ROCm/TheRock or https://github.com/ROCm/rockrel (prefer
TheRock unless rockrel is necessary).

To trigger, see:

Repository | Workflow summary pages | Notes
-- | -- | --
TheRock | <ul><li>[`multi_arch_release.yml`](https://github.com/ROCm/TheRock/actions/workflows/multi_arch_release.yml)</li><li>[`multi_arch_release_asan.yml`](https://github.com/ROCm/TheRock/actions/workflows/multi_arch_release_asan.yml)</li></ul> | Defaults to a partial release:<br><ul><li>one GPU family per platform</li><li>disable optional packages</li></ul>
rockrel | <ul><li>[`multi_arch_release.yml`](https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release.yml)</li><li>[`multi_arch_release_asan.yml`](https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release_asan.yml)</li></ul> | Defaults to a full release:<br><ul><li>all GPU families per platform</li><li>enable optional packages</li></ul>

### Triggering release type 'nightly'

Nightly releases (published to https://nightly.repo.amd.com/rocm/) are triggered
once a day via `schedule: cron:` in
[`.github/workflows/multi_arch_release.yml`](/.github/workflows/multi_arch_release.yml)
and
[`.github/workflows/multi_arch_release_asan.yml`](/.github/workflows/multi_arch_release_asan.yml),
using code from TheRock's `main` (default) branch:
https://github.com/ROCm/TheRock/tree/main.

> [!IMPORTANT]
> The 'nightly' release type is only expected to be triggered by these
> scheduled runs.
>
> Under exceptional circumstances a 'nightly' release may be triggered manually.
> For example, if the regularly scheduled build fails due to a GitHub outage or
> a build break, a new release may be triggered manually in the window between
> detection and the next regularly scheduled nightly.
>
> Nightly releases are *always* triggered **from the default branch** even in
> such cases.

### Triggering release type 'nightly-bkc'

BKC releases (published to https://bkc.repo.amd.com/rocm/) are accelerated
releases for a **limited** set of targets, platforms, and frameworks triggered
manually by release engineers.

As of 2026-12, BKC releases trigger:

* [`multi_arch_release.yml`](https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release.yml):

    Input | Value for BKC releases
    -- | --
    "Use workflow from" | `release/bkc/therock-...` (rockrel release branch)
    `release_type` | `nightly-bkc`
    `prerelease_version` | (empty)
    `linux_amdgpu_families` | `gfx125x`
    `windows_amdgpu_families` | `none`
    `ref` | `release/bkc/therock-...` (TheRock release branch)
* (No other workflows triggered directly)

### Triggering release type 'prerelease'

Prerelease builds (visible at https://rc.repo.amd.com/rocm/) are part of the
standard release process triggered manually by release engineers. Release
candidates from prerelease builds are promoted to https://stable.repo.amd.com/rocm/
at the end of each release cycle.

Prereleases trigger:

* [`multi_arch_release.yml`](https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release.yml):

    Input | Value for prerelease build
    -- | --
    "Use workflow from" | `release/therock-...` (rockrel release branch)
    `release_type` | `prerelease`
    `prerelease_version` | `0`, `1`, `2`, etc.
    `linux_amdgpu_families` | (full list from current supported set)
    `windows_amdgpu_families` | (full list from current supported set)
    `ref` | `release/therock-...` (TheRock release branch, matching name)
* [`multi_arch_release_asan.yml`](https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release_asan.yml):

    Input | Value for prerelease ASan build
    -- | --
    "Use workflow from" | `release/therock-...` (rockrel release branch)
    `release_type` | `prerelease`
    `prerelease_version` | `0`, `1`, `2`, etc.
    `linux_amdgpu_families` | (ASan list from current supported set)
    `ref` | `release/therock-...` (TheRock release branch, matching name)
