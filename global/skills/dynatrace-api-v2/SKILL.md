---
name: dynatrace-api-v2
description: "Calling the Dynatrace Environment API v2 (classic SaaS/Managed API, Api-Token auth) from Ansible and Red Hat Ansible Automation Platform - every endpoint family with its parameters and accepted values: metrics query and ingest, entities and selectors, tags, custom devices, problems (list, comment, close), events ingest and query, Settings 2.0 (maintenance windows, alerting profiles, auto-tags), logs, SLOs, synthetic executions, OneAgent/ActiveGate installer downloads, ActiveGates, network zones, API tokens, audit log, credential vault, security problems, extensions 2.0. Use whenever a task mentions Dynatrace, a dt0c01 token, maintenance windows around a change, deployment or change events, open-problem gates before or after automation, SLO or synthetic release gates, host metrics, OneAgent rollout, token rotation, or Dynatrace 4xx/429 responses. Not for the Dynatrace Platform (Grail/DQL, OAuth) APIs."
metadata:
  version: "1.1.0"
---

# Dynatrace Environment API v2 with Ansible

## Overview
The v2 environment API is plain REST with token auth; nearly every AAP integration is `ansible.builtin.uri` plus JSON. What goes wrong: token scopes, selector syntax, pagination, time formats, and the token leaking into job output. This skill covers the **classic** v2 API. Grail/DQL and platform apps use `/platform/...` endpoints with OAuth - say so and stop when a request needs those.

## Connection basics
| Item | Value |
|---|---|
| Base URL (SaaS) | `https://{env-id}.live.dynatrace.com/api/v2` |
| Base URL (Managed) | `https://{cluster-host}/e/{env-id}/api/v2` |
| Via ActiveGate | `https://{activegate}:9999/e/{env-id}/api/v2` - when execution nodes have no internet |
| Auth header | `Authorization: Api-Token dt0c01.XXXX...` |
| Content types | JSON everywhere except metrics ingest (`text/plain; charset=utf-8`) |
| Time params | `from`/`to`: relative (`now-2h`, `now-30m`, `now-1d`), ISO 8601 (`2026-09-16T08:00:00Z`) or epoch milliseconds; default window is usually `now-2h` |
| Pagination | response carries `nextPageKey` → next call is `?nextPageKey=<key>` **only**; repeating other parameters returns 400 |
| Rate limits | HTTP 429 → back off (honour `Retry-After` if present); batch selectors instead of per-host calls |
| Token scopes | one token per integration, minimal: `metrics.read`, `metrics.ingest`, `entities.read`, `entities.write` (tags), `problems.read`, `problems.write`, `events.ingest`, `events.read`, `settings.read`, `settings.write`, `slo.read` |

Keep `dynatrace_url` and `dynatrace_token` in an AAP custom credential type (ansible-security) injected as extra vars; `no_log: true` on every call.

## Reference files (read the one that matches the task)
| Task | File |
|---|---|
| Base URLs, auth, time formats, pagination task, error model, full token-scope table, shared vars | `references/basics.md` |
| entitySelector, problemSelector, eventSelector, metricSelector, mzSelector syntax and values | `references/selectors.md` |
| Query metrics, discover metrics, ingest line protocol, delete custom metrics, units | `references/metrics.md` |
| Find entities, entity properties and relationships, custom devices, add/remove tags | `references/entities-and-tags.md` |
| List/detail/comment/close problems; ingest, list and describe events | `references/problems-and-events.md` |
| Settings 2.0 objects: maintenance windows, alerting profiles, auto-tagging, host monitoring, effective values | `references/settings.md` |
| Log ingest, classic log search/aggregate/export | `references/logs.md` |
| SLO list/evaluate/create, release gates | `references/slo.md` |
| On-demand synthetic executions, results, locations | `references/synthetic.md` |
| OneAgent/ActiveGate installer downloads and install arguments, ActiveGate inventory and updates, network zones | `references/deployment-and-activegates.md` |
| API tokens and rotation, audit log, credential vault, security problems, extensions 2.0, releases, OTLP | `references/admin-and-security.md` |

Values marked † in those files are recalled defaults or enums that drift between Dynatrace releases: confirm them in the environment's REST API explorer before a pipeline depends on them.

