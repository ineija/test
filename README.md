# test

A trial of a `merge-when-green` workflow in a public repository: which of its triggers GitHub blocks there, and which Actions policy allows them.

- `.github/workflows/merge-when-green.yml`: the workflow under trial. It squash-merges a pull request labelled `merge-when-green` once `Gate` is green on its head.
- `.github/workflows/gate.yml`: a stand-in for a test run.
- `.github/workflows/other-target.yml`: a second workflow on `pull_request_target`, to see what the policy leaves blocked.

## Result (2026-12-23, public repository of a personal account)

- **Without an Actions policy,** every run on `pull_request_target` ends as `startup_failure` without a job. A label set after a green gate merges nothing, and a push leaves the label on until the next green gate, when the workflow refuses the merge and removes the label. A label set while the gate runs merges, through `workflow_run`.
- **With an active policy** that targets only `merge-when-green.yml` and allows `pull_request_target` and `workflow_run`, all three work: the label merges, and a push removes it.
- **That policy lifts the default for the whole repository:** `other-target.yml`, which it does not name, runs on `pull_request_target` too.
