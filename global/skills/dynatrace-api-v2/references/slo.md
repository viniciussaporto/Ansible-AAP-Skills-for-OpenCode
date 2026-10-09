# Service-level objectives (classic SLOs)

All parameter defaults here are † : confirm in the API explorer; the SLO model changed several times.

## Endpoints
| Usage | Method, path | Scope |
|---|---|---|
| List / evaluate SLOs | `GET /slo` | `slo.read` |
| One SLO | `GET /slo/{id}` | `slo.read` |
| Create | `POST /slo` | `slo.write` |
| Update | `PUT /slo/{id}` | `slo.write` |
| Delete | `DELETE /slo/{id}` | `slo.write` |
| Create an alert on an SLO | `POST /slo/{id}/alert` | `slo.write` |

## GET /slo parameters
| Parameter | Values |
|---|---|
| `sloSelector` | `id("...")`, `name("...")` (exact), `text("...")` (contains), `healthState("HEALTHY")` |
| `timeFrame` | `CURRENT` (the SLO's own timeframe) or `GTF` (use `from`/`to`) |
| `from`, `to` | used with `GTF` |
| `evaluate` | `true` computes status and error budget (slower); `false` returns definitions only |
| `enabledSlos` | `all`, `true`, `false` |
| `sort` | `name`, `-name` |
| `pageSize`, `nextPageKey` | |
| `showGlobalSlos` | include SLOs defined for all management zones |

Evaluated fields: `status` (%), `target`, `warning`, `errorBudget`, `errorBudgetBurnRate { burnRateValue, burnRateType }`, `evaluatedPercentage`, `error` (`NONE` if evaluation succeeded).

## POST /slo body (metric-expression model)
```json
{
  "name": "Checkout availability",
  "description": "Success rate of checkout requests",
  "metricName": "checkout_availability",
  "metricExpression": "(100)*(builtin:service.errors.server.successCount:splitBy())/(builtin:service.requestCount.server:splitBy())",
  "evaluationType": "AGGREGATE",
  "filter": "type(\"SERVICE\"),entityName.equals(\"checkout\")",
  "target": 99.5,
  "warning": 99.8,
  "timeframe": "-1w",
  "enabled": true
}
```
`timeframe` is relative (`-1d`, `-1w`, `-30d`, `-1M`†). 201 returns the new id in the `Location` header.

## Release gate pattern
```yaml
- name: Evaluate SLOs tagged for this service
  ansible.builtin.uri:
    url: "{{ dt_api }}/slo?{{ _q | urlencode }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  vars:
    _q:
      sloSelector: 'text("{{ app_name }}")'
      timeFrame: CURRENT
      evaluate: "true"
      pageSize: 50
  register: dt_slo
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Collect SLOs that failed evaluation or are below target
  ansible.builtin.set_fact:
    dt_slo_breached: "{{ dt_slo_breached | default([]) + [item.name] }}"
  loop: "{{ dt_slo.json.slo }}"
  loop_control:
    label: "{{ item.name }}"
  when: item.error | default('NONE') != 'NONE' or (item.status | float) < (item.target | float)
  run_once: true

- name: Block the rollout
  ansible.builtin.assert:
    that: dt_slo_breached | default([]) | length == 0
    fail_msg: "SLOs failing: {{ dt_slo_breached | join(', ') }}"
  run_once: true
```
Use `warning` instead of `target` for a stricter gate that stops before the budget is exhausted.
