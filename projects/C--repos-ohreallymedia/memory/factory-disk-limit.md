---
name: factory-disk-limit
description: "All nine sessions working at once can fill the 249 GB C: drive; watch free space and limit lanes"
metadata:
  node_type: memory
  type: project
  originSessionId: 5d0decf5-1fa6-4a1a-844a-c90770bff364
  modified: 2027-01-01T15:09:00.125Z
---

On 2027-01-01, about an hour after all nine sessions were told to work at once, C: (249 GB) fell to 3 GB free and RAM to 4 GB. Database images, build outputs, worktrees and old temp files filled it.

**Why:** builds fail and Claude Code kills watchers when either runs out.

**How to apply:** when putting everyone to work, set limits up front (two lanes per session, database images one at a time) and check free space in the half-hourly check. Below 15 GB, broadcast a slow-down and prompt each session. See [[factory-machine-vm]].

Stewart said on 2027-01-01 they will add disk space the next time they stop the VM. Until then the limits stand; afterwards, check the new size (the C: partition may need extending inside Windows).
