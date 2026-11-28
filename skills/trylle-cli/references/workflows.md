# Trylle CLI workflows

Use these recipes after reading the core workflow in `SKILL.md`. Replace placeholders and run leaf `--help` before consequential writes.

## Contents

- [Authenticate safely](#authenticate-safely)
- [Create and publish a repository](#create-and-publish-a-repository)
- [Open and manage a pull request](#open-and-manage-a-pull-request)
- [Review and merge a pull request](#review-and-merge-a-pull-request)
- [Triage issues](#triage-issues)
- [Work with a PR stack](#work-with-a-pr-stack)
- [Diagnose CI](#diagnose-ci)
- [Clear a broken CI cache](#clear-a-broken-ci-cache)
- [Dispatch a workflow](#dispatch-a-workflow)
- [Sync a mirror or force a sync](#sync-a-mirror-or-force-a-sync)
- [Manage variables and secrets](#manage-variables-and-secrets)
- [Use an uncovered public API endpoint](#use-an-uncovered-public-api-endpoint)
- [Attach screenshots and videos](#attach-screenshots-and-videos)
- [Run coding agents with Magic Sessions and Tasks](#run-coding-agents-with-magic-sessions-and-tasks)
- [Coordinate a project](#coordinate-a-project)

## Authenticate safely

Inspect current status first:

```bash
try auth status --json
try whoami --json
```

If no credential is configured, have the user create an API key in Trylle and place it in the environment outside the command transcript. Then save and clear it:

```bash
try auth login --json
unset TRYLLE_API_KEY
```

Do not inspect a token with `try auth token --show` during routine diagnosis. The masked `try auth token --json` output is sufficient to identify the credential source.

## Create and publish a repository

1. Confirm the target organization and role:

   ```bash
   try org view OWNER --json
   try repo view OWNER/NAME --json
   ```

   Continue past the expected `404` only when creating a new repository.

2. Review creation flags and create with explicit visibility and branch:

   ```bash
   try repo create --help
   try repo create NAME --owner OWNER --public --auto-init \
     --default-branch main --description "DESCRIPTION" --json
   ```

3. Clone through Trylle and enter the checkout:

   ```bash
   try repo clone OWNER/NAME DIRECTORY --json
   cd DIRECTORY
   try repo context --json
   ```

4. Make and verify local changes with `git`, then push the branch.

5. Re-read the repository and return its URL:

   ```bash
   try repo view OWNER/NAME --json
   try browse repo -R OWNER/NAME
   ```

If the server initializes the repository, clone that history instead of creating an unrelated local root commit.

## Open and manage a pull request

1. Inspect context and ensure the branch exists on `origin`:

   ```bash
   try repo context --json
   git status --short --branch
   git push -u origin HEAD
   ```

2. Check for an existing PR:

   ```bash
   try pr current --json
   ```

   A nonzero `no open pull request found` result is the expected absence case. Use the `currentPullRequest` field from `try repo context --json` when a JSON `null` is easier to handle.

3. Create a PR with explicit base and a body file:

   ```bash
   try pr create --title "TITLE" --base main --body-file /path/to/body.md --json
   ```

4. Verify and return a URL:

   ```bash
   try pr status NUMBER --json
   try browse pr NUMBER
   ```

Use `--draft`, repeated `--label`, `--assignee`, and `--reviewer` flags only when requested. Do not create a second PR when `try pr current` finds one.

## Review and merge a pull request

1. Read the PR, structured diff, and live status:

   ```bash
   try pr view NUMBER -R OWNER/NAME --json
   try pr diff NUMBER -R OWNER/NAME --json
   try pr status NUMBER -R OWNER/NAME --json
   ```

2. Submit exactly one review event:

   ```bash
   try pr review NUMBER -R OWNER/NAME --approve --body-file /path/to/review.md --json
   ```

   Replace `--approve` with `--request-changes` or `--comment` when appropriate.
   For comments anchored to changed lines, follow
   [inline-reviews.md](inline-reviews.md) and include the PR head commit SHA.

3. Before merging, re-run status and confirm the method and branch-deletion choice. Then execute only when authorized:

   ```bash
   try pr merge NUMBER -R OWNER/NAME --method squash --delete-branch --json
   ```

4. Verify the merged state with `try pr view` and return `try browse pr`.

## Triage issues

Start with a sufficiently large page and then inspect candidates:

```bash
try issue list -R OWNER/NAME --state open --per-page 100 --json
try issue view NUMBER -R OWNER/NAME --json
try issue timeline NUMBER -R OWNER/NAME --json
```

Apply additive label changes when unrelated labels must remain:

```bash
try issue label NUMBER -R OWNER/NAME --add triage --remove needs-info --json
```

Use `--set` only when replacing the entire label set is intentional. After comments, label changes, closing, or reopening, re-read the issue and return its `try browse issue` URL.

## Work with a PR stack

Create each dependent branch from its intended parent:

```bash
try stack create feature/child --json
```

After opening the PR, record the parent relationship:

```bash
try stack track --pull CHILD_NUMBER --parent PARENT_NUMBER --json
try stack log --json
```

Navigate or update the current branch:

```bash
try stack prev --json
try stack next --json
try stack restack --json
try stack sync --pull PARENT_NUMBER --json
```

`restack` performs a git rebase and can stop on conflicts. Inspect the working tree before it, preserve local changes, and resolve or abort conflicts deliberately. `stack submit` pushes `HEAD` and creates a PR if none exists, so treat it as both a git and platform write.

## Diagnose CI

1. List recent runs and select the exact run ID:

   ```bash
   try ci list -R OWNER/NAME --limit 20 --json
   try ci view RUN_ID --json
   ```

2. Read logs:

   ```bash
   try ci logs RUN_ID
   ```

3. Wait for a run to finish. `watch` polls until the workflow run or job ends; `--exit-status` exits non-zero unless it succeeded, and `--json` prints only the final run:

   ```bash
   try ci watch RUN_ID --exit-status
   ```

4. Re-run a finished run as a new run (the old run is not modified), optionally watching it. The platform rebuilds the run from its stored request; secrets are resolved afresh:

   ```bash
   try ci restart RUN_ID --watch
   ```

5. Cancel only after confirming the run is active and the user intended cancellation:

   ```bash
   try ci cancel RUN_ID --json
   ```

Run IDs accept either a workflow run (`try ci runs`) or a single job (`try ci list`). Logs are per job: use the job ID that `watch` prints.

## Clear a broken CI cache

A job that fails while restoring a cache (`actions/cache` or a `setup-*` action reporting a corrupt archive, `tar` or `zstd` decoding errors, or an install that breaks on restored files) keeps failing until the entry is deleted: every later run restores it again.

1. Find the entry. The restore step's log names the key it looked up; restore keys also match by prefix, so the restored entry can be an older key with the same prefix. List newest first, filtered by the key or its prefix:

   ```bash
   try cache list -R OWNER/NAME --key-prefix nub-Linux-X64- --json
   try cache view CACHE_ID -R OWNER/NAME --json
   ```

   Match the entry by its size (the restore log prints `Cache Size`) and its creation time. `try cache usage` sums the repository's caches.

2. Delete only that entry (needs write access to the repository). It is invalidated at once: later runs no longer restore it and can save its key again.

   ```bash
   try cache delete CACHE_ID -R OWNER/NAME --json
   ```

   `--key KEY` deletes every version of one key. `--key-prefix PREFIX` and `--all` can remove many entries and need `--yes` when not running interactively; confirm the scope with the user first.

3. Re-run the failed jobs with `try ci restart RUN_ID --watch`.

If the command reports entries that are not deleted yet, they are already invalidated; run the same command again to finish removing their archives. Caches belong to the repository, not to a branch: a pull request's run can restore an entry the default branch saved, and the other way round.

## Dispatch a workflow

1. Discover the dispatchable workflows and their inputs at the ref you will run on. Each input lists its type, whether it is required, its choices, and its default:

   ```bash
   try ci dispatch -R OWNER/NAME --ref main --json
   ```

   `--ref` takes a branch name or a full `refs/heads/...` or `refs/tags/...` ref and defaults to the repository's default branch. Only enabled workflows with a `workflow_dispatch` trigger are listed, from both `.trylle/workflows` and `.github/workflows`.

2. Confirm the workflow and input values with the user when the run deploys, releases, or otherwise acts outside CI. Then dispatch, naming the workflow by path, file name, or display name:

   ```bash
   try ci dispatch deploy -R OWNER/NAME --ref main \
     -f environment=staging -f dry_run=true --json
   ```

   Unknown inputs, values outside a choice list, and malformed booleans or numbers are refused before anything runs. Omitted inputs take their declared defaults. A missing required input fails with the `-f` flags to add (`--json` and `--no-prompt` never prompt). The run starts at the commit the inputs were read at.

3. Follow the new run with `try ci watch RUN_ID --exit-status`, or pass `--watch` to dispatch and wait in one step.

## Sync a mirror or force a sync

1. Read the sync state first:

   ```bash
   try repo mirror status -R OWNER/NAME --json
   ```

   `kind` is `pull_mirror` (a read-only copy of a source repository), `github_sync` (two-way sync with a GitHub repository), or `none`. For a GitHub sync, `githubSync.conflicts.items` lists refs that diverged on both sides, with each side's SHA.

2. A stalled GitHub sync usually needs a repair, not a force. This rewrites no refs:

   ```bash
   try repo mirror sync -R OWNER/NAME --json
   ```

3. Forcing overwrites refs. Pick the direction the user asked for:

   - `force-pull`: on a pull mirror, refetch the source now and replace the mirror's refs. On a GitHub sync, make GitHub win every conflicting ref.
   - `force-push`: GitHub sync only. Make Trylle win every conflicting ref. Pull mirrors refuse it.

   A GitHub sync with no conflicts has nothing to force, and both commands say so.

4. Preview without the flag. Nothing changes, and the command exits non-zero with the refs it would overwrite:

   ```bash
   try repo mirror force-push -R OWNER/NAME
   ```

5. Show that preview to the user. Only after they approve that direction, run it with `--confirm-destructive`:

   ```bash
   try repo mirror force-push -R OWNER/NAME --confirm-destructive --json
   ```

   For a GitHub sync, the resolution covers exactly the conflict set from the preview. If the conflicts changed meanwhile, the command refuses, overwrites nothing, and asks you to review them again.

6. Re-run `try repo mirror status` to follow the resolution (`activeResolution`) or the mirror's last pull.

## Manage variables and secrets

Read metadata and exact help first:

```bash
try actions variable list -R OWNER/NAME --json
try actions secret list -R OWNER/NAME --json
try actions secret set --help
```

Plain variables can be set directly when they are not sensitive:

```bash
try actions variable set NAME VALUE -R OWNER/NAME --json
```

For a secret, require the value to already exist in an environment variable and keep the value out of the recorded command:

```bash
try actions secret set NAME "$SECRET_VALUE" -R OWNER/NAME --json
unset SECRET_VALUE
```

Re-list metadata to verify. Use `try org secret ORG ...` or `try actions secret ... --org ORG` for organization scope.

## Use an uncovered public API endpoint

1. Confirm no first-class command covers the operation.
2. Inspect the public API contract and use a `/v1` path only.
3. Start with a GET and `--json` when possible:

   ```bash
   try api /v1/example -q owner=OWNER -q repo=NAME --json
   ```

4. For writes, prefer a JSON file or stdin over complex inline fields:

   ```bash
   try api /v1/example -X post --input /path/to/body.json --json
   ```

5. Re-read the affected resource with a first-class command or a GET request.

## Attach screenshots and videos

`--attach FILE[#ALT TEXT]` works like gh's: repeat it for several files (up to 50). Supported: png, jpg, jpeg, gif, webp, svg (up to 5 MiB) and mp4, mov, webm (up to 100 MiB).

```bash
try issue create -R OWNER/NAME --title "Login fails" --body-file body.md --attach './login.png#The login error state'
try pr comment 12 --attach ./before.png --attach ./after.png
try pr review 12 --comment --body "See inline" --commit-id SHA --comments-file comments.json --attach ./shot.png
```

A body that references an attached file, such as `![alt](./login.png)`, has that reference rewritten; other files are appended. `issue create`/`pr create` create the item first and then write the final body, so on a partial upload failure the item exists and the command exits non-zero with its URL. Uploads work with a CLI key, or with a run-scoped bot token that holds an issue or pull request writing scope (`issues:comment`, `pulls:comment`, or broader).

## Run coding agents with Magic Sessions and Tasks

```bash
try task create -R OWNER/NAME -p "Fix the flaky login test" --json   # waits until an agent starts
try task send SESSION_ID AGENT_ID -p "Also update the changelog" --json
try session list --json
try session logs SESSION_ID          # prompts, replies, tool calls so far
try session logs SESSION_ID --follow # keep streaming live activity (Ctrl-C to stop)
try session logs SESSION_ID --json   # one decoded record per line, for scripts
try session diff SESSION_ID          # saved diff once the session pauses
try session pause SESSION_ID --json
```

`task create` reuses a compatible running session or starts one and waits until an agent picks the task up; it does not wait for the agent to finish, so follow progress with `session logs --follow` (`--task AGENT_ID` narrows it to one agent, `--stream control` shows session lifecycle instead). Session `delete` is permanent and needs `--yes`; `pause --force` may lose unsaved work. `session ssh` and `session desktop` grant interactive access, so run them only when the user asks.

## Coordinate a project

A project's orchestrator turns the brief into tracker items, starts workers on them, and keeps the feed current. With a project id `P`:

```bash
try project view P --json            # brief, attached repositories (re-read before code work), tallies
try project resource list P          # shared library; resource view P ID -o PATH saves a file
try project item list P              # tracker by column; --status todo narrows it; --json for scripts
try project feed P --limit 20        # newest first, with event ids; --before ID pages back, --all reads everything
try project capabilities P           # providers and models workers may use, and the project default
try project item create P -R OWNER/NAME --title "..." --body-file issue.md   # files a real issue
try project item adopt P 42 -R OWNER/NAME            # track an existing issue
try project item move P '#42' todo                   # backlog, todo, in-progress, in-review, done, canceled
try project item start P '#42' --provider codex --model MODEL   # worker implements it and opens a PR
try project post P -m "Plan: ..."                    # note for the humans
try project feed P --wait --timeout 30m              # block until someone reacts, then read what arrived
```

Write issue bodies with enough context that a worker can implement them without asking. Repositories can be attached after the project starts; clone a newly attached one with `try clone OWNER/NAME`. A provider other than the project default needs `--model`; pick it from `try project capabilities P`. A worker links its pull request and reports back with:

```bash
try project item attach-pr P ITEM_ID PR       # PR as a number, OWNER/NAME#N, or URL; moves the item to in_review; the first PR wins
try project post P -m "Done: ..." --item ITEM_ID --as-worker
```
