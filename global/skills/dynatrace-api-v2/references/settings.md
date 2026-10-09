# Settings 2.0

Most configuration (maintenance windows, alerting profiles, notifications, auto-tags, management zones, anomaly detection, host monitoring) is a Settings 2.0 object: `{schemaId, scope, value}`. The shape of `value` is defined by the schema, which changes version over time. **Read the schema before writing an object**, and prefer a copy of a UI-created object (`GET /settings/objects/{id}`) as the template.

## Endpoints
| Usage | Method, path | Scope |
|---|---|---|
| List schemas | `GET /settings/schemas` | `settings.read` |
| Read a schema | `GET /settings/schemas/{schemaId}[?schemaVersion=x.y]` | `settings.read` |
| List objects | `GET /settings/objects` | `settings.read` |
| Read one object | `GET /settings/objects/{objectId}` | `settings.read` |
| Create objects (batch) | `POST /settings/objects` | `settings.write` |
| Update one object | `PUT /settings/objects/{objectId}` | `settings.write` |
| Delete one object | `DELETE /settings/objects/{objectId}` | `settings.write` |
| Effective (inherited) values | `GET /settings/effectiveValues` | `settings.read` |

### GET /settings/objects
| Parameter | Values |
|---|---|
| `schemaIds` | comma-separated, e.g. `builtin:alerting.maintenance-window` |
| `scopes` | `environment`, an entity id (`HOST-...`, `HOST_GROUP-...`, `PROCESS_GROUP-...`), `metric-<key>`, `ag_group-<name>` |
| `externalIds` | comma-separated external ids set at creation† |
| `fields` | `objectId`, `value`, `schemaId`, `schemaVersion`, `scope`, `externalId`, `summary`, `updateToken`, `created`, `modified`, `author`† (default `objectId,value`) |
| `pageSize`, `nextPageKey` | |

### POST /settings/objects
Query: `validateOnly=true` (dry run, nothing stored), `adminAccess=true` (only for tokens with admin rights; avoid).
Body: an **array** of
```json
{"schemaId": "...", "scope": "environment", "value": {...}, "schemaVersion": "optional", "externalId": "optional-stable-id", "insertAfter": "optional objectId for ordered schemas"}
```
Response per item `[{"code": 200, "objectId": "..."}]` or `[{"code": 400, "error": {...}}]`. HTTP 200 = all OK; 207 = mixed; 400 = all failed. Always loop over the result list, not only the HTTP code.

### PUT and DELETE
`PUT` body `{"value": {...}, "schemaVersion": "optional", "updateToken": "from the last GET"}` → 200. `DELETE /settings/objects/{id}[?updateToken=...]` → 204. A stale `updateToken` gives 409: re-read and retry.

### Idempotent create-or-update in Ansible
Set `externalId` to something you own (e.g. `aap:mw:{{ change_ref }}`), look it up first, then `POST` if absent or `PUT` if present. The alternative, listing all objects of the schema and matching on `value.generalProperties.name` client-side, works but costs a full page walk.

## Maintenance window: `builtin:alerting.maintenance-window`, scope `environment`
Value tree (confirm against the schema version in the environment):
```yaml
enabled: true
generalProperties:
  name: "<= 200 chars"
  description: "text"
  maintenanceType: PLANNED            # PLANNED | UNPLANNED
  suppression: DETECT_PROBLEMS_DONT_ALERT
  #   DETECT_PROBLEMS_AND_ALERT  - detect and alert (window only labels problems)
  #   DETECT_PROBLEMS_DONT_ALERT - detect, no notifications
  #   DONT_DETECT_PROBLEMS       - no problem detection at all
  disableSyntheticMonitorExecution: false
schedule:
  scheduleType: ONCE                  # ONCE | DAILY | WEEKLY | MONTHLY
  onceRecurrence:                     # when ONCE
    startTime: "2026-09-22T22:00:00"  # local time in timeZone, no offset
    endTime: "2026-09-23T02:00:00"
    timeZone: Europe/Lisbon           # IANA name, or UTC
  # dailyRecurrence:   {timeWindow: {startTime: "22:00:00", endTime: "02:00:00", timeZone: UTC},
  #                     recurrenceRange: {scheduleStartDate: "2026-10-01", scheduleEndDate: "2026-12-31"}}
  # weeklyRecurrence:  {dayOfWeek: SUNDAY, timeWindow: {...}, recurrenceRange: {...}}   # MONDAY..SUNDAY
  # monthlyRecurrence: {dayOfMonth: 1, timeWindow: {...}, recurrenceRange: {...}}       # 1..31
filters:                              # empty list = whole environment
  - entityType: HOST                  # optional
    entityId: HOST-0123456789ABCDEF   # optional
    entityTags: ["patch-group:wave1"] # optional, AND within one filter
    managementZones: ["123456789"]    # optional, management-zone ids
```
Several filter entries are OR-ed. A window must end in the future when created; to end one early, `PUT` a shorter `endTime` rather than deleting it (deleting removes the audit trail from problem evidence).

## Alerting profile: `builtin:alerting.profile`†
```yaml
name: "Payments - business hours"
managementZone: "123456789"          # optional
severityRules:
  - severityLevel: AVAILABILITY      # AVAILABILITY | ERROR | PERFORMANCE | RESOURCE_CONTENTION | CUSTOM_ALERT | MONITORING_UNAVAILABLE
    delayInMinutes: 0
    tagFilterIncludeMode: INCLUDE_ANY  # NONE | INCLUDE_ANY | INCLUDE_ALL
    tagFilter: ["app:payments"]
eventFilters: []
```

## Auto-tagging: `builtin:tags.auto-tagging`†
```yaml
name: patch-group
rules:
  - enabled: true
    type: SELECTOR                   # SELECTOR | ME (condition-based)
    entitySelector: 'type("HOST"),fromRelationships.isInstanceOf(type("HOST_GROUP"),entityName.startsWith("hg-wave1"))'
    valueFormat: wave1
    valueNormalization: Leave text as-is
```
Condition-based (`type: ME`) rules use `attributeRule {entityType, conditions[{key, operator, stringValue}]}`; take the exact keys from the schema.

## Other schemas commonly automated†
| Schema | Scope | Use |
|---|---|---|
| `builtin:problem.notifications` | environment | webhook / email / ServiceNow integrations |
| `builtin:management-zones` | environment | management zones |
| `builtin:host.monitoring` | `HOST-...` | enable/disable monitoring on one host (`enabled`, `autoInjection`) |
| `builtin:anomaly-detection.metric-events` | environment | custom metric alerts |
| `builtin:anomaly-detection.infrastructure-hosts` | environment / host group / host | host thresholds |
| `builtin:ownership.teams` | environment | ownership metadata |
Discover everything else with `GET /settings/schemas` and read the schema's `properties` before writing.

## Effective values
`GET /settings/effectiveValues?schemaIds=builtin:host.monitoring&scope=HOST-...` returns the value actually in force after inheritance (environment → host group → host). Use it for assertions instead of reading the raw object.
