# Task 1: GitHub Workflow on a Web Application

Managing a Python (Flask) web application through a team-style code workflow on GitHub: modules, branches, pull requests, automated tests, a merge conflict, branch protection and a release.

## Summary

| Item | Detail |
|------|--------|
| Application | Python (Flask) web application with a SQL database |
| Structure | Split into five modules, each in its own file: public site, registration and validation, admin authentication, admin dashboard, database |
| My module | Module 2: registration and validation |
| Automation | GitHub Actions workflow runs the unit tests on every push and pull request |
| Protection | Ruleset on `main`: changes need a pull request and a passing test check |
| Result | 2 pull requests merged (one with a resolved merge conflict), release `v1.0.0` |

Source code, pull requests and the release: [webapp-source](https://github.com/HemanthGHub/webapp-source)

## Steps and evidence

### 1. Push the project to a GitHub repository

The application was split into modules and pushed to a new public repository. A `.gitignore` keeps the local database and virtual environment out.

![Repository overview](screenshots/01-repository-overview.jpg)

### 2. Run the tests automatically with GitHub Actions

A workflow in `.github/workflows/tests.yml` installs the dependencies and runs the unit tests on every push and pull request to `main`.

![Actions run passed](screenshots/02-actions-tests-pass.jpg)

### 3. Create a feature branch

Work on Module 2 was done on its own branch, not on `main`.

```bash
git checkout -b module2/guarantor-name-check
```

![Create branch](screenshots/03-create-branch.jpg)

### 4. Make the change and test it locally

Change: registration validation now rejects a guarantor whose name is the same as the applicant. A unit test was added for it.

```bash
python -m unittest discover -s tests -t . -v
```

All 18 tests pass.

![Unit tests pass](screenshots/04-unit-tests-pass.jpg)

### 5. Protect the `main` branch

A branch ruleset named `protect-main` is active on `main`. It requires a pull request and a passing **Tests** check before anything can be merged.

![Branch protection ruleset](screenshots/05-branch-protection-ruleset.jpg)

### 6. Open a pull request and merge it after the checks pass

Pull request #1 ran the tests automatically. The merge button was enabled only after the required check passed.

![Pull request, checks passed](screenshots/06-pull-request-checks-passed.jpg)

![Pull request merged](screenshots/07-pull-request-merged.jpg)

### 7. Create and resolve a merge conflict

Two branches changed the same line of `MODULES.md` in different ways. After the first pull request was merged, the second one showed a conflict.

![Conflict detected](screenshots/08-merge-conflict-detected.jpg)

The conflict was resolved in the GitHub editor by keeping one combined line and removing the conflict markers.

![Resolving the conflict](screenshots/09-resolving-conflict.jpg)

The resolved pull request ran the tests again and passed.

![Checks passed after resolving](screenshots/10-conflict-resolved-checks-passed.jpg)

![Conflict pull request merged](screenshots/11-conflict-pull-request-merged.jpg)

### 8. Publish a release

The merged `main` branch was tagged `v1.0.0` and published as a GitHub release.

![Release v1.0.0](screenshots/12-release-v1-0-0.jpg)

## Skills shown

Branching, commits, pull requests, merge conflict resolution, GitHub Actions, branch protection rules, releases and tags, unit testing with `unittest`.
