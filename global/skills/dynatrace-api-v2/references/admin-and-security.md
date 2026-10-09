# Administration and security APIs

## Access tokens (`apiTokens.read` / `apiTokens.write`)
| Usage | Method, path |
|---|---|
| List | `GET /apiTokens` |
| Create | `POST /apiTokens` |
| Read / update / delete | `GET` / `PUT` / `DELETE /apiTokens/{id}` |
| Look up metadata of a token you hold | `POST /apiTokens/lookup` body `{"token": "dt0c01...."}` |

`GET /apiTokens` query: `apiTokenSelector` (`userId("...")`, `personalAccessToken(false)`, `tokenScope("metrics.read")`, `name("...")`†), `fields` (`+scopes`, `+lastUsedDate`, `+lastUsedIpAddress`, `+expirationDate`, `+creationDate`, `+owner`, `+personalAccessToken`), `from`, `to`, `sort` (`name`, `-creationDate`, `-lastUsedDate`...), `pageSize`, `nextPageKey`.

`POST /apiTokens` body:
```json
{"name": "aap-dt-precheck", "scopes": ["problems.read", "entities.read"], "expirationDate": "now+90d", "personalAccessToken": false}
```
`expirationDate`: ISO 8601 or relative (`now+30d`); omit for no expiry (do not). Response 201 `{"id": "dt0c01.PUBLIC", "token": "dt0c01.PUBLIC.SECRET", "expirationDate": "..."}`: the secret is returned **once**. `PUT` body `{"name": "...", "scopes": [...], "enabled": true|false}` (disable before deleting).

Rotation pattern: create new token → write it into the AAP credential (`ansible.controller.credential` with `no_log`) → run a read call with it → disable old → delete old after a grace period. Store only the public id (`dt0c01.PUBLIC`) in logs.

## Audit log (`auditLogs.read`)
`GET /auditlogs`, `GET /auditlogs/{id}`
| Parameter | Values |
|---|---|
| `filter` | `user("name@corp")`, `eventType("CREATE")` (`CREATE`, `UPDATE`, `DELETE`, `GET`, `LOGIN`, `LOGOUT`, `GENERAL`, `PATCH`, `POST`, `PUT`†), `category("CONFIG")` (`CONFIG`, `TOKEN`, `WEB_UI`, `DEBUG_UI`), `entityId("...")`, `success(true)`† |
| `from`, `to` | default `now-2h` |
| `sort` | `timestamp`, `-timestamp` |
| `pageSize`, `nextPageKey` | |
Use it to prove what an automation token changed during a change window.

## Credential vault (`credentialVault.read` / `credentialVault.write`)
| Usage | Method, path |
|---|---|
| List | `GET /credentials` (query `type`, `name`, `user`, `scope`, `pageSize`, `nextPageKey`) |
| Create | `POST /credentials` → 201 `{id}` |
| Read metadata / update / delete | `GET` / `PUT` / `DELETE /credentials/{id}` |
Body core: `name`, `description`, `type` (`USERNAME_PASSWORD`, `TOKEN`, `CERTIFICATE`, `PUBLIC_CERTIFICATE`, `AWS_MONITORING_KEY_BASED`, `AWS_MONITORING_ROLE_BASED`, `SNMPV3`†), `scopes` (`SYNTHETIC`, `EXTENSION`, `APP_ENGINE`†), `ownerAccessOnly`, then type-specific `username`/`password`, `token`, or `certificate`/`password`/`certificateFormat` (`PEM`, `PKCS12`). Secrets are write-only: `GET` never returns them.

## Security problems (Application Security; `securityProblems.read` / `.write`)
| Usage | Method, path |
|---|---|
| List | `GET /securityProblems` |
| Details | `GET /securityProblems/{id}` |
| Mute / unmute | `POST /securityProblems/{id}/mute`, `POST /securityProblems/{id}/unmute`; bulk `POST /securityProblems/mute`, `/unmute` |
| Remediation items | `GET /securityProblems/{id}/remediationItems`, mute/unmute per item† |

