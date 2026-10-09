---
name: proxmox-ops
description: "Managing the homelab Proxmox VE through its MCP server - nodes, QEMU VMs and LXC containers (list, status, start, stop, shutdown, reboot, clone, create, resize, migrate, delete), snapshots and backups, storage, templates, guest agent commands, and async task (UPID) tracking. Use whenever a request mentions Proxmox, PVE, a VM or CT id, an LXC, snapshots, vzdump backups, node resources, or provisioning a machine for Ansible."
metadata:
  version: "1.0.0"
---

# Proxmox VE operations

## Facts to get right
- The API lives on each node at `https://<node>:8006/api2/json` with a self-signed certificate unless replaced. `http://proxmox.home/` is only a UI entry point; the MCP talks to the node.
- Writes are asynchronous: the API returns a UPID. A change is done only when that task reports `OK`. Poll it, or use the MCP's wait option.
- VM ids are cluster-wide integers; names are not unique. Resolve name → vmid → node before acting.
- QEMU guest agent is needed for IPs, filesystem freeze during snapshot, and exec inside VMs; LXC containers do not use it.

## Before a change
| Change | Undo step first |
|---|---|
| Package upgrades / risky config inside a guest | snapshot `pre-<issue>-<yyyymmdd>` (include RAM only if needed) |
| Disk resize | snapshot; note that shrinking is not supported |
| Delete VM/CT | confirm vmid + name + node; check for a recent backup; list its snapshots and disks |
| Restore / rollback | state which data after the snapshot point will be lost |
| Migrate | check target storage and bridge exist on the target node |

## Common flows
- Provision for Ansible: clone from template → set cores/memory/net → cloud-init user/SSH key/IP (or DHCP) → start → wait for the guest agent → read the IP → add to inventory in git → run the baseline template in Semaphore.
- Health: node CPU, memory, storage usage (`rootfs`, each datastore %), failed tasks in the last 24 h, guests not running that are set to start at boot.
- Snapshot hygiene: list snapshots older than 14 days and report them; delete only when asked.

## Permissions model
Use a dedicated token (`user@pve!name`) with privilege separation, granting roles on `/` or a pool: `PVEAuditor` for read, plus `PVEVMAdmin` and `PVEDatastoreUser` for lifecycle. If a call returns 403, report the missing privilege instead of asking for the root token.

## Rules
- Always state `vmid (name) on node` in every action line.
- Never stop the VM or LXC that hosts Gitea, Semaphore or Nginx Proxy Manager without saying so explicitly first: it cuts off the tools you are using.
- Report the UPID and final status of every write.
