---
name: restart-after-disk-2027-01-01
description: Open item after the 2027-01-01 disk upgrade - C: not yet extended; delete once done
metadata:
  node_type: memory
  type: project
  originSessionId: 2bb95fe2-2492-44e5-a615-8330b98f35a9
  modified: 2027-01-02T01:16:14.544Z
---

Factory restarted 2027-01-01 after the VM disk grew to 500 GiB ([[factory-disk-limit]]). Still open:
C: is still 249 GB because the 1 GB recovery partition (number 4) sits right after it. Extending needs an administrator
prompt, which is Stewart's. Free space was 59 GB on the evening of 2027-01-01. Delete this note once C: is extended.