`securityProblemSelector`†: `status("OPEN")` (`OPEN`, `RESOLVED`), `muted(false)`, `riskLevel("CRITICAL","HIGH")` (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `NONE`), `minRiskScore("7.0")`, `maxRiskScore("10")`, `displayId("S-1234")`, `externalVulnerabilityId("CVE-2026-1234")`, `cveId("CVE-...")`, `technology("JAVA")` (`JAVA`, `DOTNET`, `NODE_JS`, `PHP`, `GO`, `KUBERNETES`, `PYTHON`), `relatedHostIds("HOST-...")`, `relatedHostNames("web01")`, `managementZoneIds("...")`, `affectedPgNames("...")`.
`fields`: `+riskAssessment`, `+managementZones`, `+codeLevelVulnerabilityDetails`, `+globalCounts`, `+description`, `+remediationDescription`, `+affectedEntities`, `+exposedEntities`, `+relatedEntities`, `+relatedContainerImages`, `+entryPoints`, `+vulnerableComponents`†. `sort`: `status`, `technology`, `firstSeenTimestamp`, `lastUpdatedTimestamp`, `riskAssessment.riskScore`, `riskAssessment.riskLevel`, prefix `-` for descending.

Mute body: `{"reason": "CONFIGURATION_NOT_AFFECTED", "comment": "Patched in change CHG123"}`; reasons `CONFIGURATION_NOT_AFFECTED`, `FALSE_POSITIVE`, `IGNORE`, `OTHER`, `VULNERABLE_CODE_NOT_IN_USE`; unmute reasons `AFFECTED`, `CONFIGURATION_AFFECTED`, `FALSE_NEGATIVE`, `OTHER`, `VULNERABLE_CODE_IN_USE`†. Automation should report, not mute: muting is a human risk decision.

## Extensions 2.0
| Usage | Method, path | Scope |
|---|---|---|
| List extensions | `GET /extensions` (`name`, `pageSize`) | `extensions.read` |
| Upload a signed package | `POST /extensions` multipart `file=@custom_ext.zip` (query `validateOnly`) | `extensions.write` |
| Versions / details | `GET /extensions/{name}`, `GET /extensions/{name}/{version}` | `extensions.read` |
| Configuration schema | `GET /extensions/{name}/{version}/schema` | `extensions.read` |
| Activate version in the environment | `GET` / `PUT /extensions/{name}/environmentConfiguration` body `{"version": "1.2.3"}`; `DELETE` deactivates | `extensionEnvironment.read/.write` |
| Monitoring configurations | `GET` / `POST /extensions/{name}/monitoringConfigurations`; `GET` / `PUT` / `DELETE .../monitoringConfigurations/{configurationId}` | `extensionConfigurations.read/.write` |
| Configuration status | `GET /extensions/{name}/monitoringConfigurations/{configurationId}/status` | `extensionConfigurations.read` |
| Delete a version | `DELETE /extensions/{name}/{version}` | `extensions.write` |

Monitoring configuration body (array): `[{"scope": "ag_group-default" | "HOST-..." | "HOST_GROUP-..." | "environment", "value": {"enabled": true, "description": "...", "version": "1.2.3", "featureSets": ["default"], ...extension-specific keys}}]`. Build `value` from the version's schema; upload requires the extension certificate to be trusted in the environment.

## Releases (`releases.read`)
`GET /releases` with `releasesSelector` (`product("...")`, `stage("...")`, `version("...")`, `name("...")`†), `from`, `to`, `sort`, `pageSize`, `nextPageKey`. Reflects deployment events and release tags (`DT_RELEASE_*`).

## OpenTelemetry ingest
`POST /otlp/v1/traces` (`openTelemetryTrace.ingest`), `/otlp/v1/metrics` (`metrics.ingest`), `/otlp/v1/logs` (`logs.ingest`); protobuf over HTTP (`application/x-protobuf`). Point an OTel Collector at them; Ansible only configures the collector, it does not speak OTLP itself.
