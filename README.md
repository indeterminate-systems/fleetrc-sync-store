# fleetrc-sync-store

State store for Claude cloud sandboxes (formerly `mirrord-environments`). The sandboxes are temporary containers that we don't control,
so whatever is only inside one is lost when it stops. This repo keeps that state in Git.

What an environment **is** (roles, tools, setup scripts, network, variable names, `.claude` templates)
lives in [indeterminate-systems/000.02-fleetrc](https://github.com/indeterminate-systems/000.02-fleetrc).
This repo only holds what a session **had**.

## Layout

```
snapshots/<environment>/<UTC time>-<session id prefix>/
  meta.json                     when, which session, environment, role, fleetrc revision
  status.txt                    fleetrc status: role, tools, secret NAMES with set/MISSING
  tools.txt                     Nix profiles' contents and toolchain versions
  repos/<name>/state.json       remote, branch, HEAD, upstream of each checkout
  repos/<name>/unpushed.bundle  commits that were on no remote branch
  repos/<name>/changes.patch    uncommitted changes
  repos/<name>/untracked/       untracked, not-ignored files (up to 5 MB each)
  claude/                       ~/.claude memory and settings (transcripts only on request)
```

## Use

In a session that has both repos attached (fleetrc writes to the `fleetrc-sync-store` checkout by default):

```bash
fleetrc snapshot --commit          # writes here by default, then: git -C mirrord-environments push
fleetrc restore mirrord-environments/snapshots/<env>/<time>-<session>
```

`fleetrc snapshot` refuses to keep a snapshot if the value of any secret-looking environment variable
appears anywhere in it, including in unpushed commits. Secrets are never stored here.
