# Monitored entities, custom devices, tags

## Endpoints
| Usage | Method, path | Scope |
|---|---|---|
| Find entities | `GET /entities` | `entities.read` |
| One entity | `GET /entities/{entityId}` | `entities.read` |
| Entity types and their properties / relationships | `GET /entityTypes`, `GET /entityTypes/{type}` | `entities.read` |
| Create or update a custom device | `POST /entities/custom` | `entities.write` |
| Read tags on entities | `GET /tags` | `entities.read` |
| Add manual tags | `POST /tags` | `entities.write` |
| Remove manual tags | `DELETE /tags` | `entities.write` |

## GET /entities
| Parameter | Values | Notes |
|---|---|---|
| `entitySelector` | selectors.md | required on the first page |
| `from`, `to` | time formats | default `now-3d`†; an entity is returned only if seen in the window |
| `fields` | `+properties`, `+properties.<name>` (e.g. `+properties.osType,+properties.ipAddress`), `+tags`, `+managementZones`, `+fromRelationships`, `+toRelationships`, `+firstSeenTms`, `+lastSeenTms`, `+icon` | `displayName`, `entityId`, `type` always returned |
| `pageSize` | default 50† | |
| `sort` | `name`, `-name` | |
| `nextPageKey` | | alone on follow-up pages |

Response: `entities[] { entityId, type, displayName, properties{}, tags[], managementZones[], fromRelationships{}, toRelationships{} }`, `totalCount`, `nextPageKey`.

Inventory reconciliation (hosts in the AAP inventory that Dynatrace has not seen in the last hour):
```yaml
- name: Hosts Dynatrace saw in the last hour
  ansible.builtin.uri:
    url: "{{ dt_api }}/entities?{{ _q | urlencode }}"
    headers: "{{ dt_headers }}"
    status_code: [200]
  vars:
    _q:
      entitySelector: 'type("HOST"),tag("env:{{ env }}")'
      fields: +properties.osType,+lastSeenTms
      from: now-1h
      pageSize: 500
  register: dt_hosts
  no_log: true
  delegate_to: localhost
  run_once: true

- name: Report inventory hosts without OneAgent data
  ansible.builtin.debug:
    msg: "{{ ansible_play_hosts_all | map('lower') | difference(dt_hosts.json.entities | map(attribute='displayName') | map('lower')) }}"
  run_once: true
```
Hostnames in Dynatrace may be FQDN or short names depending on OneAgent settings: normalise both sides before comparing. For more than one page use the pagination task in basics.md.

Host properties most used in automation†: `osType` (`LINUX`, `WINDOWS`, `AIX`, `SOLARIS`, `ZOS`), `osVersion`, `monitoringMode` (`FULL_STACK`, `INFRASTRUCTURE`, `DISCOVERY`), `state`, `ipAddress`, `installerVersion`, `hostGroupName`, `networkZone`, `cpuCores`, `physicalMemory`. Authoritative list: `GET /entityTypes/HOST`.

## POST /entities/custom (custom device)
| Field | Required | Notes |
|---|---|---|
| `customDeviceId` | yes | your stable id; same id = update |
| `displayName` | yes on create | |
| `type` | no | free text technology label, e.g. `F5-LTM` |
| `group` | no | custom device group |
| `ipAddresses`, `listenPorts`, `hostNames`, `dnsNames` | no | lists |
| `properties` | no | string map shown on the entity page |
| `configUrl`, `faviconUrl` | no | |
Returns 201 (created) or 204 (updated) with `entityId` when created. Pair with `POST /metrics/ingest` using dimension `dt.entity.custom_device=<entityId>` to attach metrics.

## Tags
Only **manual** (API/UI) tags can be added or removed; auto-tags come from `builtin:tags.auto-tagging` (settings.md) and environment/cloud tags from their source.

`POST /tags?entitySelector=...[&from=..&to=..]`
```json
{"tags": [{"key": "patched", "value": "2026-09-22"}, {"key": "owner", "value": "team-a"}]}
```
Response `200 {"matchedEntitiesCount": n, "appliedTags": [...]}`.

`DELETE /tags` query parameters: `key` (required), `value` (optional), `deleteAllWithKey` (`true` removes every value of the key), `entitySelector`, `from`, `to`. Response `{"matchedEntitiesCount": n}`.

```yaml
- name: Mark patched hosts
  ansible.builtin.uri:
    url: "{{ dt_api }}/tags?{{ {'entitySelector': _sel} | urlencode }}"
    method: POST
    headers: "{{ dt_headers }}"
    body_format: json
    body:
      tags:
        - key: last-patched
          value: "{{ now(utc=true).strftime('%Y-%m-%d') }}"
    status_code: [200]
  vars:
    _sel: >-
      type("HOST"),entityName.in({{ ansible_play_hosts | map('to_json') | join(',') }})
  register: dt_tag
  failed_when: dt_tag.json.matchedEntitiesCount | int != ansible_play_hosts | length
  no_log: true
  delegate_to: localhost
  run_once: true
```
Drop the `failed_when` equality check if Dynatrace names differ from inventory names; replace it with `> 0` and a report.
