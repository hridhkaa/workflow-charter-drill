# Team Git Workflow Charter

## Purpose

This Workflow Charter defines the team's rules for validating, releasing, and recovering software changes. Its purpose is to make the repository predictable, auditable, deployable, and recoverable.

## Validation Gates

Every pull request targeting `main` must pass all required validation gates before it can be merged. The validation pipeline is configured in:

`.github/workflows/ci.yml`

The following gates are required:

### 1. Linting

**What it checks:** Code style, syntax errors, and unused variables.

**Merge requirement:** If linting fails, the pull request is blocked and must not be merged until the issues are fixed.

### 2. Unit Tests

**What it checks:** Individual functions and modules to confirm that they behave correctly.

**Merge requirement:** If any required unit test fails, the pull request is blocked until the failure is resolved.

### 3. Integration Tests

**What it checks:** Whether application components work correctly together and whether important end-to-end behaviour remains functional.

**Merge requirement:** If integration tests fail, the pull request cannot be merged until the failure is investigated and fixed.

### 4. Build Check

**What it checks:** Whether the application successfully compiles, builds, and packages without errors.

**Merge requirement:** A failed build blocks the pull request from being merged.

### 5. Security Scan

**What it checks:** Known dependency vulnerabilities and accidental secret leakage.

**Merge requirement:** A failed security scan blocks the pull request until the security issue is resolved or formally addressed according to team policy.

### Required Validation Rule

All validation gates must be configured as required status checks for `main`. A failed validation gate means the pull request does not merge.

**This rule is non-negotiable. Validation gates must never be bypassed because of urgency, seniority, or deadline pressure.**

The team must fix the failed check before merging.

## Release Practices

### Semantic Versioning

All releases use Semantic Versioning in the format:

`vMAJOR.MINOR.PATCH`

* **MAJOR:** Incremented for breaking changes that affect existing users.
* **MINOR:** Incremented when a new backward-compatible feature is added.
* **PATCH:** Incremented for backward-compatible bug fixes.

### Creating a Release

After the release candidate has passed all required checks and approvals, create an annotated Git tag.

Example:

```bash
git tag -a v1.3.0 -m "release: v1.3.0 - add bulk discount to checkout"
git push origin v1.3.0
```

The tag creates a permanent named point in Git history that can be used to identify the exact release.

### Release Checklist

Before creating a release tag, all of the following must be true:

* [ ] All validation gates pass on the release branch.
* [ ] All required reviewers have approved the release PR.
* [ ] Release notes have been written and attached to the release.
* [ ] The deployment has been verified in the staging environment.
* [ ] An on-call engineer has been identified for the first 24 hours after release.

### Hotfix Releases

Critical production bugs must use a `hotfix/` branch created from `main`.

Example:

```bash
git checkout main
git checkout -b hotfix/critical-payment-null
```

The fix must be committed and submitted through an expedited pull request. The hotfix must still pass the required validation and review process.

After the hotfix PR is approved and merged, create a patch release tag:

```bash
git tag -a v1.2.4 -m "hotfix: v1.2.4 - fix null payment crash"
git push origin v1.2.4
```

Direct pushes to `main` are not allowed even during a production emergency.

## Rollback Readiness

The team uses two rollback methods depending on the type and scope of the failure.

### Method 1: `git revert`

**When it applies:** Use `git revert` when a specific change or commit has caused a problem on a shared branch and the problematic change can be safely undone.

**First command:**

```bash
git revert <commit-hash>
```

`git revert` creates a new commit that reverses the selected change without rewriting shared Git history.

### Method 2: Redeploy From a Previous Release Tag

**When it applies:** Use a previous stable release tag when a production failure is widespread or when reverting individual commits is not practical.

**First command:**

```bash
git fetch --tags
```

After identifying the previous known-stable release tag, redeploy the application from that tagged state.

For example, if `v1.2.3` is the last known stable release:

```bash
git checkout v1.2.3
```

The previous tag provides a known stable point that can be redeployed during a widespread production failure.

## Workflow Governance

The repository follows the principle that code should be reviewed, validated, and traceable before reaching `main`. Branch protection, pull request reviews, CODEOWNERS, validation gates, semantic versioning, and documented rollback procedures work together to reduce deployment risk and improve recovery speed.
