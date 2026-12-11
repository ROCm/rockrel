# Release branches

Table of contents:

* [About release branches](#about-release-branches)
  * [Release branch types](#release-branch-types)
  * [Release branch naming](#release-branch-naming)
  * [Release branch protections and policies](#release-branch-protections-and-policies)
  * [Repositories in scope for release branching](#repositories-in-scope-for-release-branching)
* [Creating release branches](#creating-release-branches)
  * [Selecting a branch point](#selecting-a-branch-point)
  * [Creating named release branches](#creating-named-release-branches)
  * [Initializing release branches](#initializing-release-branches)
    * [(Stable only) Bump the rocm-version in TheRock](#stable-only-bump-the-rocm-version-in-therock)
    * [(BKC only) Set the version base date in TheRock](#bkc-only-set-the-version-base-date-in-therock)
    * [Pin workflow files in rockrel](#pin-workflow-files-in-rockrel)
    * [Pin workflow files in component repositories](#pin-workflow-files-in-component-repositories)
* [Working on release branches](#working-on-release-branches)
  * [Types of contributions accepted on release branches](#types-of-contributions-accepted-on-release-branches)
  * [The release cherry-pick process](#the-release-cherry-pick-process)
    * [Viewing pull requests targeting release branches](#viewing-pull-requests-targeting-release-branches)
    * [Example cherry-pick pull requests for reference](#example-cherry-pick-pull-requests-for-reference)

## About release branches

We create _release branches_ in git for each directly managed release.

These release branches are used to
1. Preserve the source code for each release so developers and users can reproduce our releases
1. Accept cherry-picks and other fixes while iterating on release candidate builds
1. Configure the CI/CD workflows where behavior should differ from mainline builds

> [!NOTE]
> Standard nightly releases run off the unmodified `main` branches of TheRock and
> this rockrel repository.

### Release branch types

Current release branch types include:

Release type | Description | Configurations included
-- | -- | --
Standard | The default release type | Full set of supported gfx targets, platforms, and frameworks
BKC | "Best Known Configuration" accelerated releases | A **limited** set of targets, platforms, and frameworks<br>(Currently: Linux gfx125X just ROCm + PyTorch packages)

### Release branch naming

All release branches are named with a `release/` prefix, for example:

* [TheRock - `release/therock-7.9`](https://github.com/ROCm/TheRock/tree/release/therock-7.9)
* [TheRock - `release/therock-7.10`](https://github.com/ROCm/TheRock/tree/release/therock-7.10)
* [TheRock - `release/therock-10.0`](https://github.com/ROCm/TheRock/tree/release/therock-10.0)
* [TheRock - `release/bkc/therock-10.1-20260811`](https://github.com/ROCm/TheRock/tree/release/bkc/therock-10.1-20260811)
* [TheRock - `release/bkc/therock-10.2-20260922`](https://github.com/ROCm/TheRock/tree/release/bkc/therock-10.2-20260922)
* [TheRock - `release/bkc/therock-10.2-20261013`](https://github.com/ROCm/TheRock/tree/release/bkc/therock-10.2-20261013)

The text after that prefix will depend on the release type and version used. See also
[TheRock - `docs/packaging/versioning.md`](https://github.com/ROCm/TheRock/blob/main/docs/packaging/versioning.md).

### Release branch protections and policies

Release branches are protected by different
[GitHub branch protection rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
than normal development branches.

Pull requests to release branches require review by team members from both:
1. [ROCm@rocm-releases-rm](https://github.com/orgs/ROCm/teams/rocm-releases-rm) (Release Management)
2. [ROCm@rocm-releases-devops](https://github.com/orgs/ROCm/teams/rocm-releases-devops) (DevOps)

Status checks such as CI build and test jobs which are
["required checks"](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)
on default branches are *not* enforced as required on release branches as we expect
most changes to release branches to be either:
1. Routine branch setup commits
1. Clean cherry-pick commits which have been tested at multiple points already

CI jobs *are* expected to pass though, and their results should be reviewed
carefully.

> [!TIP]
> Test events for commits during regular development:
>
> Description | Repository (example) | Triggering event | Has required checks?
> -- | -- | -- | --
> Original PR presubmit | rocm-systems | `pull_request` | Yes
> Original PR postsubmit | rocm-systems | `push` | -
> Submodule bump PR presubmit | TheRock | `pull_request` | No (checked carefully)
> Submodule bump PR postsubmit | TheRock | `push` | -
> Nightly release | rockrel | `schedule` | -
>
> Test events for cherry-picks:
>
> Description | Repository (example) | Triggering event | Has required checks?
> -- | -- | -- | --
> Cherry-pick PR presubmit | rocm-systems | `pull_request` | No
> Cherry-pick PR postsubmit | rocm-systems | `push` (* not for BKC) | -
> Triggered release | rockrel | `workflow_dispatch` | -

### Repositories in scope for release branching

We create release branches with matching name across key repositories where we
expect to receive cherry-picks and other fixes:

Repository | Search query | Example branch | Notes
-- | --: | -- | --
[ROCm/rockrel](https://github.com/ROCm/rockrel)        | [rockrel `release/` branches](https://github.com/ROCm/rockrel/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/rockrel/tree/release/therock-10.0) | Trigger workflows here
[ROCm/TheRock](https://github.com/ROCm/TheRock)        | [TheRock `release/` branches](https://github.com/ROCm/TheRock/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/TheRock/tree/release/therock-10.0) | Central repository for code
[ROCm/llvm-project](https://github.com/ROCm/llvm-project)   | [llvm-project `release/` branches](https://github.com/ROCm/llvm-project/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/llvm-project/tree/release/therock-10.0)
[ROCm/rocm-systems](https://github.com/ROCm/rocm-systems)   | [rocm-systems `release/` branches](https://github.com/ROCm/rocm-systems/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/rocm-systems/tree/release/therock-10.0) | Branches include CI setup
[ROCm/rocm-libraries](https://github.com/ROCm/rocm-libraries) | [rocm-libraries `release/` branches](https://github.com/ROCm/rocm-libraries/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/rocm-libraries/tree/release/therock-10.0) | Branches include CI setup
[ROCm/rocgdb](https://github.com/ROCm/rocgdb)         | [rocgdb `release/` branches](https://github.com/ROCm/rocgdb/branches/all?query=release%2F) | [`release/therock-10.0`](https://github.com/ROCm/rocgdb/tree/release/therock-10.0)
[ROCm/libhipcxx](https://github.com/ROCm/libhipcxx)      | [libhipcxx `release/` branches](https://github.com/ROCm/libhipcxx/branches/all?query=release%2F) | [`release/therock-7.12`](https://github.com/ROCm/libhipcxx/tree/release/therock-7.12) | Now only created if needed
(Others)                               | | | Now only created if needed

Additional repositories from
[TheRock's `.gitmodules` file](https://github.com/ROCm/TheRock/blob/main/.gitmodules)
may be included as needed.

## Creating release branches

> [!IMPORTANT]
> We are automating more of these steps as our release process matures.
>
> This documentation should explain both the *intent* and the *mechanics*.

Branch creation overview:

1. Start from a specific commit in TheRock, typically a "last known good" commit.
2. Create named release branches for each repository.
3. Initialize those branches as needed for the release type.

### Selecting a branch point

We typically select a "last known good" commit by selecting the most recent
successful build of the nightly `multi_arch_release.yml` workflow on rockrel's
`main` branch:
https://github.com/ROCm/rockrel/actions/workflows/multi_arch_release.yml?query=branch%3Amain.

### Creating named release branches

> [!NOTE]
> Prerequisites for these steps are:
> 1. You have both https://github.com/ROCm/TheRock and https://github.com/ROCm/rockrel
>    cloned to sibling directories, e.g.
>     ```
>     /dev/projects/rockrel
>     /dev/projects/TheRock
>     ```
> 1. You have permissions necessary to push branches to each ROCm organization
>    github repository involved in releases (see the note below about running
>    [`scripts/check_github_permissions.py`](../scripts/check_github_permissions.py))

To branch from the nightly release with ROCm version `10.1.0a20260811`:
1. Find the workflow run that produced that release: https://github.com/ROCm/rockrel/actions/runs/31444849807
1. Check the commit manifest or logs to find the associated TheRock commit: https://github.com/ROCm/TheRock/commit/03e3f2eba205f9a8f554a24d5e76925b39efab7a
    * For example: https://therock-nightly-artifacts.s3.amazonaws.com/31444849807-linux/manifests/therock_manifest.json

        ```jsonc
        {
          "the_rock_commit": "03e3f2eba205f9a8f554a24d5e76925b39efab7a",
          "github_job": "build_stage",
          "github_run_id": "31444849807",
          "rocm_package_version": "10.1.0a20260811",
          "rocm_version": "10.1.0",
          "submodules": [
            {
              "submodule_name": "llvm-project",
              "submodule_path": "compiler/amd-llvm",
              "submodule_url": "https://github.com/ROCm/llvm-project.git",
              "pin_sha": "0240d7087e183944016616b505eba935efe59157",
              "patches": []
            },
            // ...
          ]
        }
        ```
1. Checkout sources, without applying patches:

    ```bash
    cd TheRock
    git checkout 03e3f2eba205f9a8f554a24d5e76925b39efab7a
    python build_tools/fetch_sources.py --no-apply-patches

    # Note: explicitly include rocgdb on Windows
    python build_tools/fetch_sources.py --no-apply-patches --debug-tools=rocgdb
    ```
1. (Optional) Check that each submodule is set to the commits you expect from the manifest/logs

    ```bash
    # Check all at once:
    git submodule status
    #  207ee58595a64b5c4a70df221f1e6e704b807811 base/half (rocm-6.4.1-1-g207ee58)
    #  10155d7272ea1bf79f6b5a9dbc339657af1aa372 base/rocm-cmake (mock-tag-test-6-g10155d7)
    #  0240d7087e183944016616b505eba935efe59157 compiler/amd-llvm (llvmorg-23-init-567091-g0240d7087e18)
    #  1c0fdf11502f06c4b4e978e35a1135240ea38e6f compiler/hipify (therock-7.14-2-g1c0fdf11)
    #  ddeda6468d45cf1e888a0e81e50bc170756a335b compiler/spirv-llvm-translator (therock-7.14-66-gddeda646)
    #  5a74aaa2a1fcd1437cb5f97d35f5b88e53e97043 debug-tools/rocgdb/source (therock-7.14-46-g5a74aaa2a1f)
    #  34e124071332781a6968d765afa5dbd9f8aac7d4 math-libs/libhipcxx (therock-7.14-7-g34e124071)
    #  67811f1ee5242e82539446e5fdcb87fb87100061 rocm-libraries (therock-7.13-7473-g67811f1ee52)
    #  5bc651a82683b2ae21acf14ffc9af35f5c2722ae rocm-systems (hip-version_10.1.62220-42-g5bc651a8268)
    # -75b4d6b0b4bdd0a8d61468f8e6faf4aa7309342f third-party/sysdeps/linux/amd-mesa/mesa-fork

    # Or check individually:
    git -C compiler/amd-llvm rev-parse HEAD
    # 0240d7087e183944016616b505eba935efe59157
    ```

    Note how compiler/amd-llvm uses `0240d7087e183944016616b505eba935efe59157`.

1. Choose your new branch name, e.g. `release/bkc/therock-10.1-20260811`
1. (Optional) Check that you have sufficient permissions for pushing using
    [`scripts/check_github_permissions.py`](../scripts/check_github_permissions.py):
    ```bash
    # Run from TheRock/, or adjust as needed to run from rockrel
    python ../rockrel/scripts/check_github_permissions.py --commitid ${THEROCK_COMMIT_REF}

    # ============================================================
    #   GitHub Permission Check
    #   Verifying push/admin access for 12 repo(s)
    # ============================================================
    # [OK]  half: push/admin access confirmed
    # [OK]  hipify: push/admin access confirmed
    # [OK]  amd-llvm: push/admin access confirmed
    # [OK]  rocm-cmake: push/admin access confirmed
    # [OK]  rocm-libraries: push/admin access confirmed
    # [OK]  rocm-systems: push/admin access confirmed
    # [OK]  spirv-llvm-translator: push/admin access confirmed
    # [OK]  mesa-fork: push/admin access confirmed
    # [OK]  libhipcxx: push/admin access confirmed
    # [OK]  source: push/admin access confirmed
    # [OK]  rocm-docs: push/admin access confirmed
    # [OK]  TheRock: push/admin access confirmed
    # ============================================================
    #   Passed : 12 / 12 repo(s)
    #   Failed : 0 / 12 repo(s)
    # ============================================================
    #
    # All permission checks passed.
    ```
1. Create branches in each repository and push them:

    The basic procedure is:

    ```bash
    # Run from TheRock/
    BRANCH_NAME="release/bkc/therock-10.1-20260811"
    git -C . branch "${BRANCH_NAME}" && git -C . push -u origin "${BRANCH_NAME}:${BRANCH_NAME}"
    git -C rocm-libraries branch "${BRANCH_NAME}" && git -C rocm-libraries push -u origin "${BRANCH_NAME}:${BRANCH_NAME}"
    git -C rocm-systems branch "${BRANCH_NAME}" && git -C rocm-systems push -u origin "${BRANCH_NAME}:${BRANCH_NAME}"
    git -C compiler/amd-llvm branch "${BRANCH_NAME}" && git -C compiler/amd-llvm push -u origin "${BRANCH_NAME}:${BRANCH_NAME}"
    git -C debug-tools/rocgdb/source branch "${BRANCH_NAME}" && git -C debug-tools/rocgdb/source push -u origin "${BRANCH_NAME}:${BRANCH_NAME}"
    ```

    We have a script that can do this for you at [`scripts/create_release_branches.sh`](../scripts/create_release_branches.sh):

    ```bash
    # Notes:
    #    * This assumes that the release branches do not already exist.
    #    * Ensure the branches are as expected by confirming the operations above.

    # Run from TheRock/
    BRANCH_NAME="release/bkc/therock-10.1-20260811"
    bash ../rockrel/scripts/create_release_branches.sh ${BRANCH_NAME}
    ```

    You'll then also need to create the branch in this rockrel repository,
    branched off from `main`.

    ```bash
    cd ../rockrel
    git checkout main && git pull

    BRANCH_NAME="release/bkc/therock-10.1-20260811"
    git checkout -b ${BRANCH_NAME}
    git push origin ${BRANCH_NAME}
    ```

### Initializing release branches

After branch creation, some setup is required on each release branch to make it
ready for release package building and testing pull requests.

#### (Stable only) Bump the rocm-version in TheRock

For stable releases increase the version on `main` after branching so future
nightly builds are treated as alpha versions of the next release, as on
[TheRock#9440](https://github.com/ROCm/TheRock/pull/9440):

```diff
{
- "rocm-version": "10.2.0",
+ "rocm-version": "10.3.0",
  "release-metadata": {
    "base-date": ""
  }
}
```

Make this edit then send a pull request for review.

> [!NOTE]
> Once branch creation is more automated we can skip pull requests for these
> routine setup commits.

#### (BKC only) Set the version base date in TheRock

For BKC releases, set the version base date in `version.json` on the BKC release
branch like in [TheRock#7634](https://github.com/ROCm/TheRock/pull/7634):

```diff
{
  "rocm-version": "10.1.0",
  "release-metadata": {
-   "base-date": ""
+   "base-date": "20260825"
  }
}
```

This is used to produce BKC versions like `10.1.0a20260825+bkc.20260831`
(base date, current date). See
https://github.com/ROCm/TheRock/blob/main/docs/packaging/versioning.md#release-branch-metadata
for more details.

Make this edit then send a pull request for review.

> [!NOTE]
> Once branch creation is more automated we can skip pull requests for these
> routine setup commits.

#### Pin workflow files in rockrel

Set workflow files in rockrel to use the release branch from TheRock,
like in [rockrel#112](https://github.com/ROCm/rockrel/pull/112):

```diff
  release:
-   uses: ROCm/TheRock/.github/workflows/multi_arch_release.yml@main
+   uses: ROCm/TheRock/.github/workflows/multi_arch_release.yml@release/bkc/therock-10.1-20260908
```

This causes release workflows triggered from the release branch to use the
release branch from TheRock instead of the latest code (used by default for
nightly releases).

Make this edit then send a pull request for review.

> [!NOTE]
> Once branch creation is more automated we can skip pull requests for these
> routine setup commits.

#### Pin workflow files in component repositories

<!-- TODO: replace with stable release branch names not BKC? -->

> [!WARNING]
> Some of these changes are not obvious and may need careful review, as the CI
> workflows have multiple configuration points.

Set workflow files in component repositories to use the release branch from
TheRock like in
[rocm-libraries#11772](https://github.com/ROCm/rocm-libraries/pull/11772) and
[rocm-systems#11301](https://github.com/ROCm/rocm-systems/pull/11301):

```diff
outputs:
  therock-ref:
    description: "TheRock commit hash to use"
-   value: "b45a06045cbb29c85e221748e653ac2521c6e1bf" # 2026-08-26
+   value: "release/bkc/therock-10.1-20260908"
```

```diff
        with:
          repository: "ROCm/TheRock"
          path: "TheRock"
-         ref: 648a501e56a1e0919976d6f540b7853e63d44998 # 2026-09-02
+         ref: release/bkc/therock-10.1-20260908
```

This causes CI workflows triggered for pull requests to the release branches to
use workflow code and component code (e.g. LLVM, rocm-systems) from the release
branch.

Make these edits then send pull requests for review.

> [!NOTE]
> Once branch creation is more automated _and workflows stabilize_, we could
> skip pull requests for these CI setup commits.

## Working on release branches

After a release branch has been [created](#creating-release-branches) ("cut")
and [initialized](#initializing-release-branches), it is considered
"open" and can be used to trigger release builds. Until the release branch is
"closed" at the end of a release cycle it can accept commits, typically
cherry-picks, which will be included in release builds on top of the base
branch state that was snapshotted from the default branch.

### Types of contributions accepted on release branches

The majority of changes should be committed to the default development branch
after which they will be picked up by future releases naturally.

Commits on release branches are typically limited to:
* Infrastructure CI/CD changes related to the release branch itself
  ```mermaid
  gitGraph
      commit id: "Initial commit"
      commit id: "Branch cut"
      branch release
      commit id: "Pin release workflows"
      checkout main
      commit id: "Continued development"
  ```
* Cherry-picks of critical bug fixes from a default branch
  ```mermaid
  gitGraph
      commit id: "Initial commit"
      commit id: "Bug introduced"
      commit id: "Other changes"
      commit id: "Branch cut"
      branch release
      checkout main
      commit id: "More development"
      commit id: "Revert buggy commit"
      checkout release
      cherry-pick id: "Revert buggy commit"
  ```
* Backports of critical bug fixes from a default branch where cherry-picks have
  conflicts
  ```mermaid
  gitGraph
      commit id: "Bug introduced"
      commit id: "Branch cut"
      branch release
      checkout main
      commit id: "Refactor affected code"
      commit id: "Fix bug"
      checkout release
      commit id: "Backport fix (resolve conflicts)"
  ```

Outside of exceptional cases, release schedules are locked and _feature
work_ that misses a branch cut must wait until the next release.

> [!IMPORTANT]
> Code changes on release branches should be as narrow in scope and low risk as
> possible.
>
> * Commits which have already been included in a nightly release are safer
>   than those which have not yet.
> * Clean reverts of known-buggy code are easier to review than fix attempts.
> * Flipping a recently enabled feature [flag] from `ON` back to `OFF` can be
>   safer than trying to fix issues in the feature.

### The release cherry-pick process

The cherry-pick process for a release branch in a repository like
https://github.com/ROCm/rocm-systems involves a few steps.

Project contributors seeking cherry-picks should:

1. Seek approval for the cherry-pick(s).
    * For standard ROCm releases, AMD employees should follow the steps at
      http://u.amd.com/rocm-release-cherry-pick-process. This involves creating
      a Jira issue in the AIRDEL space.
    * For BKC releases, there are dedicated chat channels for discussion.
2. Create and send a PR for review.
    * The [cherry_picking_to_release_branches](https://github.com/ROCm/TheRock/blob/main/docs/development/cherry_picking_to_release_branches.md)
      automation in TheRock can help with this.
3. Acquire reviews on the cherry-pick pull request:
    1. A tech lead for the project area, i.e. the original author/reviewer
    2. [ROCm@rocm-releases-rm](https://github.com/orgs/ROCm/teams/rocm-releases-rm) (Release Management)
    3. [ROCm@rocm-releases-devops](https://github.com/orgs/ROCm/teams/rocm-releases-devops) (DevOps)

> [!NOTE]
> See also the
> [Release branch protections and policies](#release-branch-protections-and-policies)
> section above.

Then afterwards, release engineers should:

1. Merge the cherry-pick PR once ready.
2. Update the corresponding git submodule(s) in a batch via "bump PRs",
   typically created via TheRock's
   [bump_submodules.yml](https://github.com/ROCm/TheRock/actions/workflows/bump_submodules.yml)
   and then merged after spot checking the CI results.

Finally, the next release build triggered from https://github.com/ROCm/rockrel
will include all changes using the updated release branches.

#### Viewing pull requests targeting release branches

> [!TIP]
> Pull requests targeting release branches can be found via search queries
> checking the `base:` of a pull request.

For all release branches, use `base:release/therock-` or
`base:release/bkc/therock-`:

Repository | Description | Search query | Link
-- | -- | -- | --
rocm-systems | All standard release branch PRs | `base:release/therock-` | [link to PRs](https://github.com/ROCm/rocm-systems/pulls?q=is%3Apr+base%3Arelease%2Ftherock-)
rocm-libraries | All standard release branch PRs | `base:release/therock-` | [link to PRs](https://github.com/ROCm/rocm-libraries/pulls?q=is%3Apr+base%3Arelease%2Ftherock-)
| | |
rocm-systems | All BKC release branch PRs | `base:release/bkc/therock-` | [link to PRs](https://github.com/ROCm/rocm-systems/pulls?q=is%3Apr+base%3Arelease%2Fbkc%2Ftherock-)
rocm-libraries | All BKC release branch PRs | `base:release/bkc/therock-` | [link to PRs](https://github.com/ROCm/rocm-libraries/pulls?q=is%3Apr+base%3Arelease%2Fbkc%2Ftherock-)

For specific release branches, use the full branch name like
`base:release/therock-10.2`:

Repository | Description | Search query | Link
-- | -- | -- | --
rocm-systems | All ROCm `10.2` PRs | `base:release/therock-10.2` | [link to PRs](https://github.com/ROCm/rocm-systems/pulls?q=is%3Apr+base%3Arelease%2Ftherock-10.2)
rocm-systems | All *open* ROCm `10.2` PRs | `base:release/therock-10.2 is:open` | [link to PRs](https://github.com/ROCm/rocm-systems/pulls?q=is%3Apr+base%3Arelease%2Ftherock-10.2+is%3Aopen)

<!-- TODO: create a GitHub project with automations to search across repositories by release? -->

#### Example cherry-pick pull requests for reference

Here is an example of a cherry-pick to a BKC release:

Description | Repository | Branch | PR link
-- | -- | -- | --
Original PR | rocm-systems | `develop` | [rocm-systems#16561](https://github.com/ROCm/rocm-systems/pull/16561)
Cherry-pick PR | rocm-systems | `release/bkc/therock-10.3-20261117` | [rocm-systems#17102](https://github.com/ROCm/rocm-systems/pull/17102)
Submodule bump | TheRock | `release/bkc/therock-10.3-20261117` | [TheRock#10382](https://github.com/ROCm/TheRock/pull/10382)
