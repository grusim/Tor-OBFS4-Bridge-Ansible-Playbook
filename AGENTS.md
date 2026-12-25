# Infrastructure deployments

- Implement and test changes end to end in IaC. Review, merge into `main` and publish before deployment. Merge, push and deployment each require approval.
- Deploy only from the clean primary checkout on `main` after verifying HEAD matches the published `main` tip. Rebuild deployment inputs there. Never deploy from a linked worktree, even on `main`.
- Verify deployed resources against published `main` and report drift. Repeat the full IaC, review, merge, publish, deploy and verify cycle for fixes. Never patch live resources by hand.
