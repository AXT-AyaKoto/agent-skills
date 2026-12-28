---
name: use-github-cli
description: Use the GitHub CLI to work with GitHub.
---

You can use the `gh <command> <subcommand> [flags]` CLI to work seamlessly with GitHub.
Core commands include `issue`, `pr`, `repo`, `run`, `search`, and `api`.

## Get Structured Data

Human output from `gh` is column-formatted. If you want structured data:

- Run a command with `--json` and no field list to print the full set of available fields, then pick what you need.
- Add `--json field1,field2,...` for structured output.
- For `gh issue view` and `gh pr view`, use `--json ...,comments` to include comments in structured data.
- Use `--jq '<expr>'` for filtering without piping through a separate `jq`.

## Searching and Listing

The `gh search issues|prs|code|repos|commits|users` commands fully support GitHub’s search syntax.
Pass each qualifier as its own bare token, not as one quoted string. (ex. you should use `gh search issues repo:cli/cli is:open` rather than `gh search issues "repo:cli/cli is:open"`.)
Note that many search criteria also have dedicated flags (ex. `--repo`, `--author`, `--label`).
For `gh issue list --search "..."` and `gh pr list --search "..."`, the search query must be enclosed in quotation marks (as the value for the flag). Additionally, the search scope for these commands is limited to a single repository.

## Issues

You can work with issues using the `gh issue` subcommand.

- `gh issue create`: Creates a new issue.
    - Options: `--type <name>`, `--parent <number|url>`, `--blocked-by <number|url,...>`, `--blocking <number|url,...>`
- `gh issue edit`: Edits an issue.
    - You can edit multiple issues at once (e.g., `gh issue edit 23 34`), with the exception of `--add-sub-issue`.
    - Options: `--type <name>`, `--remove-type`, `--parent <n|url>`, `--remove-parent`, `--add-sub-issue <n,n>`, `--remove-sub-issue <n,n>`, `--add-blocked-by <n,n>`, `--remove-blocked-by <n,n>`, `--add-blocking <n,n>`, `--remove-blocking <n,n>`
- `gh issue list --type <name>`: Retrieves a list of issues filtered by issue type.
    - For `gh issue view` and `gh issue list`, the following fields can be used with the `--json` option: `issueType`, `parent`, `subIssues`, `subIssuesSummary`, `blockedBy`, and `blocking`.
    - `subIssues`, `blockedBy`, and `blocking` are returned as objects with the structure `{"nodes": [...], "totalCount": N}`. Since there is an upper limit on the number of items in `nodes`, you can determine whether any items have been omitted by comparing the length of the `nodes` array with the `totalCount`.

## Tips

- `gh` infers the repo from the cwd's git remotes. Pass `--repo OWNER/REPO` to override the resolved CWD repo.
- You can check your current authentication status using `gh auth status`. If an operation requires authentication but no credentials are found, please ask the user to authenticate by running `gh auth login`.
- List commands cap results. Commands such as `gh issue list`, `gh pr list`, and `gh search ...` allow you to specify the `--limit N` option (default: N=30).
- Use `gh run view <id> --log-failed` if you want to view the logs for the failed steps of a workflow run.
- You can fall back to `gh api repos/{owner}/{repo}/...` for anything `--json` doesn't expose.
    - The `{owner}/{repo}` placeholder will be filled in; however, specify it explicitly if you want determinism.
    - Review-thread comments on a PR: `gh api repos/{owner}/{repo}/pulls/{n}/comments` (`gh pr view --comments` shows issue-level comments only).
    - You can also use arbitrary GraphQL: `gh api graphql -f query='...' -F var=value`.
- Using `gh event listen`, you can monitor Pull Request events without polling.
- Use `gh <command> <subcommand> --help` for more information about a command.
