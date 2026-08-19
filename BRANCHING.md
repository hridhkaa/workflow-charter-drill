# Branching Strategy

## 1. Branch Naming Convention

The team uses consistent branch prefixes so that every branch clearly communicates the type of work being performed.

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality or user-facing features | `feature/42-user-authentication` |
| `bugfix/` | Non-urgent bug fixes | `bugfix/87-cart-total-rounding` |
| `hotfix/` | Urgent production fixes | `hotfix/critical-payment-null` |
| `release/` | Preparing a version for release | `release/v2.4.0` |
| `chore/` | Maintenance work with no direct user impact | `chore/update-node-dependencies` |

Branch names should be short, descriptive, and include an issue or ticket reference when one is available.

## 2. Protected Branches

### `main`

The `main` branch is the primary protected branch and must always remain in a deployable state.

The following protection settings are required:

- Require a pull request before merging: ON
- Required approvals: 2
- Dismiss stale reviews when new commits are pushed: ON
- Require status checks to pass before merging: ON
- Require branches to be up to date before merging: ON
- Restrict direct pushes: ON

These settings prevent unreviewed or untested code from being pushed directly to `main`. Two approvals provide human review, while required status checks ensure automated validation passes before merging.

No developer may bypass these protections, regardless of their role or deadline pressure.

## 3. Branch Lifecycle

All feature, bugfix, hotfix, release, and chore branches should follow a controlled lifecycle:

1. Create the branch from the latest `main`.
2. Use small, focused commits while developing.
3. Push the branch to the remote repository.
4. Open a pull request when the work is ready for review.
5. Complete the required code review.
6. Pass all required validation gates.
7. Ensure the branch is up to date with `main`.
8. Merge the approved pull request into `main`.
9. Delete the branch after the merge.

Feature branches should remain open for a maximum of 14 days. If work cannot be completed within this period, the developer should split the work into smaller changes or coordinate with the team.

## 4. Sync Policy

Developers must keep long-running branches synchronized with `main` at least once every two days.

Before updating a branch, the developer should fetch the latest changes and rebase the working branch onto the latest `main`:

```bash
git fetch origin
git rebase origin/main