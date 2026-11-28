---
name: trylle-cli
description: Operate the Trylle git platform with the official `try` CLI. Use when an agent needs to authenticate to Trylle; inspect or manage repositories, pull requests, issues, stacked PRs, CI runs (dispatch workflows with inputs, watch, restart, cancel) and CI caches (list, delete a broken entry), pull mirrors and GitHub sync (status, sync, confirmed force-pull or force-push), actions secrets or variables, organizations, profiles, SSH keys, automations, bots, projects (tracker items, workers, activity feed, library, agent capabilities), or Magic Sessions and Magic Tasks (cloud coding agents); attach screenshots or videos to issues, PRs, comments, and reviews; print Trylle web URLs; call an uncovered public API endpoint; or use the ask, agent, explain, draft, and diff helpers.
license: Apache-2.0
metadata:
  author: Trylle
  version: "1.4.0"
---

# Trylle CLI, Skill Guide

## Overview

Use `try` as the primary interface for Trylle platform operations. Use `git` for local version-control work, but do not substitute GitHub-specific tooling for Trylle resources.

By invoking any script in this skill, you agree to the Terms of Use in `TERMS_OF_USE`.

## Workflow

## 1. Locate or install the binary

Use a local `trylle-cli` or `try` binary if possible. If it is not on PATH,

```bash
npm i -g @trylle/trylle-cli
```

One-time commands can be run via `npx trylle-cli`, example: `npx trylle-cli version`.
The rest of documentation will use `try` as a reference.

Other ways to get the binary:
```
# Homebrew Way (macOS and Linux, pre-built bottles)
brew tap trylle-labs/tap https://trylle.com/trylle/homebrew-tap
brew install trylle-labs/tap/trylle-cli

# Python Way
uv tool install trylle-cli

# Rust Way (slow and will build from source)
cargo install trylle-cli
```

## 2. Core usage

Important: CLI is tailored for humans to use, so you should add `--json` flag for agentic usage of commands.

1. Check authentication with `try auth status --json`. Its `kind` is `cli_key` for a person's key or `bot_token` for a run-scoped token (automation run, CI job, Magic Task, or Magic Session), and `botToken` then shows the token's scopes, repositories, and expiry. Never run `try auth token --show` or print tokens unless the user explicitly requests the secret material and the environment can handle it safely.
2. Resolve context with `try repo context --json` inside a checkout. Outside a checkout, pass `-R OWNER/NAME` to commands that support it or pass `OWNER/NAME` positionally to `try repo view`, `clone`, and similar repository commands.
3. Before a write, run `try <group> <command> --help`, validate identifiers and the intended scope, then execute only the requested mutation.
4. Re-read the affected resource. Return a web URL with `try browse repo|pr|issue` when it helps the user continue.

## Route the task

- Repositories and daily context: use `try status` for current user's summary and `try repo`.
- Pull requests and reviews: use `try pr`.
- Issue triage: use `try issue`.
- Dependent branches and pull requests: use `try stack`.
- CI status, logs, watching, and re-runs: use `try ci`. Start a `workflow_dispatch` run with `try ci dispatch`; without a workflow it lists the dispatchable workflows and the inputs each declares.
- CI caches (list, usage, delete a broken or stale entry): use `try cache`.
- Pull mirrors and GitHub sync: use `try repo mirror` (`status`, `sync`, `force-pull`, `force-push`).
- Cloud coding agents: use `try task` to start or follow up agents and `try session` for their workspaces.
- Projects (a goal, its repositories, a tracker of issues, an activity feed, and a library of files and links): use `try project`, including as a project's orchestrator or worker.
- Which providers and models agents may run: use `try session capabilities`, or `try project capabilities <project>` for a project's workers.
- The Trylle app around the session you run in (local or cloud): use `try app`. `try app open changes|files|terminal|pr` shows a tab of the session's panel, `try app open --pr <number|url|OWNER/NAME#N>` shows a pull request there, and `try app pr attach|detach|list` tracks pull requests with the session. A PR you create with `try pr create` inside a session is attached already. Show the reader something when it helps them follow the work, not after every step.
- Repository or organization configuration: use `try actions` or `try org`.
- Accounts and operations: use `try profile`, `try ssh-key`, `try automation`, or `try bot`.
- Resource links and uncovered public endpoints: use `try browse` or `try api` (`try api --list [FILTER] --json` lists every public endpoint with its parameters).
- Local AI and review helpers: use `try ask`, `try agent`, `try explain`, `try draft`, or `try diff`.
- The CLI itself: `try version` checks for and installs updates, and `try skill` installs or updates this skill for local agent CLIs.

Read [references/command-catalog.md](references/command-catalog.md) for the complete command map; run a leaf command's `--help` for its exact flags. Read [references/workflows.md](references/workflows.md) when creating or publishing a repository, opening or reviewing a pull request, triaging issues, handling stacks, diagnosing or dispatching CI, forcing a mirror sync, or changing secrets and settings. Read [references/inline-reviews.md](references/inline-reviews.md) before an automation submits or manages inline pull request review comments.

