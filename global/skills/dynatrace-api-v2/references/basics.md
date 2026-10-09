# Basics: URLs, auth, time, pagination, errors, scopes

Values marked † are recalled defaults or limits that change between Dynatrace releases. Confirm them in the environment's own REST API explorer (Swagger UI, "Environment API v2") before relying on them in a pipeline.

## Base URLs
| Deployment | Base |
|---|---|
| SaaS | `https://{env-id}.live.dynatrace.com/api/v2` |
| Managed | `https://{cluster-host}/e/{env-id}/api/v2` |
| Environment/Cluster ActiveGate | `https://{activegate}:9999/e/{env-id}/api/v2` |

Use the ActiveGate route when execution nodes have no direct internet access. A 404 on Managed almost always means `/e/{env-id}` is missing.

## Authentication
- Header: `Authorization: Api-Token dt0c01.<public-part>.<secret-part>`
- Do not pass the token as a query parameter (`?Api-Token=`): it lands in proxy and access logs.
- Platform tokens (`dt0s16.*`) and OAuth clients belong to the Platform/Grail APIs, which this skill does not cover.

## Content types
| Endpoint | Content-Type |
|---|---|
| Almost all | `application/json; charset=utf-8` |
| `POST /metrics/ingest` | `text/plain; charset=utf-8` |
| `POST /logs/ingest` | `application/json; charset=utf-8` or `text/plain; charset=utf-8` |
| `POST /extensions` | `multipart/form-data` (field `file`) |

## Time parameters (`from`, `to`, and time-based selectors)
| Format | Example |
|---|---|
| Relative | `now-30m`, `now-2h`, `now-1d`, `now-1w`, `now-1M`, `now-1y` (units `m h d w M y`) |
| Relative, aligned | `now-1d/d` (yesterday midnight), `now-1w/w` |
| ISO 8601 | `2026-09-22T08:00:00Z`, `2026-09-22T08:00:00+01:00`, a space may replace `T`; no zone = UTC |
| Epoch | UTC milliseconds, e.g. `1758528000000` |

Defaults differ per endpoint: problems and events `now-2h` to now; entities `now-3d`†; metrics query `now-2h`†.

## Pagination
- A page response carries `nextPageKey` (null or absent on the last page) plus `totalCount` and `pageSize`.
- Next request: **only** `nextPageKey=<key>` (problems also accept `fields`). Resending `entitySelector`, `from` etc. returns 400.
- `pageSize` is set on the first request only.

Reusable Ansible pattern: a task file that includes itself.
```yaml
# tasks/dt_paginate.yml
# in:  dt_path (e.g. /api/v2/entities), dt_first_query (dict), dt_items_key (e.g. entities)
# out: dt_all_items (list)
- name: Fetch Dynatrace page
  ansible.builtin.uri:
    url: >-
      {{ dynatrace_url }}{{ dt_path }}?{{
        ({'nextPageKey': dt_next_key} if dt_next_key | default('') | length > 0 else dt_first_query) | urlencode }}
    headers:
      Authorization: "Api-Token {{ dynatrace_token }}"
      Accept: application/json
    status_code: [200]
  register: dt_page
  retries: 5
  delay: 10
  until: dt_page.status != 429
  no_log: true

- name: Accumulate page
  ansible.builtin.set_fact:
    dt_all_items: "{{ dt_all_items | default([]) + dt_page.json[dt_items_key] }}"
    dt_next_key: "{{ dt_page.json.nextPageKey | default('', true) }}"

- name: Next page
  ansible.builtin.include_tasks: dt_paginate.yml
  when: dt_next_key | length > 0
```
Reset `dt_all_items` and `dt_next_key` to empty before the first include when the file is used more than once in a play.

## Errors
```json
{"error": {"code": 400, "message": "Constraints violated.",
  "constraintViolations": [{"path": "entitySelector", "message": "...", "parameterLocation": "QUERY", "location": null}]}}
```
`parameterLocation` is one of `HEADER`, `PATH`, `PAYLOAD_BODY`, `QUERY`. Always print `json.error.message` and `json.error.constraintViolations` on failure (but never the request headers).

| Code | Meaning |
|---|---|
| 200 / 201 / 202 / 204 | OK / created / accepted (async ingest) / no content |
| 207 | Multi-status (settings batch: inspect every item) |
| 400 | Syntax, selector, schema or pagination error |
| 401 | Missing, malformed, expired or foreign-environment token |
| 403 | Token lacks a scope, or the owning user lost a permission |
| 404 | Wrong path, wrong `/e/{env-id}`, or unknown id |
| 409 | Conflict (e.g. settings object changed: stale `updateToken`) |
| 429 | Rate limited: back off; `X-RateLimit-Reset`† carries the reset time |
| 5xx | Retry with backoff; open a ticket if persistent |

## Token scopes (API v2 names)
| Area | Read | Write / ingest |
|---|---|---|
| Metrics | `metrics.read` | `metrics.write` (delete custom metrics), `metrics.ingest` |
| Entities, tags, custom devices | `entities.read` | `entities.write` |
| Problems | `problems.read` | `problems.write` (comment, close) |
| Events | `events.read` | `events.ingest` |
| Settings 2.0 | `settings.read` | `settings.write` |
| Logs | `logs.read` | `logs.ingest` |
| SLOs | `slo.read` | `slo.write` |
| Synthetic | `syntheticExecutions.read`, `syntheticLocations.read` | `syntheticExecutions.write`, `syntheticLocations.write` |
| Security problems | `securityProblems.read` | `securityProblems.write` |
| ActiveGates | `activeGates.read` | `activeGates.write` |
| Network zones | `networkZones.read` | `networkZones.write` |
| API tokens | `apiTokens.read` | `apiTokens.write` |
| Audit log | `auditLogs.read` | |
| Credential vault | `credentialVault.read` | `credentialVault.write` |
| Extensions 2.0 | `extensions.read`, `extensionConfigurations.read`, `extensionEnvironment.read` | `extensions.write`, `extensionConfigurations.write`, `extensionEnvironment.write` |
| Releases | `releases.read` | |
| OneAgent / ActiveGate installers | `InstallerDownload` | |
| OpenTelemetry | | `openTelemetryTrace.ingest`, `metrics.ingest`, `logs.ingest` |

Split tokens by job template: a read-only token for pre/post checks, a `settings.write` token only on the maintenance-window template, `InstallerDownload` only on the agent-rollout template.

## Common Ansible scaffolding
```yaml
# group_vars/all/dynatrace.yml (non-secret); URL and token come from the AAP credential
dt_api: "{{ dynatrace_url | regex_replace('/$', '') }}/api/v2"
dt_headers:
  Authorization: "Api-Token {{ dynatrace_token }}"
  Accept: application/json
  Content-Type: application/json; charset=utf-8
```
Every call: `delegate_to: localhost`, `run_once: true` unless it is genuinely per host, `no_log: true`, explicit `status_code`, `timeout`, and `retries`/`until` that exclude 4xx other than 429.
