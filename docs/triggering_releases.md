# Triggering releases

Table of contents:

* [About release triggering](#about-release-triggering)
  * [Permissions for triggering releases](#permissions-for-triggering-releases)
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
> Package versions used for nightly releases use the current date (see
> https://github.com/ROCm/TheRock/blob/main/docs/packaging/versioning.md), so
> manually triggered releases risk overwriting the previous build.
>
> If a build job for a nightly release workflow run fails, retrying failed
> jobs is acceptable, but keep the overwriting behavior in mind.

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
