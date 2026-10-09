---
name: ansible-coding
description: "Writing, refactoring and reviewing Ansible content - playbooks, roles, collections, custom modules and filters, Jinja2 templates, requirements.yml, ansible.cfg and execution-environment.yml - to a standard that passes ansible-lint's production profile and runs unchanged inside an AAP execution environment. Use whenever asked to write or change Ansible YAML, a role, a collection, a module, a template or an EE definition, or to review a pull request containing them. Design decisions go to ansible-architecture; failing runs go to ansible-debugging."
metadata:
  version: "1.0.0"
---

# Ansible coding standard

## Overview
Ansible code is judged on three things: it converges to the declared state, it reports no changes on the second run, and someone else can read the job output as a runbook. Everything below serves those three.

## Before writing
Confirm from the repo, the EE, or one short question (clarifier protocol in ansible-ask):
- target platform and connection method
- ansible-core version *inside the EE* (`ansible-navigator exec -- ansible --version`, or `podman run --rm <ee> ansible --version`)
- collections available (`ansible-galaxy collection list` in the EE) and pinned in `collections/requirements.yml`
- existing conventions: `.ansible-lint` profile, role/variable prefixes, layout

Never invent module parameters. `ansible-doc ns.coll.module` is the truth; if you cannot run it, say the option must be verified.

## Non-negotiables
| Rule | Why |
|---|---|
| FQCN for every module and plugin (`ansible.builtin.copy`, `ansible.windows.win_copy`) | Deterministic resolution; lint `fqcn[*]` |
| Every task has a `name`, capitalised, stating the state it ensures | Job output is the runbook |
| Modules over `command`/`shell`; when unavoidable: `changed_when`, `creates`/`removes`, `failed_when`, `set -o pipefail` for pipes | Idempotency and honest change reporting |
| Explicit `state:` on every module that has one | Defaults have changed between versions |
| `loop` + `loop_control: label` (never `with_*`) | Readable output, no secret leakage |
| `no_log: true` on anything touching secrets | Job output is stored and shared (ansible-security) |
| `become` at task/block level with explicit `become_user` | Least privilege; lint `partial-become` |
| `block`/`rescue`/`always` instead of `ignore_errors` | Failures stay visible and handled |
| Handlers for restarts, `notify`, `meta: flush_handlers` when order matters | One restart per run |
| Role variables prefixed with the role name and documented in `meta/argument_specs.yml` | No precedence surprises; roles validate their inputs |
| Collections pinned in `collections/requirements.yml` | Reproducible EE and project sync |
| Check-mode aware: `check_mode: false` only on read-only tasks whose result later tasks need | `--check` and AAP "Check" job type stay usable |

## Canonical patterns

Thin playbook:
```yaml
---
- name: Configure web tier
  hosts: web
  gather_facts: true
  roles:
    - role: acme.linux.web
      vars:
        acme_web_port: 8443
```

Role skeleton (`ansible-galaxy role init`, then trim):
```
roles/web/
├── defaults/main.yml        # every tunable with a safe default
├── meta/argument_specs.yml  # validated at include time
├── meta/main.yml            # galaxy_info.platforms, dependencies: []
├── tasks/main.yml           # import_tasks per phase: install, configure, service
├── handlers/main.yml
├── templates/*.j2
├── vars/main.yml            # constants only (rare)
└── molecule/default/
```

Command with honest idempotency:
```yaml
- name: Initialize PostgreSQL data directory
  ansible.builtin.command:
    argv: [/usr/bin/initdb, -D, "{{ pg_data_dir }}"]
    creates: "{{ pg_data_dir }}/PG_VERSION"
  become: true
  become_user: postgres
```

Shell with a pipe:
```yaml
- name: Count established sessions
  ansible.builtin.shell:
    cmd: set -o pipefail && ss -tn | grep -c ESTAB
    executable: /bin/bash
  register: sessions
  changed_when: false
  failed_when: sessions.rc not in [0, 1]
```

Failure handling with rollback:
```yaml
- name: Deploy application release
  block:
    - name: Stop application service
      ansible.builtin.service:
        name: app
        state: stopped
    - name: Unpack release
      ansible.builtin.unarchive:
        src: "{{ app_release_archive }}"
        dest: "{{ app_releases_dir }}"
        remote_src: true
  rescue:
    - name: Restore previous release symlink
      ansible.builtin.file:
        src: "{{ app_previous_release }}"
        dest: "{{ app_current_link }}"
        state: link
    - name: Fail after rollback
      ansible.builtin.fail:
        msg: "Deploy failed on {{ inventory_hostname }}: {{ ansible_failed_result.msg }}"
  always:
    - name: Start application service
      ansible.builtin.service:
        name: app
        state: started
```