## Endpoint index
| Family | Paths (under `/api/v2`) |
|---|---|
| Metrics | `GET /metrics/query`, `GET /metrics`, `GET /metrics/{key}`, `POST /metrics/ingest`, `DELETE /metrics/{key}` |
| Entities | `GET /entities`, `GET /entities/{id}`, `GET /entityTypes[/{type}]`, `POST /entities/custom` |
| Tags | `GET` / `POST` / `DELETE /tags` |
| Problems | `GET /problems`, `GET /problems/{id}`, `POST /problems/{id}/close`, `GET` / `POST /problems/{id}/comments`, `PUT` / `DELETE /problems/{id}/comments/{cid}` |
| Events | `POST /events/ingest`, `GET /events`, `GET /events/{id}`, `GET /eventTypes[/{type}]`, `GET /eventProperties[/{key}]` |
| Settings | `GET /settings/schemas[/{id}]`, `GET` / `POST /settings/objects`, `GET` / `PUT` / `DELETE /settings/objects/{id}`, `GET /settings/effectiveValues` |
| Logs | `POST /logs/ingest`, `GET /logs/search`, `GET /logs/aggregate`, `GET /logs/export` |
| SLO | `GET` / `POST /slo`, `GET` / `PUT` / `DELETE /slo/{id}`, `POST /slo/{id}/alert` |
| Synthetic | `POST /synthetic/executions/batch`, `GET /synthetic/executions/batch/{id}`, `GET /synthetic/executions/{monitorId}/{SUCCESS\|FAILED}`, `GET /synthetic/executions/{id}/fullReport`, `/synthetic/locations`, `/synthetic/nodes` |
| Deployment | `GET /deployment/installer/agent/{os}/{type}/latest`, `.../version/{v}`, `/deployment/installer/agent/versions/{os}/{type}`, `/deployment/installer/agent/connectioninfo`, `/deployment/installer/gateway/{os}/latest` |
| ActiveGates | `GET /activeGates[/{id}]`, `/activeGates/{id}/autoUpdate`, `/activeGates/autoUpdate`, `/activeGates/{id}/updateJobs` |
| Network zones | `GET /networkZones`, `GET` / `PUT` / `DELETE /networkZones/{id}`, `/networkZoneSettings` |
| Admin | `/apiTokens`, `/apiTokens/lookup`, `/auditlogs`, `/credentials`, `/securityProblems`, `/extensions`, `/releases`, `/otlp/v1/{traces,metrics,logs}` |

## Ansible patterns
Shared variables (`dt_api`, `dt_headers`) are defined in `references/basics.md`; the examples below assume them.
Pre-check: refuse to proceed with open problems on the change scope
```yaml
- name: Query open Dynatrace problems for this patch group
  ansible.builtin.uri:
    url: "{{ dt_api }}/problems?{{ _q | urlencode }}"
    headers: "{{ dt_headers }}"
    method: GET
    status_code: [200]
    timeout: 30
  vars:
    _q:
      problemSelector: 'status("open")'
      entitySelector: 'type("HOST"),tag("patch-group:{{ patch_group }}")'
      from: now-2h
      pageSize: 500
  register: dt_problems
  retries: 3
  delay: 5
  until: dt_problems.status == 200
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Stop when problems are open
  ansible.builtin.assert:
    that: dt_problems.json.totalCount | int == 0
    fail_msg: "{{ dt_problems.json.totalCount }} open Dynatrace problems on patch-group {{ patch_group }}"
```
Maintenance window around a change (Settings 2.0, schema `builtin:alerting.maintenance-window` - confirm field names with `GET /settings/schemas/builtin:alerting.maintenance-window`):
```yaml
- name: Open maintenance window
  ansible.builtin.uri:
    url: "{{ dt_api }}/settings/objects"
    headers: "{{ dt_headers }}"
    method: POST
    body_format: json
    body:
      - schemaId: builtin:alerting.maintenance-window
        scope: environment
        value:
          enabled: true
          generalProperties:
            name: "AAP job {{ awx_job_id | default('manual') }} - patching {{ patch_group }}"
            description: Rolling OS patching via Ansible Automation Platform
            maintenanceType: PLANNED
            suppression: DETECT_PROBLEMS_DONT_ALERT     # or DONT_DETECT_PROBLEMS
            disableSyntheticMonitorExecution: false
          schedule:
            scheduleType: ONCE
            onceRecurrence:
              startTime: "{{ '%Y-%m-%dT%H:%M:%S' | strftime(now(utc=true).timestamp() | int, utc=true) }}"
              endTime: "{{ '%Y-%m-%dT%H:%M:%S' | strftime(now(utc=true).timestamp() | int + 7200, utc=true) }}"
              timeZone: UTC
          filters:
            - entityType: HOST
              entityTags: ["patch-group:{{ patch_group }}"]
    status_code: [200]
  register: dt_mw
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Hand the window id to later workflow nodes
  ansible.builtin.set_stats:
    data:
      dt_maintenance_object_id: "{{ dt_mw.json[0].objectId }}"

# ... change happens in other plays or job templates ...

- name: Close maintenance window
  ansible.builtin.uri:
    url: "{{ dt_api }}/settings/objects/{{ dt_maintenance_object_id }}"
    headers: "{{ dt_headers }}"
    method: DELETE
    status_code: [204]
  no_log: true
  delegate_to: localhost
  run_once: true
```
Deleting removes the window from history; to keep it, `PUT` the object with a shortened `endTime` instead.

