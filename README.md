# PRM Auto Deploy

Bulk-create game servers from Admin → Servers: choose egg + donor install, open N instances with hardlinked shared game files and independent per-server config.

Requires a host helper when the panel user cannot write Wings volumes (`share.sh` / `helper.py`, default `http://prm-share-helper:8099`). Override with `PRM_SHARE_HELPER_URL` / `PRM_VOLUMES`.

Allocations use the node IP and the next free port. Failed shares roll back the server record.

## Install

```bash
blueprint -install prmautodeploy
```
