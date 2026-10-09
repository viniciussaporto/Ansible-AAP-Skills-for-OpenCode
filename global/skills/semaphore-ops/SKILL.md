---
name: semaphore-ops
description: "Operating the self-hosted Semaphore UI at http://semaphore.home through its MCP server or REST API - finding projects, task templates, inventories, repositories, environments and key-store entries; launching and monitoring tasks; reading task output; stopping tasks; creating or updating templates, inventories and schedules; and diagnosing failed runs. Use whenever a request mentions Semaphore, a template or task id, running a playbook 'on the real hosts', scheduling a playbook, or why a Semaphore run failed."
metadata:
  version: "1.0.0"
---

# Semaphore UI operations

## Object model
Project → Repositories (git source, branch) + Inventories + Environments (extra vars / env JSON) + Key Store (SSH keys, become passwords, vault passwords) → Task Templates (playbook path + those four) → Tasks (runs) and Schedules (cron). Access is per project and per user role.

## Launching work
1. Identify project and template by listing, never by assumed ids.
2. Read the template: playbook path, repository branch, inventory, environment, whether it allows CLI args / branch override / check mode.
3. For anything that changes hosts, run first with check mode (`--check --diff` as CLI args if the template allows them) and read the diff.
4. Launch the real run; poll task status until `success`, `error` or `stopped`; fetch the output.
5. Report: task id, status, duration, changed/failed host counts from the recap, and the link `http://semaphore.home/project/<p>/history`.

## Reading a failed task
- Go to the first `fatal:` or `FAILED!` line, not the last line.
- Map it with the `ansible-debugging` error table (UNREACHABLE, become, undefined variable, missing collection, templating).
- Semaphore-specific causes: wrong repository branch; inventory points at a stale file; environment JSON invalid; key-store entry wrong type (SSH key vs login/password); `requirements.yml` not installed because the template's repository lacks `collections/requirements.yml`; runner lacks Python deps.
- File the finding with `issue-tracking` when it needs a code change.

## Changing Semaphore objects
- Templates, inventories, environments and schedules can be created or updated through the MCP. Before updating, read the object and keep its JSON in the reply so it can be restored.
- Key Store: create entries only when the user supplies the secret through the UI; never pass a secret value through chat or tool arguments.
- Prefer changing the playbook in git (via Gitea) over overriding behaviour with template extra vars.

## REST fallback (if an MCP tool is missing)
Auth header `Authorization: Bearer <token>`. Useful paths: `GET /api/projects`, `GET /api/project/{id}/templates`, `POST /api/project/{id}/tasks` with `{"template_id": N}` (optional `debug`, `dry_run`, `diff`, `playbook`, `environment` per version), `GET /api/project/{id}/tasks/{task_id}`, `GET /api/project/{id}/tasks/{task_id}/output`. Field names vary between Semaphore releases: check the instance's API docs before relying on optional fields.

## Rules
- Never launch a template against `all` hosts without stating the host count first.
- A green task with `changed` on every run is an idempotency bug: open an issue.
- Schedules: state the cron expression in words and the timezone the Semaphore server uses.
