## Mandatory Git Workflow

These instructions apply to every task that modifies this repository. Follow them without requiring the user to repeat them.

### 1. Start Every Task on a New Branch

* Before making changes, inspect the current Git status, current branch, and repository remotes.
* Preserve all pre-existing user changes. Never discard, overwrite, or commit unrelated work.
* Create a new, dedicated branch for each task. Do not make changes directly on the default branch.
* Use a descriptive branch name with an appropriate prefix, such as `feat/`, `fix/`, `docs/`, `refactor/`, or `chore/`.
* If the working tree contains existing changes that could conflict with the task, resolve the situation safely before proceeding. Never overwrite existing work to create a clean working tree.

### 2. Update CHANGELOG.md

* Every task that changes the repository's code, configuration, documentation, functionality, or behavior must update `CHANGELOG.md`, unless the change is purely administrative and has no meaningful changelog entry.
* Follow the existing changelog format, section structure, and conventions.
* Add entries under the appropriate release or unreleased section. Do not invent a release version or release date.
* Describe the change from the perspective of its impact on users or maintainers.
* Include relevant bug fixes, new features, breaking changes, and significant maintenance changes.
* Include the changelog update in the same branch and pull request as the associated changes.
* Do not create an empty or misleading changelog entry just to satisfy this requirement.

### 3. Validate and Commit Changes

* Run the relevant tests, linters, formatters, and other project validation checks.
* Review the final diff and ensure that only task-related changes are included in the commit.
* Stage specific files rather than blindly staging all changes.
* Create meaningful commit messages that describe the changes. Follow any commit-message conventions documented in this repository.
* Do not commit secrets, credentials, generated artifacts, or unrelated user changes.

### 4. Push the Branch and Open a Pull Request / Merge Request

* Push the task branch to the configured remote.
* Open a pull request (PR) or merge request (MR) targeting the repository's default branch.
* Use the hosting platform and tooling available to the agent, such as GitHub CLI (`gh`) or GitLab CLI (`glab`), when appropriate.
* Write a descriptive PR/MR title and summary. Include the purpose of the changes, important implementation details, changelog updates, and validation results.
* Link relevant issues when applicable.
* Do not merge the PR/MR unless the user explicitly authorizes merging.
* Do not rewrite shared Git history or force-push unless explicitly authorized.

### 5. Completion Requirements

A task that modifies the repository is not complete until the agent has:

1. Created and worked on a dedicated branch.
2. Updated `CHANGELOG.md` when the change warrants an entry.
3. Validated and reviewed the changes.
4. Created the required commit(s).
5. Pushed the branch to the remote.
6. Opened a PR/MR, or clearly reported why it could not be opened.

If any step is blocked by missing credentials, permissions, unavailable tooling, network failures, or repository restrictions, complete all safe steps that remain possible and explicitly report what is blocked. Never claim that a commit, push, or PR/MR succeeded unless it actually did.

### 6. Tasks That Do Not Modify the Repository

For questions, analysis, code reviews, and other tasks that do not require repository modifications, do not create unnecessary branches, commits, or PRs.

If a requested change cannot reasonably be represented in `CHANGELOG.md`, document the reason rather than adding a meaningless entry.

These rules are the default workflow. Follow them even when an individual task prompt does not explicitly mention Git workflow or changelog updates.

