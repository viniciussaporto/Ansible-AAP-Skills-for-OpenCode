---
name: ansible-architecture
description: "Designing Ansible and Red Hat Ansible Automation Platform (AAP) automation before code exists - repo layout, collections vs roles, inventory and variable strategy, execution environments, AAP topology (controller, hub, EDA, gateway, mesh), RBAC and credential design. Use when starting or restructuring an automation project, choosing between design options, reviewing an architecture proposal, or when a request mentions 'how should we structure', 'monorepo vs collections', 'inventory design', 'instance groups', 'execution environments' or 'configuration as code for AAP'. Not for writing tasks (ansible-coding) or fixing failures (ansible-debugging)."
metadata:
  version: "1.0.0"
  audience: DevOps/SRE engineers on ansible-core 2.16+ and AAP 2.4 / 2.5+
---

# Ansible / AAP architecture

## Overview
Decide what the automation is made of and where it runs before any YAML is written. Bad Ansible is rarely a syntax problem; it is a structure problem (variables in five places, playbooks that are scripts, AAP objects created by hand). The output of this skill is a one-page architecture note, not code.

## When to use
- New automation domain (patching, provisioning, app deploys, compliance, DR)
- Existing content is hard to change: environment branches, copy-pasted playbooks, `shell` everywhere
- Choosing: playbook repo vs role vs collection; static vs dynamic inventory; CLI vs AAP; one EE vs many
- Designing AAP objects (orgs, projects, inventories, credentials, job/workflow templates) or the mesh topology
- Reviewing someone else's design

Not for: writing content (ansible-coding), sequencing runs (ansible-orchestration), fixing runs (ansible-debugging).

## Process
1. Gather constraints with the clarifier protocol in ansible-ask: targets, connection, source of truth, versions, secrets, blast radius, change process. Do not design against assumptions you could have asked about.
2. Pick the packaging unit (table below).
3. Design inventory and the variable ladder.
4. Design execution: which EE, which mesh nodes, which credentials.
5. Map AAP objects and RBAC; decide how they are created (as code, never by hand).
6. Define quality gates (ansible-testing, ansible-linting).
7. Write the architecture note (template at the end) and get it reviewed before ansible-coding starts.

## Packaging decision
| Unit | Use when | Avoid when |
|---|---|---|
| Playbook repo (`playbooks/`, `roles/`, `inventories/`) | One team, one AAP org, content not shared | Content reused by other teams, custom plugins needed |
| Role | One reusable capability (install X, configure Y) with defaults and an argument spec | Needs custom modules/plugins or independent versioning |
| Collection | Shared/versioned content, custom modules/filters/inventory plugins, published to Private Automation Hub | Throwaway or single-org content (overhead without payoff) |

Rules of thumb:
- One collection per domain (`acme.linux`, `acme.windows`, `acme.observability`); roles inside it; entry playbooks in `playbooks/`; `meta/runtime.yml` with `requires_ansible`.
- Playbooks stay thin: hosts, a few vars, roles. Logic lives in roles.
- Semantic-version collections and pin them in `collections/requirements.yml` of every consuming project.

Reference layout for a playbook repo consumed by AAP:
```
repo/
├── ansible.cfg                      # minimal; the EE carries its own defaults
├── collections/requirements.yml     # pinned - AAP installs these on project sync
├── execution-environment.yml        # ansible-builder v3 (or a separate ee repo)
├── inventories/
│   ├── prod/{hosts.yml,group_vars/,host_vars/}
│   └── test/...
├── playbooks/                       # thin entrypoints, one per job template
├── roles/                           # only if not shipped in a collection
├── molecule/ (or extensions/molecule/ in a collection)
├── .ansible-lint  .yamllint  .pre-commit-config.yaml
└── aap/                             # AAP objects as code (infra.aap_configuration)
```

