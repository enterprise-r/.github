# .github

This repository is public. Anyone working here, human or bot, follows
the stricter public-repository rule at `r/docs/system/git.md`. Internal
details are referenced only as R-Sys paths, never as private URLs and
never by copying their contents.

Shared workflows and defaults for the `enterprise-r` organization.

Repositories call the reusable workflows in `.github/workflows/` with a
thin caller. The fast-forward, assign and Worklines Status workflows
also run here, on this repository's own events.

A `/ff` comment on a pull request fast-forwards `main` and deletes the
head branch. After a successful land, linked issues in the same
repository are closed. The output `landed` lets a caller's later job
act on the land, since its push starts no other workflow.

A `/test` comment on a pull request starts that repository's CI. The
run posts a `CI (/test)` check on the head commit, in progress as soon
as it starts. Repositories add the action in `.github/actions/test-check`
to their CI, only on `workflow_dispatch`. The action accepts a `name`
input, default `CI (/test)`, so each job can post its own check.

Worklines Status fails if the calling repository has no
`WORKLINES_TOKEN`. Review events that never change Status do not start
the job.

Secrets stay in the calling repository. They are not stored in this
repository.
