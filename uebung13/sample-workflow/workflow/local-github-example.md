# Option A in VS Code

This example uses the future Company API request, FR-02. Run the commands from the repository root in VS Code's PowerShell terminal. Git for Windows and the project's JDK must be available.

## Sign in on Windows

```powershell
winget install --id GitHub.cli --source winget
```

Restart VS Code so its terminal inherits the updated PATH. Then sign in and verify the remote.

```powershell
gh --version
gh auth login --web --git-protocol https
gh auth setup-git
gh auth status
git remote -v
```

[GitHub CLI Windows installation](https://github.com/cli/cli/blob/trunk/docs/install_windows.md) · [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login)

## Issue, branch, tests and PR

After clarification, the Issue Planner writes an issue body with a Definition of Done. In this example it saves the draft as `company-api-issue.md`. The publishing skill looks for an existing matching issue before running the create command.

```powershell
gh label create backend --repo bkuehnis/se2_from_scratch --color 1D76DB --description "Backend implementation"
gh issue list --repo bkuehnis/se2_from_scratch --state all --search 'FR-02 in:title'
gh issue create --repo bkuehnis/se2_from_scratch --title "FR-02 · Company API" --label backend --body-file company-api-issue.md
```

Reuse an existing label or matching issue. After issue publication, start with a clean checkout and branch from the current remote `main`.

```powershell
git fetch origin
git switch -c feature/fr-02-companies origin/main
```

After implementation, stage only the intended files. The independent Test Agent runs the required suite against the staged candidate in a clean verification environment. Once the Maven wrapper exists, the backend suite can be run with `.\mvnw.cmd verify`. On macOS and Linux, use `./mvnw verify`. Include any additional acceptance checks required by the issue. Stop on a failed or unavailable check. When the exact staged tree passes, commit and push it. Replace `42` with the actual issue number.

```powershell
git diff --cached --check
git commit -m "Add Company API (refs #42)"
git push -u origin feature/fr-02-companies
gh pr create --repo bkuehnis/se2_from_scratch --base main --head feature/fr-02-companies --title "FR-02 · Company API" --body "Closes #42"
gh pr checks --watch
```

Merge after the PR checks and any required reviews pass. Rerun local verification if the candidate changes before a push.

## Where the VS Code UI fits

The **Source Control** tab shows the same working tree, staging area, and branches as the terminal. Use it to inspect diffs, stage selected files, commit after verification, and select **Publish Branch** for the first push. The **GitHub Pull Requests and Issues** extension adds issue and PR actions. For autonomous delivery, let the agent run Git and `gh` in the integrated terminal and use the tabs to observe the work. [VS Code Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview/) · [GitHub in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github)

## A minimal Git hook demo

In a scratch repository, make a file named `.git/hooks/pre-commit` with LF line endings and no extension. Use Git Bash on Windows for `chmod +x .git/hooks/pre-commit`. On macOS or Linux, use the same command in your shell.

```sh
#!/bin/sh
git diff --cached --check
```

Stage a new line with a trailing space and try to commit from either the terminal or Source Control. Git rejects the commit. Remove the trailing space, stage again, and retry. This demonstrates when the hook runs with a fast, deterministic check. The independent Test Agent still runs the full suite. [Git hooks reference](https://git-scm.com/docs/githooks)