## Inventory design
- Source of truth is the CMDB, cloud or hypervisor, not hand-edited YAML. Use inventory plugins as AAP inventory sources: `amazon.aws.aws_ec2`, `azure.azcollection.azure_rm`, `vmware.vmware.vms`, `servicenow.itsm.now`, `community.proxmox.proxmox`, `microsoft.ad.ldap`. Static YAML only for small fixed estates.
- Derive groups instead of maintaining them: `keyed_groups`/`groups` in the plugin config, or a Constructed inventory in AAP (2.4+) layered over the sources. Smart inventories are legacy; do not design new ones.
- Group axes, in this order: platform (`linux`, `windows`), environment (`prod`, `test`), function (`db`, `web`), location. A host should not sit in two groups on the same axis.
- Inventory carries connection *method* (`ansible_connection`, port, auth type), never connection *secrets* - those are AAP credentials.

## Variable ladder (the precedence you design for)
Lowest to highest: role `defaults/` → inventory `group_vars/all` → `group_vars/<group>` (parent before child) → `host_vars` → play `vars`/`vars_files` → role `vars/` → `set_fact`/`register` → role/include params → extra vars (`-e`, AAP surveys, JT extra_vars).

Every variable has exactly one intended layer:
- Role behaviour switches → `defaults/`, documented in `meta/argument_specs.yml`
- Environment values → `group_vars/`
- Constants the role owns → role `vars/` (rare)
- Run-time choices → survey/extra vars, validated at the top of the play with `validate_argument_spec`
- Secrets → AAP credential at run time or Vault at rest; never plaintext in git

Anything else is drift waiting to happen.

## Execution design
- **Execution environment**: one EE per domain or team, built by CI from `execution-environment.yml`, tagged semver + git SHA, stored in Private Automation Hub. Job templates pin a tag; never `latest` in prod. The EE's ansible-core version is the only one that matters.
- **Where jobs run**: control nodes schedule, execution nodes run, hop nodes relay across network zones, container groups run jobs as pods on OpenShift. Put execution nodes near targets (latency, firewall rules, Kerberos realms). One instance group per network zone or security domain; pin job templates or inventories to it.
- **Capacity**: forks × concurrent jobs per node. Long-running Windows or network jobs starve capacity - give them their own instance group.
- **Windows and Linux**: separate plays (different connection plugins, become semantics, path handling). Do not multiplex with `when: ansible_os_family == 'Windows'` on every task.

## AAP object model and RBAC
Organization → Teams → Projects (git + branch + default EE), Inventories (+ sources, constructed), Credentials (machine, vault, SCM, registry, cloud, custom types, external secret lookups), Job Templates, Workflow Templates, Schedules, Notifications, Labels.
- Grant roles to teams on objects, never to individual users. `Use` on credentials, `Execute` on job templates, `Update` on projects. Admin only for the owning team.
- Every job template: pinned branch, pinned EE tag, explicit inventory, prompt-on-launch only for what legitimately varies, verbosity 1, concurrent jobs off unless proven safe.
- Manage the whole object graph as code with `infra.aap_configuration` (see ansible-orchestration). Treat AAP itself as a deployment target with dev/test/prod instances or orgs.
- AAP 2.4 vs 2.5+: 2.5 adds the platform gateway (single login, unified RBAC, APIs under `/api/gateway/` and `/api/controller/v2/`) and EDA event streams. Confirm the installed version before designing SSO/RBAC. Upstream names map to Red Hat names: AWX → automation controller, `awx.awx` → `ansible.controller`, Galaxy → Private Automation Hub.

## Anti-patterns to design out
- Environment branches (`prod` branch) → one branch, many inventories
- "Ansible as a script runner": long `shell` blocks → modules and idempotent roles
- Roles with undeclared side effects (reboots, firewall changes) → declare in `argument_specs` descriptions
- `delegate_to: localhost` as "run on the controller" → it runs inside the ephemeral EE
- Secrets in `group_vars`, tokens in surveys → credentials (ansible-security)
- Hand-clicked AAP objects with no export → CasC from day one
- 40-node workflows with no failure edges → ansible-orchestration

## Deliverable: architecture note
```
# <Domain> automation - architecture
## Context              what, who, current pain
## Constraints          targets, connection, versions, security, change process
## Decisions            each: choice + rationale + rejected alternative
## Repository layout
## Inventory & variables  sources, group axes, variable ladder
## Execution            EE, instance groups, credentials
## AAP objects          orgs/projects/JTs/workflows, managed as code
## Quality gates        lint profile, molecule scope, CI, promotion path
## Risks & open questions
```
One page. Hand off to ansible-coding once approved.
