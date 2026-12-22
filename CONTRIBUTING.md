* Workflow: GitHub Flow. Include the line "Workflow: GitHub Flow" in the README for each repository. Consider transitioning to Git Flow only if regular releases or support for multiple concurrent versions become necessary.
* All work must begin with an issue. Select one of the following templates: Feature, Bug report, or Task.
* Branch naming convention: `type/#issue-number-description`. Examples: `feat/#12-signup-page`, `fix/#31-timeout-verdict`, `chore/#5-ci-setup`, `docs/#7-adr-stack`. (Note: When using the terminal, enclose the branch name in quotes due to the `#` character.)
* Commit messages: `type(#issue-number): summary of changes`. Keep the subject line under 50 characters; the body is optional (with a limit of 72 characters per line). Use the following types: `feat`, `fix`, `refactor`, `docs`, `build`, `chore`, or `merge`. Example: `feat(#12): add sign-up page`.
* PR titles should follow the same format as commit messages. Since "Squash and Merge" is used, the PR title will become the final commit message on the `main` branch.
* PR bodies must follow the PR template; include "Closes #12" to ensure the corresponding issue is automatically closed upon merging.
* Do not merge any PR that has not passed CI checks.
* Reviews: The workflow guide requires "at least one approval," but you cannot approve your own PR. As a temporary exception while working alone, perform a "self-review" (thoroughly reading through the "Files changed" tab). Once a collaborator joins, update the branch protection rules to require at least one approval.
* Each PR should address a single issue and, ideally, contain no more than 400 lines of code.
* The `merge` type is rarely used under the current "Squash and Merge" structure. It would only be used for `develop` -> `main` merge commits if the workflow is transitioned to Git Flow.
