# Problems and events

## Problems endpoints
| Usage | Method, path | Scope |
|---|---|---|
| List problems | `GET /problems` | `problems.read` |
| Problem details | `GET /problems/{problemId}` (`fields` as below) | `problems.read` |
| Close a problem | `POST /problems/{problemId}/close` | `problems.write` |
| List comments | `GET /problems/{problemId}/comments` (`pageSize`, `nextPageKey`) | `problems.read` |
| Add comment | `POST /problems/{problemId}/comments` | `problems.write` |
| Edit / delete comment | `PUT` / `DELETE /problems/{problemId}/comments/{commentId}` | `problems.write` |

### GET /problems parameters
| Parameter | Values | Default |
|---|---|---|
| `problemSelector` | selectors.md | all |
| `entitySelector` | selectors.md | all |
| `from`, `to` | time formats | `now-2h` → now; a problem matches if its start **or** end is in the window |
| `fields` | `evidenceDetails`, `impactAnalysis`, `recentComments` (comma-separated) | none; must be repeated on every page |
| `pageSize` | 1 – 500 | 50 |
| `sort` | `status`, `startTime`, `relevance` (only with `text()`), prefix `+`/`-`, e.g. `+status,-startTime` | |
| `nextPageKey` | | with `fields` only |

Problem object values: `status` `OPEN`/`CLOSED`; `severityLevel` `AVAILABILITY`, `ERROR`, `PERFORMANCE`, `RESOURCE_CONTENTION`, `CUSTOM_ALERT`, `MONITORING_UNAVAILABLE`, `INFO`; `impactLevel` `APPLICATION`, `SERVICES`, `INFRASTRUCTURE`, `ENVIRONMENT`; `endTime` is `-1` while open; `evidenceDetails.details[].evidenceType` `EVENT`, `METRIC`, `TRANSACTIONAL`, `MAINTENANCE_WINDOW`, `AVAILABILITY_EVIDENCE`.

### Bodies
- Close: `{"message": "Closed by AAP job 1234 after remediation"}` (message required). Closing is a manual override; Davis may reopen if the condition persists.
- Comment: `{"message": "Remediation job 1234 started", "context": "Ansible Automation Platform"}` (`message` required; `context` shows as the source).

### Patterns
Pre-change gate (open problems on the change scope):
```yaml
- name: Open problems in scope
  ansible.builtin.uri:
    url: "{{ dt_api }}/problems?{{ _q | urlencode }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  vars:
    _q:
      problemSelector: 'status("open"),severityLevel("AVAILABILITY","ERROR","RESOURCE_CONTENTION")'
      entitySelector: 'type("HOST"),tag("patch-group:{{ patch_group }}")'
      from: now-6h
      pageSize: 500
  register: dt_problems
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Refuse to change a degraded scope
  ansible.builtin.assert:
    that: dt_problems.json.totalCount | int == 0
    fail_msg: >-
      {{ dt_problems.json.totalCount }} open problem(s):
      {{ dt_problems.json.problems | map(attribute='displayId') | join(', ') }}
  run_once: true
```
Remediation job (EDA or webhook passes `problem_id`): comment on start, comment with the result, close only when the job verified recovery.
```yaml
- name: Comment on the problem
  ansible.builtin.uri:
    url: "{{ dt_api }}/problems/{{ problem_id | urlencode }}/comments"
    method: POST
    headers: "{{ dt_headers }}"
    body_format: json
    body:
      message: "AAP job {{ awx_job_id | default('n/a') }}: {{ remediation_result }}"
      context: Ansible Automation Platform
    status_code: [201]
  no_log: true
  delegate_to: localhost
  run_once: true
```
Comment creation returns 201†; accept `[200, 201]` if the environment differs.

## Events endpoints
| Usage | Method, path | Scope |
|---|---|---|
| Ingest a custom event | `POST /events/ingest` | `events.ingest` |
| List events | `GET /events` | `events.read` |
| One event | `GET /events/{eventId}` | `events.read` |
| Event types | `GET /eventTypes`, `GET /eventTypes/{type}` | `events.read` |
| Event properties | `GET /eventProperties`, `GET /eventProperties/{key}` | `events.read` |

