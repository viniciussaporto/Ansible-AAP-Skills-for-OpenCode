---
name: nginx-proxy-manager-ops
description: "Managing the Nginx Proxy Manager instance at http://192.168.1.131:81 through its MCP server - proxy hosts, redirection hosts, streams, 404 hosts, SSL certificates (Let's Encrypt HTTP/DNS challenge, custom), access lists, and users; plus verifying routing with curl. Use whenever a request mentions Nginx Proxy Manager, NPM (the proxy, not the Node package manager), a reverse proxy or proxy host, a *.home or public hostname not resolving to the right service, certificates, or putting a homelab service behind HTTPS."
metadata:
  version: "1.0.0"
---

# Nginx Proxy Manager operations

"NPM" here always means Nginx Proxy Manager. Node's `npm` is a different thing; ask if the context is unclear.

## Before a change
1. Read the current object (`get` proxy host / certificate / access list) and keep its JSON in the reply: that is the rollback.
2. Check for an existing host with the same `domain_names` before creating one; duplicates break nginx config generation.
3. For certificates, confirm DNS for the name points where the challenge expects it.

## Proxy host fields that matter
| Field | Guidance |
|---|---|
| `domain_names` | list; one service per host |
| `forward_scheme` / `forward_host` / `forward_port` | upstream; use IP or stable DNS, not a DHCP name |
| `allow_websocket_upgrade` | on for Proxmox console, Gitea, Semaphore, VS Code server, anything with live UI |
| `block_exploits` | on by default |
| `certificate_id` + `ssl_forced` + `http2_support` + `hsts_enabled` | enable HSTS only once HTTPS works for every subdomain |
| `access_list_id` | restrict admin UIs to the LAN |
| `advanced_config` | raw nginx; keep minimal and comment why |

Proxmox upstream is `https` on 8006 with a self-signed certificate; set `forward_scheme: https`.

## After a change
Verify from the workstation: `curl -sS -o NUL -w "%{http_code} %{redirect_url}\n" http://<name>/` and the HTTPS equivalent (`-k` only for internal CAs you have not installed). Report the status codes. A 502 means the upstream is wrong or down; a 404 page from NPM means the host did not match.

## Rules
- Never modify or delete the host or access list that serves the NPM admin itself or your only path to it (port 81) without stating it first.
- Do not disable `block_exploits` or add `allow all` access lists as a fix.
- Certificate requests hit Let's Encrypt rate limits: do not retry a failing request in a loop; read the error.