## Safety and output rules

- Treat repository deletion, PR merging or closing, issue closing, label replacement, key deletion, automation toggles, bot installations, repository renames or transfers, workflow dispatches, Magic Session deletion or force-pause, and secret changes as consequential operations. Show the exact target and inspect current state first.
- `try repo mirror force-pull` and `force-push` overwrite refs and can lose commits. Run the command without `--confirm-destructive` first: it changes nothing and prints the refs it would overwrite. Show that to the user, and add `--confirm-destructive` only after they approve that exact direction. Never switch between force-pull and force-push on your own.
- Keep credentials out of command literals, logs, files, commit messages, and chat. Use pre-existing environment variables for secret values and unset temporary variables afterward.
- Prefer `--body-file` to complex inline PR, review, issue, or comment bodies. Attach screenshots with `--attach FILE[#ALT]` (see workflows).
- Use `--json` whenever available. Human output is intended for terminal reading and may change formatting.
- Do not guess unsupported flags. The installed CLI's `--help` output is the source of truth.
- Do not use `try api` when a first-class command exists. For raw calls, use only the public `/v1` API path needed for the task.

## Installing or update the skill

If some of the skill files are missing or CLI reference map is outdated, use commands to update the skill:

```
# add
npx skills add trylle-labs/skills

# update
npx skills update trylle-labs/skills --skill trylle-cli
```

Or even using `uv`:
```
uvx upd-skill -g trylle-labs/trylle-cli
```

## Current CLI gotchas

- Repository inference depends on a recognizable git remote. Pass `-R OWNER/NAME` explicitly when inference is ambiguous.
- `try pr current --json` exits nonzero when the current branch has no open PR instead of returning JSON `null`. Use `try repo context --json` when absence is an expected state.
- `try pr review` requires exactly one of `--approve`, `--request-changes`, or `--comment`.
- `try pr review` also requires `--commit-id` when `--comments` or `--comments-file` submits inline comments.
- `try issue label --set` replaces the complete label set; `--add` and `--remove` preserve unrelated labels.
- `try stack submit` pushes the current branch to `origin` before creating the pull request.
- `try ci watch` polls until the run finishes. CLI 1.1.6 and earlier returned a single log snapshot instead.
- `try ci dispatch WORKFLOW` takes a path, file name, or display name, inputs as repeated `-f KEY=VALUE`, and `--ref` (a branch or a full `refs/tags/...` ref; defaults to the default branch). It refuses unknown inputs, invalid choices, booleans, and numbers, fills in defaults, and runs at the commit the inputs were read at. In a terminal it prompts for missing required inputs; agents should pass `--json` or `--no-prompt` so it fails and lists them instead.
- `try repo mirror` handles two kinds of sync. A pull mirror only pulls: `force-pull` refetches the source now and replaces the mirror's refs, and `force-push` is refused. A GitHub sync forces only while it has conflicting refs: `force-pull` lets GitHub win them and `force-push` lets Trylle win, and it refuses if the conflicts changed after the preview. `try repo mirror sync` repairs a stalled GitHub sync without rewriting refs. All of these need repository admin rights.
- `try repo delete` and `try repo transfer` require `--yes` when not interactive, and `try session delete` does too.
- `try cache delete` takes one cache id, `--key`, `--key-prefix`, or `--all`; the last two need `--yes` when not interactive. A delete that reports entries left over has invalidated them already; rerun it to finish.
- Bot tokens cannot be minted or listed from the CLI: the platform injects a run-scoped `TRYLLE_BOT_TOKEN`. Bot management (`try bot ...`) requires a person's CLI key, and only a bot's creator can `try bot edit` it; `--attach` uploads also work with a bot token that has a comment or write scope.
- `try session logs` reads session history, not a live shell; use `try session ssh` for a shell. Output is chronological and complete from the start of the session.
- `try app` works only inside a Trylle session (it reads `TRYLLE_SESSION_ID` and `TRYLLE_APP_ENDPOINT`); elsewhere it says there is no session to act on. A panel request shows at once when the reader is on that session and otherwise waits until they open it. A cloud session tracks Trylle pull requests only.
- `try project` takes a project id or exact name, and items by id or by the issue they track (`N`, `#N`, or `OWNER/NAME#N`). `item create` files a real issue; `item start` launches a worker agent in the project session and needs `--model` whenever `--provider` differs from the project default. `-R` defaults to the project's only repository. `try project delete` requires `--yes` when not interactive; it leaves issues, pull requests, and the orchestration session in place (archive that with `try session archive`).
- `try project feed --wait` blocks until new events arrive and then exits, so use it to wait on people instead of polling; add `--timeout` to bound the wait (it exits non-zero when nothing arrived). `--follow` streams until interrupted.
- `try project resource put --id` is safe to retry; different content under an existing id needs `--replace`.
- List filters such as PR author and issue labels may be applied to the returned page. Increase the page size or paginate before concluding that no matching item exists.
