---
name: github-issues
description: Create or reuse labeled GitHub issues from agreed Markdown feature requests and Issue Planner drafts using gh.
---

1. Check `git remote get-url origin` and `gh auth status`. For this project expect `bkuehnis/se2_from_scratch`. Confirm a different destination before creating issues. Pass `--repo OWNER/REPO` on scoped GitHub CLI commands.
2. Use [the issue template](issue-template.md). Use stable keys such as `FR-02-01` in titles and add the matching HTML marker to bodies. If the Markdown request has no GitHub permalink yet, reference its ID and repository-relative path. Include relevant acceptance criteria and verification commands directly in the issue.
3. Query existing labels and create only missing ones using `gh label create`. Use `feature` for feature work and applicable area labels from `frontend`, `backend`, `testing`, `ci`, `documentation`, `deployment`, and `blocked`. Preserve existing label definitions.
4. Before every create, look for the ticket key across open and closed issues and inspect matching bodies for the marker. Use `gh issue list --state all --search 'FR-02-01 in:title'` for the initial lookup. When search indexing may lag, use paginated repository issues via `gh api --paginate 'repos/OWNER/REPO/issues?state=all&per_page=100'` and exclude pull requests. Reuse the unique match. On an ambiguous or failed write, look up the result before retrying.
5. Save the prepared body as a temporary Markdown file and use `gh issue create --title ... --body-file ... --label ...`. Resolve intra-feature dependencies to issue numbers. Return all verified issue URLs and record them in the feature request once the delivery branch is available. Leave closure to the linked PR.
