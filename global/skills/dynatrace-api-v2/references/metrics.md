# Metrics API

## Endpoints
| Usage | Method, path | Scope |
|---|---|---|
| Query data points | `GET /metrics/query` | `metrics.read` |
| List / discover metrics | `GET /metrics` | `metrics.read` |
| Describe one metric | `GET /metrics/{metricKey}` | `metrics.read` |
| Ingest data points | `POST /metrics/ingest` | `metrics.ingest` |
| Delete a custom metric | `DELETE /metrics/{metricKey}` | `metrics.write` |
| Units / conversion | `GET /units`, `GET /units/{unitId}`, `GET /units/{unitId}/convert?value=..&targetUnit=..` | `metrics.read` |

## GET /metrics/query
| Parameter | Values | Notes |
|---|---|---|
| `metricSelector` | see selectors.md | required |
| `resolution` | `1m`, `5m`, `10m`, `1h`, `6h`, `1d`, `1w`, `1M`, `1y`, `Inf`, or an integer count of data points | default ≈120 points†; `Inf` = one value for the whole window |
| `from`, `to` | time formats in basics.md | default `now-2h` → now† |
| `entitySelector` | see selectors.md | restricts series to matching entities |
| `mzSelector` | `mzId(..)`, `mzName("..")` | |

Response: `result[] { metricId, dataPointCountRatio, dimensionCountRatio, data[] { dimensions[], dimensionMap{}, timestamps[], values[] } }`, `resolution`, `totalCount`, `nextPageKey`. Values can be `null` for gaps: filter them before arithmetic. Dimension keys contain dots (`dt.entity.host`), so Jinja's `map(attribute=...)` cannot address `dimensionMap` keys; use the positional `dimensions` list or `dimensionMap['dt.entity.host']` inside a loop.

Post-change CPU gate:
```yaml
- name: Average CPU per host over the last 15 minutes
  ansible.builtin.uri:
    url: "{{ dt_api }}/metrics/query?{{ _q | urlencode }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  vars:
    _q:
      metricSelector: 'builtin:host.cpu.usage:splitBy("dt.entity.host"):avg'
      entitySelector: 'type("HOST"),tag("patch-group:{{ patch_group }}")'
      from: now-15m
      resolution: Inf
  register: dt_cpu
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Fail if any host is above 85 percent
  ansible.builtin.assert:
    that: _hot | length == 0
    fail_msg: "High CPU after change: {{ _hot | join(', ') }}"
  vars:
    _series: "{{ dt_cpu.json.result[0].data }}"
    _hot: >-
      {{ _series | selectattr('values.0', 'number') | selectattr('values.0', 'gt', 85)
         | map(attribute='dimensions.0') | list }}
```

## GET /metrics (discovery)
| Parameter | Values |
|---|---|
| `metricSelector` | keys or wildcards, e.g. `builtin:host.*`, `ext:*` |
| `text` | free-text search on key and name |
| `fields` | `+displayName`, `+description`, `+unit`, `+tags`, `+dduBillable`, `+created`, `+lastWritten`, `+aggregationTypes`, `+defaultAggregation`, `+dimensionDefinitions`, `+transformations`, `+entityType`, `+metricValueType` |
| `writtenSince` | time format; only metrics written after it |
| `metadataSelector` | `unit("Percent")`, `tags("..")`, `dimensionKey("..")`† |
| `pageSize`, `nextPageKey` | |

## POST /metrics/ingest (line protocol)
```text
<metric.key>[,<dim>=<value>...] <payload> [<timestamp-ms>]
```
| Payload | Meaning |
|---|---|
| `42` or `gauge,42` | gauge, single value |
| `gauge,min=1,max=9,sum=20,count=4` | pre-aggregated gauge |
| `count,delta=5` | counter increment |

Rules: key `[a-zA-Z][a-zA-Z0-9_.-]*` (lowercase recommended, avoid the `builtin:` / `dt.` prefixes); one data point per line; timestamp optional (UTC ms, recent past only†); dimension values with spaces or commas are double-quoted. Metadata lines (optional):
```text
#aap.patch.duration_seconds gauge dt.meta.displayName="Patch duration",dt.meta.unit="Second"
```
Response `202 {"linesOk": n, "linesInvalid": m, "error": {...}}`; a 400 means every line was rejected. Assert `linesInvalid == 0`.

```yaml
- name: Ingest patch results
  ansible.builtin.uri:
    url: "{{ dt_api }}/metrics/ingest"
    method: POST
    headers:
      Authorization: "Api-Token {{ dynatrace_token }}"
      Content-Type: text/plain; charset=utf-8
    body: |-
      aap.patch.duration_seconds,group={{ patch_group }},env={{ env }} {{ patch_duration }}
      aap.patch.hosts_failed,group={{ patch_group }},env={{ env }} {{ failed_hosts | length }}
    status_code: [202]
  register: dt_ingest
  failed_when: dt_ingest.status != 202 or dt_ingest.json.linesInvalid | int > 0
  no_log: true
  delegate_to: localhost
  run_once: true
```

## DELETE /metrics/{metricKey}
Custom (ingested) metrics only; returns 202. Built-in metrics cannot be deleted. Data retention continues until the delete is processed†.
