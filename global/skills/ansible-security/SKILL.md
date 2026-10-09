---
name: ansible-security
description: "Handling secrets, privilege and exposure in Ansible and AAP - ansible-vault (vault IDs, encrypt_string, rekey), no_log and output leakage, AAP credential types and custom credential types with injectors, external secret lookups (HashiCorp Vault, CyberArk, Azure Key Vault, AWS Secrets Manager), least-privilege become and runas, injection-safe command construction, API tokens and RBAC, supply-chain pinning and collection signing. Use whenever a task, role, job template, survey, template or EE touches a password, token, key, certificate or privilege escalation, and when reviewing content before it lands in a shared repository or a production job template."
metadata:
  version: "1.0.0"
---

# Ansible / AAP security hygiene

## Overview
Job output is stored, searchable and shared; git is forever; extra vars override everything. Design so a secret is never *in* Ansible content, only injected at run time, and so a compromised job template cannot escalate beyond its purpose.

## Rules
1. No plaintext secrets in git, inventory, surveys, JT extra vars or rulebooks.
2. At rest: `ansible-vault`. At run time: AAP credentials injected as env vars, extra vars or files - preferred, because rotation happens in one place and RBAC governs use.
3. `no_log: true` on every task whose arguments or results contain a secret: `uri` calls with tokens, `set_fact` of secrets, loops over credentials (plus `loop_control: label`). Verbosity 3 prints module arguments; `no_log` still masks them.
4. Least privilege: `become` per task or block with an explicit `become_user`; sudoers scoped to commands; Windows `runas` with a dedicated service account (ansible-windows).
5. Nothing untrusted reaches a shell unquoted.
6. Pin collections, EE base image tags and Python dependencies; prefer signed content from Private Automation Hub.

## Vault
```bash
ansible-vault encrypt_string --vault-id prod@prompt 'S3cret' --name vault_db_password
ansible-vault view   --vault-id prod@prompt inventories/prod/group_vars/all/vault.yml
ansible-vault rekey  --vault-id prod@prompt --new-vault-id prod@prompt inventories/prod/group_vars/all/vault.yml
ansible-playbook site.yml --vault-id dev@~/.vault-dev --vault-id prod@prompt
```
- One vault ID per environment. The password file is a script that fetches from a secret manager, not a plaintext file in `$HOME` on a shared host.
- Convention: `group_vars/<env>/vault.yml` holds `vault_db_password`; `vars.yml` holds `db_password: "{{ vault_db_password }}"` so grep and lint see the variable name without the value.
- In AAP: one Vault credential per vault ID (`vault_id` field) attached to the JT; several can be attached.
- Vault protects at rest only. A task that `debug`s the variable still leaks it.

## AAP credentials
- Built-in types: Machine (SSH/WinRM user, key or password, become password), Vault, Source Control, Container Registry, Red Hat Ansible Automation Platform (controller token), Network, cloud providers, GitHub/GitLab PAT, Kubernetes bearer token.
- **Custom credential type** = `inputs` (fields; `secret: true` hides and encrypts) plus `injectors` (`env`, `extra_vars`, `file` via `{{ tower.filename }}`). Use it for API tokens (Dynatrace, ServiceNow) instead of surveys:
```yaml
inputs:
  fields:
    - id: dt_url
      type: string
      label: Dynatrace environment URL
    - id: dt_token
      type: string
      label: API token
      secret: true
  required: [dt_url, dt_token]
injectors:
  extra_vars:
    dynatrace_url: "{{ dt_url }}"
    dynatrace_token: "{{ dt_token }}"
```
- **External secret lookups**: HashiCorp Vault (KV, signed SSH certs), CyberArk (CCP, Conjur), Azure Key Vault, AWS Secrets Manager, Delinea/Thycotic, Centrify. Create the lookup credential, then link a field of a normal credential to it; the secret never persists in AAP's database.
- RBAC: grant `Use` (launch with it), not `Read` or `Admin`. Credential-type creation is superuser-only. Prompt on launch for credentials only where the launcher legitimately chooses.
- Tokens: one service account per integration, `read` scope unless writes are required, expiry set, stored as a credential, never in extra vars.

## Privilege escalation
- Play-level `become: true` only for plays that are entirely privileged; otherwise task or block level.
- sudo with passwordless rules: `become_flags: -H -S -n` so missing rights fail fast instead of hanging on a prompt.
- Record what a role needs in its `argument_specs` description ("requires root for package install and /etc/x").
- Never `become_user: root` for read-only checks.

## Injection-safe tasks
```yaml
# BAD
- ansible.builtin.shell: "useradd {{ survey_username }}"
# GOOD
- name: Ensure user exists
  ansible.builtin.user:
    name: "{{ survey_username }}"
    state: present
# When a command is unavoidable
- name: Register node
  ansible.builtin.command:
    argv: [/usr/local/bin/tool, --name, "{{ survey_username }}"]
```
Validate survey and extra-var inputs first: `validate_argument_spec`, or `assert: that: survey_username is match('^[a-z][a-z0-9_-]{2,31}$')`. Use `| quote` when a value must be interpolated into a shell string; on Windows pass values as parameters with `| ansible.windows.quote`.

## Leakage checklist
- `no_log` on secret tasks; `debug: var=hostvars` never in shared runs
- `set_stats` artifacts are visible to every workflow node and in the job view - no secrets
- `register` of a result containing a token, then `debug` of it later
- Fact caching (Redis, jsonfile) stores `set_fact ... cacheable: true` values
- `diff: false` on templates that render secret files
- Job output retention schedule in AAP; log forwarding to a SIEM includes stdout
- EE images with baked-in keytabs, SSH keys or `.netrc` - inject at run time instead

## Supply chain
- `collections/requirements.yml` with exact versions; Private Automation Hub as the only source for prod orgs (Galaxy credential order: hub first, public Galaxy last or absent)
- Collection signing in the hub, then `ansible-galaxy collection install --keyring ... --required-valid-signature-count 1`
- EE base images from `registry.redhat.io` pinned by tag or digest; rebuild on CVE; scan images in CI
- Python deps pinned in `requirements.txt`; no `pip install` at job time
- Third-party modules and plugins are code running on execution nodes with the job's credentials - review them as such

## Pre-merge review
1. `grep -rniE 'password|token|secret|key' --include='*.yml' .` - every hit is vaulted or a reference
2. Every secret-touching task has `no_log`
3. No `shell` with unquoted survey or extra-var values
4. `become` scope minimal and explicit
5. Credentials come from an AAP credential (type), not survey text
6. Collections and EE pinned; hub is the source
