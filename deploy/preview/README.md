# The preview chart

orqestrai-infra deploys this chart once per open pull request, from the PR's head commit, in
the namespace `meal-prep-pr-<n>`, on the tailnet as `meal-prep-pr-<n>`. It sets `pr`, `sha` and
`host`. CI only builds and pushes the images (`ghcr.io/saculo/meal-prep-<app>:pr-<n>-<sha>`);
closing the PR deletes the preview. verify runs e2e against it once `/version` returns the PR's
head commit.

Today it runs a placeholder web server and an empty Postgres, until the apps exist.