Template with validation and a handler:
```yaml
- name: Render nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    validate: nginx -t -c %s
  notify: Restart nginx
```

HTTP call with retries and no leakage (reused by dynatrace-api-v2):
```yaml
- name: Register deployment with the API
  ansible.builtin.uri:
    url: "{{ api_url }}/deployments"
    method: POST
    headers:
      Authorization: "Bearer {{ api_token }}"
    body_format: json
    body:
      name: "{{ app_name }}"
    status_code: [200, 201]
    timeout: 30
  register: api_result
  retries: 3
  delay: 5
  until: api_result.status in [200, 201]
  no_log: true
  delegate_to: localhost
  run_once: true
```

## Jinja2 and variables
- `when:` is a bare expression; never `{{ }}` inside it (`no-jinja-when`). Booleans: `when: var | bool`, not `== true`.
- `default()` for optional values, `mandatory` for required, `omit` to drop a parameter.
- Everyday filters: `combine`, `dict2items`/`items2dict`, `selectattr`/`rejectattr`/`map`, `ternary`, `regex_replace`, `to_nice_json`/`to_nice_yaml`, `b64encode`, `ansible.builtin.split`, `urlencode`; `community.general.json_query` needs `jmespath` in the EE.
- ansible-core 2.19+ replaced the templating engine (Data Tagging). Former warnings are now errors: conditionals that do not evaluate to a boolean, templates nested inside templated values, some implicit type coercions. Read the 2.19 porting guide before moving an EE to it and run the role test suite under the new core first.
- Naming: `snake_case`; role prefix; booleans end in `_enabled`/`_required`; lists are plural; internal or registered vars start with `_`.

## Collections and plugins
Layout: `galaxy.yml`, `meta/runtime.yml` (`requires_ansible: ">=2.16"`), `plugins/{modules,filter,lookup,inventory}`, `roles/`, `playbooks/`, `docs/`, `tests/`, `changelogs/`.
Module rules: `AnsibleModule(argument_spec=..., supports_check_mode=True)`; compute the change first and apply only when `not module.check_mode`; return `changed`, `diff` (`before`/`after`) and a documented result shape; `no_log=True` on secret params; `DOCUMENTATION`/`EXAMPLES`/`RETURN` blocks (sanity tests check them). Test flow in ansible-testing.

## Execution environments (ansible-builder v3)
```yaml
---
version: 3
images:
  base_image:
    name: registry.redhat.io/ansible-automation-platform-25/ee-minimal-rhel9:latest  # pin a tag in prod
dependencies:
  galaxy: requirements.yml     # collections, pinned
  python: requirements.txt     # e.g. jmespath, pypsrp[kerberos], netaddr
  system: bindep.txt           # e.g. krb5-devel [platform:rpm]
additional_build_steps:
  append_final:
    - COPY krb5.conf /etc/krb5.conf   # only when Kerberos targets exist
```
`ansible-builder build -t hub.example.com/ee/linux:1.4.0 --container-runtime podman`, push to Private Automation Hub, reproduce AAP locally with `ansible-navigator run playbooks/x.yml --eei <image> -m stdout`. Tag = semver + SHA; job templates pin the tag.

## AAP-specific rules
- Jobs are non-interactive: `pause` only with `seconds:`; no `vars_prompt`; `expect` only with explicit responses.
- The EE filesystem is ephemeral: read from the project, hand results on with `set_stats` (workflow artifacts) or push them elsewhere.
- `delegate_to: localhost` means inside the EE on an execution node, not the controller host. No `~/.ssh`, no persistent caches.
- Survey answers are extra vars (highest precedence): validate them first with `validate_argument_spec` or `assert`.
- Facts: prefer `gather_subset: [min]` plus targeted `ansible.builtin.setup` calls; enable fact caching only with an understood staleness policy.

## Review checklist before "done"
1. `ansible-lint --profile production` clean (ansible-linting)
2. `--syntax-check`, then `--check --diff` against a test inventory
3. Two consecutive runs; second reports `changed=0` (ansible-testing)
4. No `shell` without `changed_when`; no `ignore_errors`; no plaintext secrets; `no_log` where needed (ansible-security)
5. Every role tunable in `argument_specs.yml` with a default and a description
6. Ran inside the target EE, not only in a venv
