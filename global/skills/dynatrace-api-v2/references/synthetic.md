# Synthetic monitoring

Split to know: **on-demand executions, results and locations are v2**; browser and HTTP **monitor definitions** are still managed through `/api/v1/synthetic/monitors` (classic scopes such as `ReadSyntheticData` and `ExternalSyntheticIntegration`†) in most environments. Newer environments also expose `/api/v2/synthetic/monitors` for network-availability monitors†. Check the API explorer before choosing.

## v2 endpoints
| Usage | Method, path | Scope |
|---|---|---|
| Trigger on-demand executions | `POST /synthetic/executions/batch` | `syntheticExecutions.write` |
| Batch status | `GET /synthetic/executions/batch/{batchId}` | `syntheticExecutions.read` |
| Latest result of a monitor | `GET /synthetic/executions/{monitorId}/{resultType}` (`resultType` = `SUCCESS` or `FAILED`; query `locationId`) | `syntheticExecutions.read` |
| Execution details | `GET /synthetic/executions/{executionId}`, `GET /synthetic/executions/{executionId}/fullReport` | `syntheticExecutions.read` |
| Locations | `GET /synthetic/locations` (query `type` = `PUBLIC`/`PRIVATE`, `capability`, `cloudPlatform`†); `GET/PUT/DELETE /synthetic/locations/{locationId}`; `POST /synthetic/locations` (private) | `syntheticLocations.read` / `.write` |
| Synthetic nodes (private) | `GET /synthetic/nodes`, `GET /synthetic/nodes/{nodeId}` | `syntheticLocations.read` |

## POST /synthetic/executions/batch
```json
{
  "monitors": [
    {"monitorId": "HTTP_CHECK-0123456789ABCDEF", "locations": ["SYNTHETIC_LOCATION-..."], "executionCount": 1}
  ],
  "group": {"tags": ["app:checkout"]},
  "processingMode": "STANDARD",
  "failOnPerformanceIssue": true,
  "failOnSslWarning": true,
  "stopOnProblem": false,
  "takeScreenshotsOnSuccess": false,
  "metadata": {"aap.job_id": "1234"}
}
```
| Field | Values |
|---|---|
| `monitors[].monitorId` | `HTTP_CHECK-...` or `SYNTHETIC_TEST-...`; `locations` optional (default: monitor's own) |
| `group.tags` | select monitors by tag instead of id |
| `processingMode` | `STANDARD` (results feed problem detection), `DISABLE_PROBLEM_DETECTION`, `EXECUTIONS_DETAILS_ONLY` |
| `failOnPerformanceIssue`, `failOnSslWarning` | booleans (default true†) |
| `stopOnProblem` | skip execution if the monitor already has an open problem |

Response `201 {"batchId": "...", "triggeredCount": n, "triggered": [...], "triggeringProblemsCount": n, ...}`†. Poll `GET /synthetic/executions/batch/{batchId}` until `batchStatus` is not `RUNNING`; final values `SUCCESS`, `FAILED`, `FAILED_TO_EXECUTE`, `NOT_TRIGGERED`†.

## Post-deploy smoke test
```yaml
- name: Run synthetic checks for the app
  ansible.builtin.uri:
    url: "{{ dt_api }}/synthetic/executions/batch"
    method: POST
    headers: "{{ dt_headers }}"
    body_format: json
    body:
      group:
        tags: ["app:{{ app_name }}"]
      processingMode: EXECUTIONS_DETAILS_ONLY
      failOnSslWarning: true
    status_code: [201]
  register: dt_batch
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Wait for the batch to finish
  ansible.builtin.uri:
    url: "{{ dt_api }}/synthetic/executions/batch/{{ dt_batch.json.batchId }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  register: dt_batch_status
  until: dt_batch_status.json.batchStatus | default('RUNNING') != 'RUNNING'
  retries: 30
  delay: 20
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Fail the deployment on synthetic failures
  ansible.builtin.assert:
    that: dt_batch_status.json.batchStatus == 'SUCCESS'
    fail_msg: "Synthetic batch {{ dt_batch.json.batchId }} ended {{ dt_batch_status.json.batchStatus }}"
  run_once: true
```
`EXECUTIONS_DETAILS_ONLY` keeps a failed smoke test from opening a production problem while a maintenance window is active; use `STANDARD` when the result should alert.
