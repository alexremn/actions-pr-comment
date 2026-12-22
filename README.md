# actions-pr-comment

Create, update, or delete pull request comments from GitHub Actions.

This action lets you post a comment on a pull request, update a previously posted comment in place, or clean it up — all identified by a hidden tag embedded in the comment body.

## Quick start

```yaml
on: [pull_request]

permissions:
  pull-requests: write

jobs:
  comment:
    runs-on: ubuntu-latest
    steps:
      - uses: alexremn/actions-pr-comment@v1
        with:
          message: |
            Hello from CI :wave:
          comment-tag: greeting
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `message` | Conditional | — | Comment body. Exactly one of `message` or `file-path` is required (except `delete` mode, which ignores both). Bodies over GitHub's limit of 262,144 bytes are truncated with a notice and a warning. |
| `file-path` | Conditional | — | Path to a file whose contents become the comment body. The file must not be empty. It must not be a symbolic link, and inside the workspace no directory on its path may be one either. |
| `github-token` | No | `${{ github.token }}` | GitHub token used to read and write comments. |
| `reactions` | No | — | Comma-separated reactions to add to the comment. If one cannot be added, the step warns instead of failing. Allowed values: `+1`, `-1`, `laugh`, `confused`, `heart`, `hooray`, `rocket`, `eyes`. |
| `pr-number` | No | Event context | Target pull request number (positive integer). Defaults to the PR/issue number from the triggering event. Events without one, such as `workflow_run` or `push`, need it set. |
| `comment-tag` | No | — | Hidden identifier (`<!-- actions-pr-comment:TAG -->`) embedded in the comment to find, update, or delete a previous comment. Only comments written by the same account as `github-token` are matched, so a tag planted by someone else is ignored. The marker must be the last thing in the comment, which is how the action writes it, so a comment that merely mentions the marker is never touched. Markers that appear inside the body text itself are neutralized, so a body cannot claim another tag. Must not contain `-->`. |
| `mode` | No | `upsert` | One of `upsert`, `recreate`, `delete`, `delete-on-completion`. |
| `create-if-not-exists` | No | `true` | When the tagged comment is not found, create it (applies to `upsert` and `delete-on-completion`). `true` or `false`, case-insensitive; any other value is treated as `false` with a warning. |

## Outputs

| Output | Description |
|---|---|
| `id` | The comment ID. |
| `body` | The final comment body. |
| `html-url` | The URL of the comment on GitHub. |

The outputs are empty when no comment was written: in `delete` mode, or when `create-if-not-exists` is `false` and there was nothing to update.

The `body` output can contain untrusted text, such as a PR title included in the message. Pass it to scripts through `env:` and never interpolate `${{ steps.<id>.outputs.body }}` directly into a `run:` command:

```yaml
- run: echo "$BODY" > comment.md
  env:
    BODY: ${{ steps.comment.outputs.body }}
```

## Modes

If parallel runs each create the comment, there can be more than one with the same tag. `upsert` and `delete-on-completion` then update the oldest one and remove the others, while `recreate` and `delete` remove all of them. To avoid parallel runs racing in the first place, give the workflow a concurrency group per pull request:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number }}
```

Without one, a run's outputs can point at a comment that a parallel run then removes as a duplicate.

### upsert

Finds the tagged comment and updates it in place. If no tagged comment exists and `create-if-not-exists` is `true` (the default), a new comment is created. Without a `comment-tag` there is nothing to find, so every run posts a new comment (or none, if `create-if-not-exists` is `false`). This is the default mode and is suitable for comments that should be kept current throughout a workflow run.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    message: Build passed.
    comment-tag: build-status
    mode: upsert
```

### recreate

Posts a fresh comment, then deletes the existing tagged one (and any duplicates). Use this when you want a clean comment rather than an in-place edit, for example to reset the position in the comment thread.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    message: Fresh report attached.
    comment-tag: report
    mode: recreate
```

### delete

Deletes the tagged comment, including any duplicates. If no matching comment is found, the step is a no-op. No `message` or `file-path` is needed.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    comment-tag: build-status
    mode: delete
```

### delete-on-completion

Creates or updates the comment immediately (same as `upsert`), then automatically deletes it in a post step when the job finishes. This is useful for ephemeral status comments that should not linger after the job completes. The deletion is handled by the action's post step — no extra step is required.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    message: Tests are running, please wait...
    comment-tag: in-progress
    mode: delete-on-completion
```

## Reactions

Add emoji reactions to the posted comment by providing a comma-separated list of reaction names.

Allowed values: `+1`, `-1`, `laugh`, `confused`, `heart`, `hooray`, `rocket`, `eyes`.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    message: Deployment complete!
    comment-tag: deploy
    reactions: rocket,heart
```

## File content

Use `file-path` instead of `message` to read the comment body from a file. This is handy for posting generated reports or multi-line output.

```yaml
- uses: alexremn/actions-pr-comment@v1
  with:
    file-path: ./report.md
    comment-tag: coverage-report
```

## Permissions

The workflow must grant write access to pull requests:

```yaml
permissions:
  pull-requests: write
```

The default `github-token` (`${{ github.token }}`) is sufficient for all operations — no extra configuration is needed.

### Pull requests from forks

On `pull_request` events from a fork, GitHub normally keeps `github.token` read-only whatever `permissions` says, so commenting fails with `Resource not accessible by integration`. Either skip the step for them:

```yaml
if: github.event.pull_request.head.repo.full_name == github.repository
```

or comment from a separate `workflow_run` workflow, which runs with a writable token, and pass the number through `pr-number`. Two rules keep that safe:

- The fork controls everything its run hands over, including the pull request number. Before using the number, check that it is digits only and that the head commit of that pull request equals `github.event.workflow_run.head_sha`. Otherwise a fork can write to, or overwrite your tagged comment on, any other pull request. The comment text stays untrusted either way.
- Never check out or run the pull request's code in a `workflow_run` or `pull_request_target` job.

Dependabot pull requests also start with a read-only token, but the `permissions` block above is enough for them.

### Changing tokens

When `comment-tag` is set, the action asks GitHub which tagged comments were written by the token's own account and ignores the rest. If you switch tokens (for example from a personal access token to `github.token`), comments written by the old token are no longer matched and a new comment is created.

## Development

Install dependencies:

```bash
npm ci
```

Run the test suite:

```bash
npm test
```

Type-check without emitting:

```bash
npm run typecheck
```

Build the action bundle:

```bash
npm run build
```

After any change to `src/`, you must rebuild and commit the regenerated `dist/` directory. CI enforces that `dist/` is up to date with the source.
