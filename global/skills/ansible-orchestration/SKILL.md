---
name: ansible-orchestration
description: "Sequencing automation end to end - rolling and canary execution (serial, max_fail_percentage, any_errors_fatal), cross-host dependencies (delegate_to, run_once, wait_for, async), and Red Hat Ansible Automation Platform workflows: job templates, workflow job templates, approval nodes, surveys, schedules, notifications, set_stats artifacts, job slicing, webhooks, Event-Driven Ansible rulebooks, and AAP configuration as code with infra.aap_configuration / ansible.controller. Use when combining existing roles and playbooks into a process (patch cycle, deployment, DR failover, onboarding, incident remediation), when a request mentions workflows, approvals, schedules, rulebooks or 'trigger a job when', or when managing AAP objects from git. Individual role logic belongs to ansible-coding."
metadata:
  version: "1.0.0"
---

# Orchestrating with Ansible and AAP

## Overview
Orchestration is deciding order, batching, gates and failure policy across hosts and systems. Express it at the lowest layer that can: inside a play before a workflow, a workflow before a rulebook. Every added layer is another layer to debug at 3 a.m.

## Step 1 - map the process before building anything
Produce this table with the user. It becomes the workflow definition and the runbook.
| # | Step | Automation (JT/role) | Scope | Gate before | On failure | Rollback | Owner |
|---|---|---|---|---|---|---|---|
Also settle: blast radius per batch, maintenance window, who approves, what verifies "done" (post-checks), and how a half-completed run is safely re-run (idempotent steps plus skip guards).

## Step 2 - in-play orchestration
| Need | Construct | Notes |
|---|---|---|
| Rolling batches | `serial: [1, "10%", "100%"]` | canary → wave → rest; `max_fail_percentage: 0` stops the wave |
| Abort everything on first failure | `any_errors_fatal: true` | otherwise failed hosts drop out and the rest continue |
| Do once for the play | `run_once: true` + `delegate_to: <host>` | share results with `delegate_facts: true` |
| Wait for a port, reboot or service | `ansible.builtin.wait_for`, `wait_for_connection`, `ansible.builtin.reboot`, `ansible.windows.win_reboot` | set every timeout explicitly |
| Long-running task | `async: 3600`, `poll: 0`, then `async_status` with `until: job.finished` | check the module's async notes (e.g. `win_updates`) |
| Limit parallelism for one task | `throttle: 2` | API rate limits, DB migrations |
| Independent hosts, no lockstep | `strategy: free` | breaks `run_once` and `delegate_facts` assumptions |
| Retry a flaky step | `until: r is success`, `retries: 5`, `delay: 10` | retries hide problems; cap them |
| Stop this host, keep the rest | `meta: end_host` / `meta: end_play` | eligibility pre-checks |
| Phases in one entry point | separate plays, `import_playbook` | tags `pre`, `change`, `post` |
| Data across plays | `set_fact` + `hostvars`; `add_host` / `group_by` for dynamic groups | groups from `add_host` persist for the run |

Skeleton every change should follow:
```yaml
- name: Pre-checks          # hosts: all - validate, snapshot, drain; end_host if not eligible
- name: Change              # hosts: eligible - serial, block/rescue, handlers
- name: Post-validation     # hosts: eligible - assert health, un-drain
- name: Report              # hosts: localhost - set_stats, ticket update, notification
```
Rolling restart behind a load balancer: drain (`delegate_to: lb`) → change → health check (`uri` with `until: status == 200`) → un-drain, all inside `serial: 1` with `max_fail_percentage: 0`.

## Step 3 - AAP workflows
- **Nodes**: job template, nested workflow, project sync, inventory sync, approval (always set a timeout). **Edges**: success, failure, always. **Convergence** on nodes with several parents: `any` (default) or `all` for fan-in.
- **Data between nodes**: `ansible.builtin.set_stats: {data: {app_version: "1.2.3"}, per_host: false}` → job artifacts → extra vars for downstream nodes. Nothing else crosses nodes: not files, not facts, not registered vars.
- **Prompts**: workflow-level inventory, limit, extra vars and credentials propagate to nodes that prompt on launch. Surveys: typed fields, min/max, choices, `required`; secrets use the `password` type; validate again inside the play.
- **Concurrency**: `allow_simultaneous` off by default. Job slicing only when hosts are independent - each slice is a separate job, so `run_once` runs once per slice.
- **Schedules** are rrule strings with an explicit time zone. **Notifications**: started/success/failure/approval, webhook type for Teams, Slack, ITSM.
- **Webhooks**: GitHub/GitLab triggers on JTs and workflows; payload arrives as `tower_webhook_payload`.
- **Naming**: `<domain>-<action>-<scope>` (`linux-patch-rolling`, `wf-linux-patch-cycle-prod`); labels for org and environment.

