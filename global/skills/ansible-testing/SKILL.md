---
name: ansible-testing
description: "Testing Ansible roles, playbooks and collections - syntax and check/diff dry runs, Molecule scenarios (podman or delegated), ansible-test sanity/units/integration for collections, idempotence verification, assert-based verify playbooks, and CI pipelines that run inside the same execution environment as production, plus AAP check-mode and canary job templates. Use when asked to add or fix tests, set up Molecule or CI, prove a change is idempotent, or before merging any Ansible change. Lint configuration and rule fixes live in ansible-linting."
metadata:
  version: "1.0.0"
---

# Testing Ansible content

## Overview
"It ran on my laptop" proves nothing: the EE, the target OS and the second run are where Ansible breaks. Layers, cheapest first:
1. Static - yamllint, ansible-lint, `--syntax-check` (ansible-linting)
2. Dry run - `ansible-playbook --check --diff` against a test inventory
3. Converge + idempotence - Molecule for roles/collections, or two real runs
4. Verify - assertions on observable state
5. Integration - `ansible-test integration` or lab hosts (Windows needs real VMs)
6. AAP - check-mode JT, canary limit, promotion workflow

## Test-first for a role
Write `molecule/default/verify.yml` with assertions describing the desired end state before implementing tasks. Run converge + verify → fails → implement → converge → idempotence → verify green. Keeps roles honest about what they promise. **REQUIRED SUB-SKILL when installed:** test-driven-development.

## Molecule (v6 / 24.x and later)
Install into the same Python as the EE's ansible-core: `pip install molecule 'molecule-plugins[podman]'`.
Layout - role: `molecule/default/{molecule.yml,converge.yml,verify.yml,prepare.yml}`; collection: `extensions/molecule/<scenario>/`.
```yaml
# molecule/default/molecule.yml
---
driver:
  name: podman
platforms:
  - name: rhel9
    image: registry.access.redhat.com/ubi9/ubi-init:latest   # systemd-capable
    command: /sbin/init
    privileged: true
    pre_build_image: true
provisioner:
  name: ansible
  env:
    ANSIBLE_COLLECTIONS_PATH: ../../collections
  inventory:
    group_vars:
      all:
        acme_web_port: 8080
verifier:
  name: ansible
```
```yaml
# converge.yml
- name: Converge
  hosts: all
  tasks:
    - name: Apply role under test
      ansible.builtin.include_role:
        name: acme.linux.web
```
```yaml
# verify.yml
- name: Verify
  hosts: all
  gather_facts: false
  tasks:
    - name: Collect service facts
      ansible.builtin.service_facts:
    - name: Assert web service is running
      ansible.builtin.assert:
        that:
          - ansible_facts.services['nginx.service'].state == 'running'
        fail_msg: nginx is not running after converge
```
`molecule test` sequence: dependency → cleanup → destroy → syntax → create → prepare → converge → **idempotence** → side_effect → verify → cleanup → destroy. Iterate with `molecule converge`, `molecule verify`, `molecule login`; `molecule test --destroy=never` to inspect a failure. One scenario per OS family or feature toggle. `lint` is no longer a Molecule step - run ansible-lint separately.
No container for: Windows, kernel/firmware, real network devices → `driver: default` (delegated) with `create.yml`/`destroy.yml` that provision a lab VM (Proxmox, vSphere, cloud modules), or `molecule-plugins[vagrant]`.

## ansible-test (collections)
Requires the checkout at `.../ansible_collections/<ns>/<name>/`.
```bash
ansible-test sanity --docker default -v             # docs, imports, pylint, yaml, compile
ansible-test units --docker default -v              # tests/unit/plugins/modules/test_x.py (pytest)
ansible-test integration --docker default <target>  # tests/integration/targets/<target>/tasks/main.yml
```
Sanity ignores go in `tests/sanity/ignore-<core>.txt` with a justification, never blanket. Unit-test modules by patching `AnsibleModule.exit_json`/`fail_json`, feeding `set_module_args`, and asserting `changed` and the result shape. Units are for logic, not for re-testing the remote API.

## Verification techniques
- `ansible.builtin.assert` with a `that:` list, `fail_msg`, `quiet: true`
- Read state; do not trust `changed`: `stat`, `service_facts`, `package_facts`, `command` with `changed_when: false`, `uri` with `status_code`, `wait_for` on a port, `ansible.windows.win_stat` / `win_service_info`
- `validate:` on `template`/`copy` (`nginx -t -c %s`, `visudo -cf %s`, `sshd -t -f %s`)
- `meta/argument_specs.yml` / `validate_argument_spec` make bad inputs fail at parse time
- `--check --diff` on a second run: any `changed` is a defect. Usual offenders: `command` without `creates`, templates with timestamps or unordered dicts, `lineinfile` regexes, `state: latest`, `get_url` without `checksum`, `file` without `mode`. Fix the task; `changed_when: false` only for truly read-only tasks.

## CI pipeline
Run everything in the production EE so results transfer.
```yaml
# .gitlab-ci.yml (GitHub Actions is analogous)
lint:
  image: hub.example.com/ee/linux:1.4.0
  script:
    - yamllint .
    - ansible-lint --profile production
molecule:
  image: hub.example.com/ee/linux:1.4.0    # podman-in-podman or a VM runner
  script:
    - ansible-galaxy collection install -r collections/requirements.yml -p collections
    - molecule test --all
ee-build:
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - ansible-builder build -t hub.example.com/ee/linux:$CI_COMMIT_TAG --container-runtime podman
    - podman push hub.example.com/ee/linux:$CI_COMMIT_TAG
```
pre-commit runs yamllint and ansible-lint locally (config in ansible-linting). Cache `~/.ansible/collections`. Gate merges on lint + molecule; gate EE promotion on a smoke JT in the test AAP.

## AAP-level tests
- **Check JT**: same playbook, Job Type = Check, diff on - first node of every prod workflow
- **Canary**: prompt-on-launch `limit`; first wave `serial: 1`
- **Promotion**: dev AAP (CasC applied by CI) → test → prod, same YAML, approval node between stages
- **EE smoke**: tiny JT that imports every collection and pings one host per platform (`ansible.builtin.ping`, `ansible.windows.win_ping`)

## Common mistakes
- Testing in a venv whose ansible-core differs from the EE
- A single converge with no idempotence step
- `verify.yml` that asserts on `changed` instead of observable state
- A Molecule image without systemd for a role that manages services
- Mocking so much that the test passes for any role
