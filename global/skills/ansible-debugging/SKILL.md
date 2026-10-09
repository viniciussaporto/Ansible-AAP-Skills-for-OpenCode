---
name: ansible-debugging
description: "Diagnosing failing or misbehaving Ansible runs and AAP jobs - UNREACHABLE and permission errors, 'MODULE FAILURE', undefined or wrong variables, templating errors, idempotency drift (changed on every run), slow plays, missing collections in the execution environment, jobs stuck pending, project or inventory sync failures, mesh/receptor problems, EDA activations not firing. Use whenever a playbook, role, job template, workflow or rulebook fails, hangs, is slow or does something unexpected, and before proposing any fix. For Windows connection errors also load ansible-windows; for Dynatrace API errors also load dynatrace-api-v2."
metadata:
  version: "1.0.0"
---

# Debugging Ansible and AAP

## Overview
Rigid process. The temptation is to edit a task and rerun; the discipline is reproduce, isolate, classify, then fix the cause once. **REQUIRED BACKGROUND when installed:** systematic-debugging. This skill supplies the Ansible-specific instruments.

## Process
1. **Capture** the exact failure: full task output (`-vvv` if not already), task name, host, module, and the run context (CLI or job id, EE tag, inventory, limit, extra vars). Never work from a paraphrase.
2. **Reproduce** minimally: `--limit one-host`, `--start-at-task`, `--tags`, `--step`, or a three-line playbook calling only the failing module. In AAP: relaunch with verbosity 3 and a limit, or run the same EE locally with `ansible-navigator run ... --eei <image> -m stdout`.
3. **Classify** with the signature table. Nearly everything is one of: connection/auth, interpreter/dependency, inventory/variables, module args, templating, privilege, environment (EE/collections), platform/capacity.
4. **Inspect** with the instruments for that class.
5. **One hypothesis, one change, rerun.** Keep a log of attempts.
6. **Fix the root cause**, then add the guard that would have caught it (assert, argument spec, lint rule, molecule test).
7. **Write up** with the template at the end.

## Instruments
Verbosity ladder: `-v` module results · `-vv` config and file paths · `-vvv` connection commands · `-vvvv` connection plugin internals · `ANSIBLE_DEBUG=1` engine internals (noisy).
```bash
ansible --version                                   # config file, python, collections path
ansible-config dump --only-changed                  # what deviates from defaults
ansible-inventory -i inv --graph                    # group tree Ansible actually sees
ansible-inventory -i inv --host web01               # merged inventory vars for one host
ansible-playbook p.yml --list-hosts --list-tasks --list-tags --syntax-check
ansible -i inv web01 -m ansible.builtin.setup -a 'filter=ansible_distribution*'
ansible-galaxy collection list                      # run it INSIDE the EE
ANSIBLE_KEEP_REMOTE_FILES=1 ansible-playbook -vvv p.yml
#   then on the target: python3 ~/.ansible/tmp/ansible-tmp-*/AnsiballZ_<mod>.py explode ; ... execute
ANSIBLE_STDOUT_CALLBACK=ansible.builtin.yaml        # readable results
ANSIBLE_CALLBACKS_ENABLED=ansible.posix.profile_tasks,ansible.posix.timer
ANSIBLE_LOG_PATH=/tmp/ansible.log
ansible-console -i inv                              # poke modules interactively
```
Show what a host really has: `ansible.builtin.debug: var=hostvars[inventory_hostname]` - only in isolated runs; it prints secrets.

## Error signature → usual cause → first check
| Signature | Usual cause | First check |
|---|---|---|
| `UNREACHABLE ... Permission denied (publickey,password)` | wrong user, key or credential | `-vvv` shows the ssh command; `ansible_user`; credential attached to the JT |
| `Host key verification failed` | unknown host key | `host_key_checking`, known_hosts inside the EE |
| `/bin/sh: python3: not found` / `Failed to discover interpreter` | interpreter discovery | `ansible_python_interpreter`, `interpreter_python=auto_silent` |
| `MODULE FAILURE` / `See stdout/stderr for the exact error` | module crashed on target: missing Python lib, wrong PowerShell version | `-vvv`; keep remote files; run the module by hand |
| `couldn't resolve module/action 'x'` | collection missing from EE or requirements; typo; not FQCN | `ansible-galaxy collection list` in the EE; `requirements.yml` |
| `'x' is undefined` | typo, precedence, host not in the group, facts not gathered | `ansible-inventory --host`; `gather_facts`; `default()` |
| `'dict object' has no attribute` | facts missing or structure differs | print the parent variable; `gather_subset` |
| `Timeout (12s) waiting for privilege escalation prompt` | become password, sudo `requiretty`, wrong become method | credential's become password; `-vvv` |
| `conflicting action statements` / `mapping values are not allowed` | YAML indentation, `key: value: x` | `--syntax-check`, yamllint |
| `template error while templating string` | Jinja syntax, missing filter dependency (jmespath, netaddr) | isolate in `debug: msg=` |
| `The conditional check ... failed` / `not a boolean` | ansible-core 2.19+ strict conditionals | make `when:` evaluate to a bool; porting guide |
| `Could not find or access '...'` | relative path resolved from playbook/role dir | `role_path`, `playbook_dir`, `files/` lookup order |
| `Data could not be sent to remote host` / `sudo: sorry, you must have a tty` | pipelining with `requiretty` | remove `requiretty` or disable pipelining |
| `target uses selinux but python bindings ... aren't installed` | missing `python3-libselinux` | install with `raw` first |
| `skipping: no hosts matched` | pattern, limit or group name | `--list-hosts` |
| `changed` on every run | `command` without `creates`, templates with timestamps or unordered dicts, `lineinfile` regex, `state: latest`, `get_url` without checksum | `--check --diff` on a second run |
| `winrm` / `psrp` / `kerberos` errors | Windows transport | ansible-windows |
| `cannot find collection` during project sync | org lacks a Galaxy/Hub credential or requirements unresolvable | Organization → Galaxy credentials (order matters) |

