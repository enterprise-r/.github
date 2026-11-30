# .github

This repository is public. Anyone working here, human or bot, follows
the stricter public-repository rule at `r/docs/system/git.md`. Internal
details are referenced only as R-Sys paths, never as private URLs and
never by copying their contents.

Shared workflows and defaults for the `enterprise-r` organization.

Repositories call the reusable workflows in `.github/workflows/` with a
thin caller. `fast-forward.yml`, `assign.yml` and `worklines-status.yml`
also run here, on this repository's own events.

A `/ff` comment on a pull request fast-forwards `main` and deletes the
head branch. After a successful land, linked issues in the same
repository are closed.

Worklines Status fails if the calling repository has no
`WORKLINES_TOKEN`. Review events that never change Status do not start
the job.

Secrets stay in the calling repository, or as organization secrets. They
are not stored in this repository.
