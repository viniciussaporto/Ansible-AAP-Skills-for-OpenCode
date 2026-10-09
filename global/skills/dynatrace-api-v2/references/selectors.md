# Selectors

General rules: criteria are comma-separated and combined with **AND**; several values inside one criterion are combined with **OR**; quote every value (`type("HOST")`); URL-encode the whole selector (build the query as a dict and pipe it to `urlencode`). Maximum selector length is 2,000 characters and an entity selector resolves at most 10,000 entities.

## entitySelector
Required first criterion: `type("TYPE")` or `entityId("ID"[, "ID"...])` (all ids of one type).

| Criterion | Syntax | Notes |
|---|---|---|
| Type | `type("HOST")` | cannot be negated |
| Id | `entityId("HOST-0123456789ABCDEF")` | |
| Name equals | `entityName.equals("web01")` | case-insensitive |
| Name prefix | `entityName.startsWith("web")` | |
| Name in list | `entityName.in("web01","web02")` | |
| Case-sensitive | `caseSensitive(entityName.equals("Web01"))` | wraps any name criterion |
| Tag | `tag("env:prod")`, `tag("[AWS]Name:web01")`, `tag("critical")` | `[context]key:value`, `key:value` or `value`; escape literal `:` as `\:`; case-sensitive |
| Management zone | `mzId(123456789)`, `mzName("Payments")` | |
| Health | `healthState("HEALTHY")` / `healthState("UNHEALTHY")` | |
| First / last seen | `firstSeenTms.gte(now-3h)`, `lastSeenTms.lt(now-7d)` | operators `lt lte gt gte` |
| Attribute | `<property>("v1","v2")`, `<property>.exists()` | properties per type: `GET /entityTypes/{type}` → `properties` |
| Relationship | `fromRelationships.<name>(<selector>)`, `toRelationships.<name>(<selector>)` | names per type: `GET /entityTypes/{type}` |
| Negation | `not(tag("env:prod"))` | any criterion except `type` |

Common entity types: `HOST`, `HOST_GROUP`, `PROCESS_GROUP`, `PROCESS_GROUP_INSTANCE`, `SERVICE`, `APPLICATION`, `MOBILE_APPLICATION`, `SYNTHETIC_TEST`, `HTTP_CHECK`, `CUSTOM_DEVICE`, `DISK`, `KUBERNETES_CLUSTER`, `CLOUD_APPLICATION_NAMESPACE`, `CLOUD_APPLICATION`. Full list: `GET /entityTypes`.

Worked examples (relationship names are the usual ones; confirm with `/entityTypes/{type}`):
```text
type("HOST"),tag("patch-group:wave1")
type("HOST"),fromRelationships.isInstanceOf(type("HOST_GROUP"),entityName.equals("hg-prod-linux"))
type("HOST"),osType("WINDOWS"),mzName("Payments")
type("PROCESS_GROUP"),fromRelationships.runsOn(type("HOST"),entityName.in("app01","app02"))
type("SERVICE"),fromRelationships.runsOn(type("PROCESS_GROUP"),tag("app:billing"))
type("HOST"),not(tag("dt-exclude")),lastSeenTms.gte(now-1h)
```

## problemSelector (`GET /problems`)
| Criterion | Values |
|---|---|
| `status("open")` / `status("closed")` | one value only |
| `severityLevel(...)` | `AVAILABILITY`, `ERROR`, `PERFORMANCE`, `RESOURCE_CONTENTION`, `CUSTOM_ALERT`, `MONITORING_UNAVAILABLE`, `INFO` |
| `impactLevel(...)` | `APPLICATION`, `SERVICES`, `INFRASTRUCTURE`, `ENVIRONMENT` |
| `rootCauseEntity("id",...)` | entity ids |
| `managementZoneIds("id",...)`, `managementZones("name",...)` | name = contains, case-insensitive |
| `impactedEntities("id",...)`, `affectedEntities("id",...)` | entity ids |
| `affectedEntityTypes("dt.entity.host",...)` | entity type names |
| `problemId("id",...)`, `displayId("P-12345",...)` | |
| `problemFilterIds("id",...)`, `problemFilterNames("name",...)`, `problemFilterNames.equals("name")` | alerting profiles |
| `entityTags("[context]key:value","key:value")` | case-sensitive |
| `underMaintenance(true)` / `underMaintenance(false)` | problems raised during a maintenance window |
| `text("disk")` | title/event/id search, max 30 chars, combine with `sort=-relevance` |

## eventSelector (`GET /events`)†
`eventType("CUSTOM_DEPLOYMENT")`, `status("OPEN")` / `status("CLOSED")`, `eventId("id")`, `correlationId("id")`, `managementZoneId("id")`, `underMaintenance(true|false)`, `notificationsSuppressed(true|false)`, `frequentEvent(true|false)`, `property.<key>("value")`. The set grows between releases; list the accepted criteria from the endpoint's description in the API explorer. Event types and their properties: `GET /eventTypes`, `GET /eventProperties`.

## metricSelector (`/metrics/query`, `/metrics`)
Shape: `<metric key>[:transformation[:transformation...]]`; several metrics comma-separated; wildcards only on `GET /metrics` (`builtin:host.*`).

| Piece | Examples |
|---|---|
| Aggregation | `:avg`, `:min`, `:max`, `:sum`, `:count`, `:median`, `:percentile(95)`, `:value`, `:auto` |
| Filter | `:filter(eq("dt.entity.host","HOST-1"))`; conditions `eq`, `ne`, `prefix`, `suffix`, `contains`, `in("dim",entitySelector("type(HOST),tag(\"env:prod\")"))`, `existsKey("dim")`, `series(avg,gt(80))`, combinators `and`, `or`, `not` |
| Split | `:splitBy("dt.entity.host")`, `:splitBy()` (merge all) |
| Merge / fold | `:merge("dt.entity.disk")`, `:fold(avg)` (one value per series) |
| Sort / limit | `:sort(value(avg,descending)):limit(10)` |
| Names / parents | `:names` (adds display names), `:parents` |
| Time | `:rate(1m)`, `:delta`, `:timeshift(-1d)`, `:rollup(avg,15m)`, `:smooth(skipGaps)`, `:last`, `:lastReal` |
| Defaults / units | `:default(0)`, `:toUnit(Byte,GibiByte)`, `:setUnit(Percent)` |
| Arithmetic | `(builtin:host.mem.used / builtin:host.mem.total) * 100` (metric expressions) |

Useful keys: `builtin:host.cpu.usage`, `builtin:host.cpu.load`, `builtin:host.mem.usage`, `builtin:host.mem.avail.pct`, `builtin:host.disk.usedPct`, `builtin:host.disk.avail`, `builtin:host.availability` (per `availability.state` dimension), `builtin:host.net.nic.trafficIn`, `builtin:service.response.time` (microseconds), `builtin:service.errors.total.rate`, `builtin:service.requestCount.total`, `builtin:synthetic.browser.availability.location.total`, `builtin:synthetic.http.availability.location.total`, `builtin:apps.web.actionCount.load.browser`. Discover the rest with `GET /metrics?metricSelector=builtin:host.*&fields=+description,+unit,+dimensionDefinitions`.

## mzSelector (metrics query)
`mzId(123456789)` or `mzName("Payments")`.

## Other selectors (details in the matching reference file)
- `sloSelector` (slo.md): `id("...")`, `name("...")`, `text("...")`, `healthState(...)`†
- `securityProblemSelector` (admin-and-security.md)
- `apiTokenSelector` (admin-and-security.md)
- `filter` on audit logs (admin-and-security.md)
- Log query language on `logs/search` (logs.md)