## Class playbooks
**Connection/auth**: `-vvv` prints the exact ssh/winrm/psrp invocation. Reproduce it by hand from an execution node, not a laptop. Confirm what the JT credential injects (credential type → injectors). SSH: `ansible_ssh_common_args`, `ProxyJump`, known_hosts inside the EE. Kerberos: `klist` inside the EE, `/etc/krb5.conf`, clock skew.

**Variables**: `ansible-inventory --host` shows merged inventory vars but not play or extra vars. `debug: var=x` at the failing spot. When the "right" value exists somewhere, suspect precedence: group hierarchy (`--graph`), `hash_behaviour`, survey/extra vars overriding everything.

**Idempotency drift**: run twice with `--diff`; every `changed` on run two is a defect. Fix the task; do not hide it with `changed_when: false` unless the task is truly read-only.

**Performance**: `profile_tasks` first, then in order: fact gathering (`gather_subset`, fact cache), `forks` (default 5), `pipelining=True`, `strategy: free` where hosts are independent, `async`/`poll` for long tasks, ControlPersist, loops calling `package` per item → pass a list, `serial` too small, execution node far from targets. Mitogen is unsupported on AAP.

**EE/collections**: the EE decides. `ansible-navigator run p.yml --eei <tag> -m stdout` reproduces AAP exactly. `podman run --rm <ee> ansible-galaxy collection list` and `pip list`. Missing Python libs → `requirements.txt`, rebuild, retag, repin the JT.

## AAP-specific
- **Job output**: JT verbosity 0-5. `Job Details` shows an "explanation" for launch failures. API: `/api/controller/v2/jobs/<id>/stdout/?format=txt` (2.5+; `/api/v2/...` on 2.4) and `/jobs/<id>/job_events/`. CLI: `pip install awxkit` → `awx jobs stdout <id>`, `awx jobs get <id>`.
- **Stuck in pending**: no capacity (Instance Groups → capacity), instances offline, JT pinned to an empty instance group, concurrency disabled with a job already running, receptor mesh broken → on the node `receptorctl --socket /run/receptor/receptor.sock status`, `awx-manage list_instances`, health check in the UI.
- **Project sync fails**: SCM credential, branch/ref, `collections/requirements.yml` needs an org-level Galaxy/Hub credential, `roles/requirements.yml`, submodules. The project update is a normal job with output.
- **Inventory sync fails**: the plugin runs inside the EE - missing SDK (boto3, azure), credential scopes, `source_vars` YAML. Output under Jobs → inventory update.
- **Credential not applied**: type mismatch (Machine vs Vault), prompt-on-launch left unset, several vault credentials need `vault_id`.
- **Container groups (OpenShift)**: image pull errors (registry credential, EE tag), pod spec override, quotas → `oc get pods -n <ns>` while the job runs.
- **Logs**: RPM install → `/var/log/tower/`, `journalctl -u automation-controller`, `journalctl -u receptor`. Containerized (2.5+) → `podman ps`, `podman logs automation-controller-task|automation-controller-web|receptor|automation-gateway`.
- **Gateway (2.5+)**: 401/403 after an upgrade is token/auth-mapper config, not the playbook. Check gateway logs before touching job templates.
- **EDA**: reproduce locally with `ansible-rulebook -r rulebook.yml -i inventory.yml --verbose`; activation logs in the UI; decision environment lacking the source plugin's Python deps; controller token credential without execute rights on the JT; condition never true (add a `debug` action); event stream secret/header mismatch; restart-policy loops.
- **Timeouts**: JT `Timeout` field vs `ansible_command_timeout`/`ansible_connect_timeout` (network devices) vs WinRM/PSRP read timeouts (ansible-windows).

## Write-up (paste into the ticket or PR)
```
Symptom:        <exact error, host, job id, EE tag>
Reproduction:   <minimal command>
Root cause:     <one sentence>
Fix:            <change and why it addresses the cause>
Guard added:    <assert / lint rule / test / runbook note>
Ruled out:      <hypotheses tried and why they were wrong>
```
