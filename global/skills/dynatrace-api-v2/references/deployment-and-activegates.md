# Deployment (installers), ActiveGates, network zones

## Installer downloads (`InstallerDownload` scope)
| Usage | Method, path |
|---|---|
| Latest OneAgent installer | `GET /deployment/installer/agent/{osType}/{installerType}/latest` |
| Specific OneAgent version | `GET /deployment/installer/agent/{osType}/{installerType}/version/{version}` |
| Available versions | `GET /deployment/installer/agent/versions/{osType}/{installerType}` |
| Connection info (tenant, endpoints, token) | `GET /deployment/installer/agent/connectioninfo` (query `networkZone`, `defaultZoneFallback`) |
| Communication endpoints | `GET /deployment/installer/agent/connectioninfo/endpoints` (query `networkZone`) |
| Latest ActiveGate installer | `GET /deployment/installer/gateway/{osType}/latest` (query `arch`, `flavor`†) |
| ActiveGate versions | `GET /deployment/installer/gateway/versions/{osType}` |

| Path / query parameter | Values |
|---|---|
| `osType` | `windows`, `unix`, `aix`, `solaris`, `zos` (gateway: `windows`, `unix`) |
| `installerType` | `default` (`.exe` / `.sh`), `default-unattended` (Windows MSI in a zip), `paas`, `paas-sh`, `mainframe` |
| `flavor` | `default`, `multidistro`, `musl` |
| `arch` | `all`, `x86`, `arm`, `ppc`, `ppcle`, `s390`, `sparc` (default `x86`†) |
| `bitness` | `32`, `64`, `all` |
| `include` | technologies for PaaS installers (`java`, `apache`, `nginx`, `nodejs`, `dotnet`, `php`, `go`, `all`) |
| `skipMetadata` | `true` skips the metadata block in PaaS archives |
| `networkZone` | bakes the zone into the installer defaults |

Download on the control node (or directly on the target when it has access) with `ansible.builtin.get_url`:
```yaml
- name: Download OneAgent for Linux
  ansible.builtin.get_url:
    url: "{{ dt_api }}/deployment/installer/agent/unix/default/latest?{{ _q | urlencode }}"
    headers:
      Authorization: "Api-Token {{ dynatrace_paas_token }}"
    dest: /tmp/Dynatrace-OneAgent-Linux.sh
    mode: "0700"
    timeout: 120
  vars:
    _q:
      arch: x86
      flavor: default
  no_log: true
```
Verify the Linux script's signature before running it (the root certificate `dt-root.cert.pem` is published by Dynatrace; the script is an S/MIME-signed file verifiable with `openssl cms -verify`/`smime -verify`). Pin a version with `/version/{version}` in production instead of `latest`.

Install arguments passed to the installer (Linux `.sh`, Windows `.exe`; MSI uses `ADDITIONAL_CONFIGURATION="--set-..."`)†:
| Argument | Values |
|---|---|
| `--set-monitoring-mode=` | `fullstack`, `infra-only`, `discovery` |
| `--set-host-group=` | host group name (drives settings inheritance and auto-tags) |
| `--set-host-tag=` | `key=value`, repeatable |
| `--set-network-zone=` | zone name |
| `--set-host-name=` | override detected name |
| `--set-app-log-content-access=` | `true` / `false` |
| `--set-proxy=` | `host:port` |
| `--quiet` (Windows) | unattended |

Prefer the `dynatrace.oneagent` collection's role for rollout; check its README for the variable names of the pinned version.

## ActiveGates (`activeGates.read` / `activeGates.write`)
| Usage | Method, path |
|---|---|
| List | `GET /activeGates` |
| One | `GET /activeGates/{agId}` |
| Auto-update, one AG | `GET` / `PUT /activeGates/{agId}/autoUpdate` body `{"setting": "ENABLED"|"DISABLED"|"INHERITED"}` |
| Auto-update, global | `GET` / `PUT /activeGates/autoUpdate` body `{"globalSetting": "ENABLED"|"DISABLED"}`† |
| Update jobs | `GET /activeGates/updateJobs`, `GET` / `POST /activeGates/{agId}/updateJobs` body `{"targetVersion": "1.xxx.y"}`, `GET` / `DELETE /activeGates/{agId}/updateJobs/{jobId}` |

`GET /activeGates` filters: `hostname`, `osType` (`LINUX`, `WINDOWS`), `type` (`ENVIRONMENT`, `ENVIRONMENT_MULTI`), `networkAddress`, `loadBalancerAddress`, `networkZone`, `group`, `online` (`true`/`false`), `enabledModule` / `disabledModule` (e.g. `SYNTHETIC`, `EXTENSIONS_V2`, `KUBERNETES`, `AWS`), `containerized`, `fipsMode`, `autoUpdate` (`ENABLED`/`DISABLED`), `updateStatus` (`UP2DATE`, `OUTDATED`, `SCHEDULED`, `UPDATE_IN_PROGRESS`, `UPDATE_PENDING`, `UPDATE_PROBLEM`, `INCOMPATIBLE`, `SUPPRESSED`, `UNKNOWN`), `version` + `versionCompareType` (`EQUAL`, `LOWER`, `LOWER_EQUAL`, `GREATER`, `GREATER_EQUAL`).

Health gate before a maintenance that depends on ActiveGates:
```yaml
- name: Offline ActiveGates in the zone
  ansible.builtin.uri:
    url: "{{ dt_api }}/activeGates?{{ {'networkZone': dt_zone, 'online': 'false'} | urlencode }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  register: dt_ag
  failed_when: dt_ag.status != 200 or dt_ag.json.activeGates | length > 0
  no_log: true
  delegate_to: localhost
  run_once: true
```

## Network zones (`networkZones.read` / `networkZones.write`)
| Usage | Method, path |
|---|---|
| List | `GET /networkZones` |
| Read / create-or-update / delete | `GET` / `PUT` / `DELETE /networkZones/{id}`; `PUT` body `{"description": "...", "alternativeZones": ["zone-b"]}` |
| Feature switch | `GET` / `PUT /networkZoneSettings` body `{"networkZones": {"enabled": true}}`† |
Zone ids are lowercase names (`dc-porto`); a zone exists once an agent or AG reports it or it is created with `PUT`.