Deployment or annotation event from a job template:
```yaml
- name: Push deployment event
  ansible.builtin.uri:
    url: "{{ dt_api }}/events/ingest"
    headers: "{{ dt_headers }}"
    method: POST
    body_format: json
    body:
      eventType: CUSTOM_DEPLOYMENT       # CUSTOM_ANNOTATION | CUSTOM_INFO | CUSTOM_CONFIGURATION | MARKED_FOR_TERMINATION
      title: "Deploy {{ app_name }} {{ app_version }}"
      entitySelector: 'type("SERVICE"),tag("app:{{ app_name }}")'
      timeout: 5
      properties:
        dt.event.deployment.name: "{{ app_name }}"
        dt.event.deployment.version: "{{ app_version }}"
        dt.event.deployment.ci_back_link: "{{ deploy_backlink | default(omit) }}"
        aap.job_id: "{{ awx_job_id | default('n/a') }}"
    status_code: [201]
  register: dt_event
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Confirm the event was accepted
  ansible.builtin.assert:
    that: dt_event.json.eventIngestResults | map(attribute='status') | unique == ['OK']
```
Custom metric from a playbook:
```yaml
- name: Ingest patch duration metric
  ansible.builtin.uri:
    url: "{{ dt_api }}/metrics/ingest"
    headers:
      Authorization: "Api-Token {{ dynatrace_token }}"
      Content-Type: "text/plain; charset=utf-8"
    method: POST
    body: "aap.patch.duration_seconds,env=prod,group={{ patch_group }} {{ patch_duration }}"
    status_code: [202]
  no_log: true
  delegate_to: localhost
  run_once: true
```
Pagination: use the self-including task file in `references/basics.md`; do not try to express paging as one `uri` loop. A 2xx does not mean accepted - check `eventIngestResults[*].status`, `linesInvalid` and `totalCount`.

## Where it sits in AAP
- **Credential**: custom type with `dt_url` and `dt_token` (secret) → extra vars. One token per use: read-only for checks, `settings.write` only on the maintenance-window JT.
- **Workflow**: `dt-precheck` → `dt-maintenance-open` → change JTs → `dt-postcheck` → `dt-maintenance-close` on the **always** edge so windows are never left open; the object id crosses nodes via `set_stats`.
- **Events** from every deploy or patch JT let Davis correlate changes with problems.
- **EDA**: the `dynatrace.event_driven_ansible` collection provides sources that poll the problems API and receive problem-notification webhooks; pair with a Dynatrace problem notification integration and rule on the problem state and title, with throttle → remediation JT. Verify the collection's current source names on Automation Hub.
- **OneAgent rollout**: the `dynatrace.oneagent` collection role installs agents on Linux and Windows using the environment URL, a PaaS/installer token (not an API token) and install arguments such as host group and tags. Check the role README for the variable names of the installed version.

## Troubleshooting
| Response | Meaning → fix |
|---|---|
| 401 Unauthorized | token wrong, expired, or wrong environment URL |
| 403 `Token is missing required scope` | body names the scope - add it or use the right token |
| 400 with `constraintViolations` | selector syntax or schema field wrong; read `message` and `path`; quote selector values (`type("HOST")`, not `type(HOST)`) |
| 400 on the second page | other parameters were resent with `nextPageKey` |
| 404 on Managed | missing `/e/{env-id}` in the URL |
| 429 | rate limit - back off; batch selectors; lower resolution |
| 200 with empty `result` or `entities` | `from` window too short (entities match only if seen in it); tag context mismatch; management-zone filter |
| `eventIngestResults.status != OK` | `entitySelector` matched nothing - test it with `/entities` first |
| SSL errors from the EE | Managed cluster with a private CA → `validate_certs: true` with `ca_path`, never `validate_certs: false` |

## Do not
- Put the token in a survey or in JT extra vars
- Make one `uri` call per host in a 500-host play - one selector, `run_once`
- Close the maintenance window on a success-only edge
- Mix the deprecated v1 config API (`/api/config/v1`, `ReadConfig`) with Settings 2.0 for the same object
- Assume Platform (Grail) semantics: different endpoints, different auth
