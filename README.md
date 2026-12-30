# .github

Shared workflows and defaults for the `enterprise-r` organization.

Repositories call the reusable workflows in `.github/workflows/` with a thin caller.
Bookkeeping also runs here, on this repository's own events, and Land through this repository's
own callers, `ff.yml` and `land-here.yml`.

Bookkeeping runs Assign, Worklines Status, Format and Lint, composite actions in
`.github/actions/`, as steps of one job, so an event bills one minute. Each keeps its own
events and runs whatever the others do; Format and Lint share one checkout and the
`.github/actions/tools` setup action. Worklines Status has one minute.

Assign assigns an issue or pull request opened with no assignee, but no issue in Draft or
Backlog.

Assign and Worklines Status leave out a pull request from a fork, and Worklines Status one from
Dependabot: their runs get a read-only token and no secrets. A fork's lands through a workline,
whose pull request they handle.

An approving review whose body is exactly `/ff` on a pull request, by an account with Maintain
or Admin on the repository, fast-forwards `main`, closes the linked issues in the same
repository and deletes the head branch. A comment, or a review that comments or requests
changes, lands nothing. `enterprise-r-bots` is refused. One of two workflows pushes:

- **Land**, on an r-land-gated repository (`r/sys/github/operations.md`), this one included,
  where the app `enterprise-r-land` is `main`'s only pusher. The repository's `/ff` job is only
  a signal, with no permissions. Its Land caller, on `workflow_run` of it, runs from `main` and
  calls Land with the run's head commit and `environment: land`, which only `main` may deploy
  from and which holds the app's key. Land needs an open pull request into `main` with that
  head, a maintainer's `/ff` approval of that commit and its checks passed, then the app
  pushes; a refusal is commented on the pull request. Land runs from this repository's `main`,
  so whatever lands here runs with that key.
- **Fast-forward** elsewhere, from the `Fast-forward` template: it runs from the pull request's
  branch and pushes with `GITHUB_TOKEN`. Its output `landed` lets a caller's later job act on
  the land, since its push starts no other workflow.

A `/test` comment on a pull request starts that repository's `ci.yml`; `/test <tag> ...` starts
each named `test-<tag>.yml` (`ci` for `ci.yml`), skipping `ci.yml` unless named, and refuses
fork or closed pull requests. GitHub leaves `workflow_dispatch` job runs out of pull request
checks, so each run posts its own check on the head commit, in progress as soon as it starts.
Repositories add the action in `.github/actions/test-check` to each CI job, first with
`status: in_progress` and last, under `always()`, with `status: completed`. It does nothing on
any other run. The `name` input, default `CI (/test)`, lets each job post its own check with a
name distinct from the job's.

A CI that builds on a push to `main` skips the build when it already succeeded on that commit,
as on the pull request of a fast-forward. A gate job runs the action in `.github/actions/built`
with the build job's name, only for a push of a commit pushed before; a squash is a new commit
and builds.

Tools (`.github/actions/tools`) installs the formatters and linters pinned in
`formatters/mise.toml` and `linters/mise.toml`, with one cache. A monthly Tools bump workflow
keeps both pin files current. `r/docs/system/formatters.md` documents Tools, Format and Lint.

Format checks a pull request's tracked Markdown, HTML and YAML, shell, Python, and JavaScript,
TypeScript, JSON and CSS files with Prettier, `shfmt`, Ruff and Biome, using the configs in
`formatters/`. A repository's `.prettierignore` holds for Prettier and Biome.

Lint checks a pull request's workflows with actionlint, its workflows and actions with zizmor
offline, and its tracked shell scripts with shellcheck, running `linters/lint` with the configs
there.

Worklines Status adds an open pull request to the org Project Worklines if it is not on the
board yet, and moves it when it opens, takes commits or changes draft state:

| Pull request | Status                                                          | Moves to         |
| ------------ | --------------------------------------------------------------- | ---------------- |
| draft        | any but Approved, Done                                          | In Progress      |
| not draft    | Todo, In Progress, none                                         | Ready for review |
| not draft    | Needs Work, last commit newer than the latest changes requested | Ready for review |
| any          | Approved, Done                                                  | stays            |

It also adds an open issue of type Workline to the board in Backlog, when the issue opens or
gets its type and is not on the board yet. People move it from there.

A missing option fails the run. So does a missing `WORKLINES_TOKEN`, which a caller passes as
`token`. Review events do not start the job.

Secrets live in each repository that runs a workflow, this one included, never in a workflow
file.

## Notice for enterprise-R members and bots

This repository is public. Anyone working here follows the stricter public-repository rule at
`r/docs/system/git.md`. Internal details are referenced only as R-Sys paths, never as private
URLs and never by copying their contents.