Define workflows as code with `infra.aap_configuration` (the dispatch role consumes lists of objects; connection vars are `aap_hostname`, `aap_token` or username/password, `aap_validate_certs` - the legacy `infra.controller_configuration` used `controller_*` names):
```yaml
controller_workflows:
  - name: wf-linux-patch-cycle-prod
    organization: Platform
    inventory: prod-linux
    survey_enabled: true
    simplified_workflow_nodes:
      - identifier: precheck
        unified_job_template: linux-patch-precheck
        success_nodes: [approve]
      - identifier: approve
        approval_node:
          name: Change approval
          timeout: 3600
        success_nodes: [patch]
      - identifier: patch
        unified_job_template: linux-patch-rolling
        success_nodes: [postcheck]
        failure_nodes: [notify-fail]
      - identifier: postcheck
        unified_job_template: linux-patch-postcheck
      - identifier: notify-fail
        unified_job_template: notify-failure
```
Apply it from a job template that carries a "Red Hat Ansible Automation Platform" credential. It is idempotent: re-run to see drift. Bootstrap from an existing instance with `ansible.controller.export` / `awx export` or the `infra.aap_configuration_extended` filetree_create role, then promote dev → test → prod with the same YAML and per-environment vars. Verify variable names against the collection README for your version.

Launch from a playbook: `ansible.controller.job_launch` (with `wait: true`) or `ansible.controller.workflow_launch` - useful for cross-org fan-out.

## Step 4 - Event-Driven Ansible
```yaml
- name: React to monitoring alerts
  hosts: all
  sources:
    - ansible.eda.webhook:          # also kafka, alertmanager, url_check, range, aws_sqs_queue ...
        host: 0.0.0.0
        port: 5000
  rules:
    - name: Restart app on critical alert in prod
      condition: event.payload.severity == "critical" and event.payload.env == "prod"
      throttle:
        once_within: 10 minutes
        group_by_attributes:
          - event.payload.host
      action:
        run_job_template:
          name: app-restart
          organization: Platform
          job_args:
            limit: "{{ event.payload.host }}"
            extra_vars:
              alert_id: "{{ event.payload.id }}"
```
Actions: `run_job_template`, `run_workflow_template`, `run_playbook` (local only, avoid in prod), `set_fact`, `retract_fact`, `post_event`, `debug`, `print_event`, `shutdown`. Conditions: `all:` / `any:` lists, `event.x`, `events.m_0` / `events.m_1` for multi-event rules, `is defined`, `in`, `match`, `search`.
In AAP: project → decision environment (`de-minimal-rhel9` plus the source's Python deps) → credential (controller token with execute rights) → rulebook activation (restart policy, log level). 2.5+ event streams replace opening a webhook port: the gateway receives the call, verifies HMAC/basic/token, and forwards it to the activation.
Test locally first: `ansible-rulebook -r rulebook.yml -i inventory.yml --verbose` plus `curl -X POST localhost:5000/endpoint -d '{...}'`. Always throttle; a flapping alert otherwise becomes a job storm.

## Step 5 - cross-system steps
Pre → Change → Post → Close. Typical nodes: open or validate the change (`servicenow.itsm.change_request`), suppress monitoring (Dynatrace maintenance window - dynatrace-api-v2), CMDB update, notify (`community.general.slack`, Teams webhook via `uri`), close the change with the result. Each is a small JT so failures are attributable and re-runs skip completed steps - guard with a lookup, not hope.

## Anti-patterns
- Large workflows with no failure edges and approval nodes without timeouts
- Passing state via files in the EE (ephemeral) instead of `set_stats`
- `run_once` combined with `serial` or job slicing (runs once per batch or slice)
- `strategy: free` with `run_once` / `delegate_facts` assumptions
- Surveys carrying secrets as text; extra vars hard-coded on the JT instead of in inventory
- Rulebooks without throttle; `run_playbook` in production (no RBAC, no history)
- Building in the UI first and "exporting later" - write the CasC first

## Deliverable
1. Process table (Step 1)
2. Playbook skeleton with phases
3. Workflow as `infra.aap_configuration` YAML
4. Rulebook, if event-driven
5. Runbook: how to launch, pause, resume, roll back
