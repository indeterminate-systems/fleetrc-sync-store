# Replica test report

Run: 2026-12-06T22:57:39Z, session claude/project-thread-mqq2gm, Nix-Portable environment.

## Step 1: starting state
- `ls /home/user`: 000.02-fleetrc, fleetrc-sync-store
- `/etc/fleetrc/role`: nix
- 000.02-fleetrc: branch claude/project-thread-mqq2gm, HEAD 8eeae51
- fleetrc-sync-store: branch claude/project-thread-mqq2gm, HEAD 87c7d23

## Step 3: restore
- Both repos already present, no clone needed.
- 000.02-fleetrc reset to claude/project-thread-gwj1gm from origin/main.
- `bash -lc 'fleetrc restore $S'` resolved to /nix/var/nix/profiles/fleetrc/bin/fleetrc, exit 0:

```
fleetrc: 000.02-fleetrc: fast-forwarded to the snapshot's unpushed commits
fleetrc: 000.02-fleetrc: untracked files restored (existing files kept)
exit 0
```

- Not in the output: restore also cloned /home/user/indeterminate-systems/nix-dev-environment-templates (main, 6829a69, matching its state.json) without logging it.

## Step 4: checks
- tools/vm-manifest.sh exists and is committed: HEAD 025ca50 "tools/vm-manifest.sh: print a stable manifest of a session's VM for diffing replicas" (the snapshot's recorded fleetrc_rev).
- tools/REPLICA-MARKER.txt exists (untracked), byte-identical to the snapshot copy: "replica test marker 2026-12-06T22:55:20Z".

## Step 5: manifest diff
58 lines; see replica.diff.
