# test

A trial of a `merge-when-green` workflow in a public repository: which of its triggers GitHub blocks there, and which Actions policy allows them.

- `.github/workflows/merge-when-green.yml`: the workflow under trial. It squash-merges a pull request labelled `merge-when-green` once `Gate` is green on its head.
- `.github/workflows/gate.yml`: a stand-in for a test run.
- `.github/workflows/other-target.yml`: a second workflow on `pull_request_target`, to see what the policy leaves blocked.
