# Logs

**Grail caveat.** Environments on Log Management and Analytics (Grail) still accept `POST /logs/ingest`, but classic `GET /logs/search`, `/logs/aggregate` and `/logs/export` do not read Grail-stored logs; querying there is DQL on the Platform API, out of scope for this skill. Check which storage the environment uses before building on the read endpoints.

## Endpoints
| Usage | Method, path | Scope |
|---|---|---|
| Ingest log records | `POST /logs/ingest` | `logs.ingest` |
| Search records (classic storage) | `GET /logs/search` | `logs.read` |
| Aggregate (classic storage) | `GET /logs/aggregate` | `logs.read` |
| Export (classic storage) | `GET /logs/export` | `logs.read` |
| OTLP logs | `POST /otlp/v1/logs` (protobuf) | `logs.ingest` |

## POST /logs/ingest
Body: one JSON object or an array of objects.
| Attribute | Notes |
|---|---|
| `content` | the message (required) |
| `timestamp` | ISO 8601 or UTC ms; default = receive time; must be recent† |
| `severity` / `loglevel` / `status` / `level` | normalised to `loglevel` (`ERROR`, `WARN`, `INFO`, `DEBUG`, ...) |
| `log.source` | e.g. `aap`, `/var/log/app.log` |
| `dt.entity.host`, `dt.entity.process_group`, `dt.entity.service` | links the record to an entity |
| `service.name`, `host.name` | semantic attributes |
| any other key | custom attribute (limits on count and size†) |

Responses: `204` all accepted; `200` partial success with details†; `400` invalid; `413` payload too large (split the batch); `429` back off.

```yaml
- name: Ship the job summary as a log record
  ansible.builtin.uri:
    url: "{{ dt_api }}/logs/ingest"
    method: POST
    headers: "{{ dt_headers }}"
    body_format: json
    body:
      - content: "Patch wave {{ patch_group }}: {{ ok_hosts | length }} ok, {{ failed_hosts | length }} failed"
        loglevel: "{{ 'ERROR' if failed_hosts | length > 0 else 'INFO' }}"
        log.source: aap
        aap.job_id: "{{ awx_job_id | default('n/a') | string }}"
        change.ticket: "{{ change_ref }}"
    status_code: [200, 204]
  no_log: true
  delegate_to: localhost
  run_once: true
```
Never ship raw task output: it can carry secrets that `no_log` hid from the job log.

## GET /logs/search (classic storage)
| Parameter | Values |
|---|---|
| `from`, `to` | time formats; default `now-2h` → now |
| `query` | log query language, e.g. `loglevel="ERROR" AND log.source="/var/log/nginx/error.log"`, `content="timeout"`, `dt.entity.host="HOST-..."` |
| `limit` | max records, up to 1000† |
| `sort` | `timestamp` or `-timestamp` |

## GET /logs/aggregate
`from`, `to`, `query`, `timeBuckets` (count), `maxGroupValues`, `groupBy` (attribute, repeatable). Returns counts per bucket and group.

## GET /logs/export
`from`, `to`, `query`, `pageSize`, `nextPageKey`: paginated bulk read for archival.
