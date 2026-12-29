# Pull request reviews

Greptile is the only reviewer that can pass `ai-review`. The Tartan CI app
(ID `5880368`) posts this status through the webhook Lambda in `ci-infra`
under the `greptile` policy.

Every open PR sharing the same head commit needs its own approval. On each PR,
the latest decisive GitHub review from `greptile-apps[bot]` on that exact SHA
must be `APPROVED`. A dismissal or a request for changes withdraws approval.
Comments, pending reviews, other reviewers and other statuses can neither grant
nor veto this check.

For each new head SHA, verify fresh Greptile approval and confirm that Tartan CI
reports `ai-review` as successful. Address review feedback and ensure all other
required checks pass before merging.