### POST /events/ingest body
| Field | Values | Notes |
|---|---|---|
| `eventType` (required) | `CUSTOM_DEPLOYMENT`, `CUSTOM_CONFIGURATION`, `CUSTOM_ANNOTATION`, `CUSTOM_INFO`, `MARKED_FOR_TERMINATION`, `CUSTOM_ALERT`, `AVAILABILITY_EVENT`, `ERROR_EVENT`, `PERFORMANCE_EVENT`, `RESOURCE_CONTENTION_EVENT`, `WARNING` | the last five can open problems |
| `title` (required) | string | |
| `entitySelector` | one entity type per selector | entities must have been active in the last 24 h unless selected by `entityId(...)`; omitted = environment entity |
| `startTime`, `endTime` | UTC ms | default now; end defaults to start + timeout |
| `timeout` | minutes | how long a problem-opening event stays open unless refreshed; resend before expiry to keep it open |
| `properties` | string map | custom keys plus predefined `dt.event.*` / `dt.davis.*` keys |

Predefined properties most used from automation:
| Key | Use |
|---|---|
| `dt.event.deployment.name`, `dt.event.deployment.version`, `dt.event.deployment.project`, `dt.event.deployment.release_stage`, `dt.event.deployment.release_product`, `dt.event.deployment.release_build_version`, `dt.event.deployment.ci_back_link`, `dt.event.deployment.remediation_action_link` | `CUSTOM_DEPLOYMENT` |
| `dt.event.description` | free text shown on the event |
| `dt.event.allow_davis_merge` (`true`/`false`) | keep an external alert separate from Davis problems |
| `dt.davis.is_frequent_event_detection_enabled`, `dt.event.is_rootcause_relevant` | problem-opening events |

Check exact keys per type with `GET /eventTypes/{type}` and `GET /eventProperties`.

Response `201 {"reportCount": n, "eventIngestResults": [{"correlationId": "...", "status": "OK"}]}`. A 201 with `reportCount: 0` means the selector matched nothing: fail the task.

Change-annotation from a patch job:
```yaml
- name: Annotate hosts with the change
  ansible.builtin.uri:
    url: "{{ dt_api }}/events/ingest"
    method: POST
    headers: "{{ dt_headers }}"
    body_format: json
    body:
      eventType: CUSTOM_CONFIGURATION
      title: "OS patching wave {{ patch_group }}"
      entitySelector: 'type("HOST"),tag("patch-group:{{ patch_group }}")'
      properties:
        dt.event.description: "Change {{ change_ref }} via AAP job {{ awx_job_id | default('n/a') }}"
        change.ticket: "{{ change_ref }}"
    status_code: [201]
  register: dt_evt
  failed_when: >-
    dt_evt.status != 201 or dt_evt.json.reportCount | int == 0 or
    dt_evt.json.eventIngestResults | rejectattr('status', 'eq', 'OK') | list | length > 0
  no_log: true
  delegate_to: localhost
  run_once: true
```
Batch-failure alert that should not merge into a Davis problem:
```yaml
    body:
      eventType: CUSTOM_ALERT
      title: "Nightly catalog sync failed"
      timeout: 60
      properties:
        dt.event.allow_davis_merge: "false"
        aap.job_id: "{{ awx_job_id | string }}"
```

### GET /events parameters
| Parameter | Values |
|---|---|
| `eventSelector` | selectors.md |
| `entitySelector` | selectors.md |
| `from`, `to` | default `now-2h` → now |
| `pageSize`, `nextPageKey` | |

Response `events[] { eventId, eventType, title, startTime, endTime, status, entityId{}, properties[], correlationId, managementZones[], underMaintenance, suppressAlert, suppressProblem }`. Typical use: verify that the deployment event of the last run exists (`eventSelector: 'eventType("CUSTOM_DEPLOYMENT")'`, `from: now-30m`).
