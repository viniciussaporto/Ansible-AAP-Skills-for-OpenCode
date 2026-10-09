---
name: ansible-linting
description: "Configuring and applying ansible-lint and yamllint - choosing a profile (min to production), writing .ansible-lint, .yamllint and .ansible-lint-ignore, interpreting rule IDs (fqcn[*], name[*], no-changed-when, risky-shell-pipe, var-naming, key-order, jinja[spacing], schema[*], syntax-check[*] ...), fixing violations properly instead of suppressing them, --fix, pre-commit and CI gates, and version or collection mismatches that produce false positives. Use when lint fails, when adding linting to a repository, when asked whether a rule may be skipped, or when a PR must pass the production profile. Broader test strategy is in ansible-testing."
metadata:
  version: "1.0.0"
---

# Linting Ansible content

## Overview
ansible-lint is the cheapest reviewer available. Treat its findings as defects to fix, not noise to silence; a `skip_list` entry needs the same justification as disabling a test.

## Setup
`pip install ansible-lint yamllint`. ansible-lint bundles its own ansible-core; keep it on the same major.minor as the EE's core, or `fqcn`, `args` and `syntax-check` rules disagree with reality. In CI, run it inside the EE.

`.ansible-lint`:
```yaml
---
profile: production            # min | basic | moderate | safety | shared | production
exclude_paths:
  - .cache/
  - .github/
  - collections/
  - molecule/**/create.yml
  - molecule/**/destroy.yml
offline: true                  # no Galaxy calls in CI
kinds:                         # map non-standard paths
  - playbook: "playbooks/**/*.yml"
  - tasks: "roles/*/tasks/**/*.yml"
mock_modules: []               # last resort for collections lint cannot install
mock_roles: []
enable_list:                   # opt-in rules worth having; confirm with `ansible-lint -L`
  - args
  - empty-string-compare
  - no-log-password
  - no-same-owner
  - name[prefix]
warn_list: []                  # temporary during migration; empty before declaring clean
skip_list: []                  # every entry carries a comment with the justification
loop_var_prefix: "^(__|{role}_)"
var_naming_pattern: "^[a-z_][a-z0-9_]*$"
```
`.yamllint`:
```yaml
---
extends: default
rules:
  line-length:
    max: 160
    level: warning
  truthy:
    allowed-values: ["true", "false"]
    check-keys: false
  comments:
    min-spaces-from-content: 1
  document-start:
    present: true
  indentation:
    spaces: 2
    indent-sequences: consistent
ignore: |
  .cache/
  collections/
```
Rules change between releases: `ansible-lint -L` lists them and marks opt-in ones; `-T` lists tags.

## Profiles
`min` (parseable) → `basic` (formatting, names) → `moderate` (naming, vars) → `safety` (no `latest`, no risky shell) → `shared` (galaxy metadata, changelog, runtime) → `production` (certification grade). New content: `production`. Legacy: start at `basic`, fix, raise a level per iteration. `ansible-lint --generate-ignore` writes `.ansible-lint-ignore` as a baseline so new violations fail while old ones are burned down.

## Rule → correct fix (not the skip)
| Rule | Fix |
|---|---|
| `fqcn[action-core]`, `fqcn[action]` | `ansible.builtin.x` / `ns.coll.x`; `--fix` handles most |
| `name[missing]`, `name[casing]`, `name[template]` | name every task; capital first letter; Jinja only at the end of the name |
| `no-changed-when` | `changed_when:` or `creates`/`removes` on command, shell, raw, win_shell, win_command |
| `command-instead-of-module`, `command-instead-of-shell` | use the module; `command` when no shell features are used |
| `risky-shell-pipe` | `set -o pipefail &&` with `executable: /bin/bash` |
| `risky-file-permissions` | explicit `mode:` on file, copy, template, unarchive, get_url |
| `no-free-form` | `cmd:` or `argv:` instead of a free-form string |
| `partial-become` | set `become` and `become_user` together at the same level |
| `var-naming[no-role-prefix]`, `var-naming[pattern]` | role prefix; snake_case |
| `key-order[task]` | `name` first, then `when`/`block`, then the module |
| `jinja[spacing]`, `jinja[invalid]` | `{{ var | filter }}`; `--fix` |
| `no-jinja-when` | drop `{{ }}` inside `when` |
| `literal-compare` | `when: var` / `when: not var`, never `== true` |
| `ignore-errors` | `failed_when:` or `block`/`rescue` |
| `no-handler` | move "restart when changed" into a handler with `notify` |
| `package-latest`, `latest[git]` | `state: present` with a version / `version:` |
| `risky-octal` | quote modes: `"0644"` |
| `loop-var-prefix[missing]` | `loop_control: loop_var: <role>_item` |
| `run-once[task]` | usually intentional: `# noqa: run-once[task]` with the reason, or restructure for `strategy: free` |
| `schema[meta]`, `meta-runtime[unsupported-version]`, `galaxy[*]` | fix `meta/main.yml` (`galaxy_info.platforms`, `min_ansible_version`), `meta/runtime.yml` `requires_ansible`, `galaxy.yml` version and changelog |
| `syntax-check[unknown-module]` | collection not installed for lint: install `requirements.yml`, set `ANSIBLE_COLLECTIONS_PATH`; `mock_modules` only as last resort |
| `args[module]` | wrong or renamed parameter - check `ansible-doc`; a false positive only when lint's core differs from the EE's |
| `deprecated-module`, `deprecated-bare-vars` | migrate to the replacement / quote `"{{ var }}"` |
| `inline-env-var` | `environment:` on the task |
| `no-relative-paths` | `{{ role_path }}/files/...` or rely on module file lookup |
| `no-log-password` | `no_log: true` on tasks with password or token parameters |
| `complexity[nesting]`, `complexity[tasks]` | split into task files or roles |
| `sanity[cannot-ignore]` | remove invalid entries from `tests/sanity/ignore-*.txt` |

## Suppression policy
- Inline: `# noqa: rule-id  -- reason` on the task's `- name:` line
- `skip_list`: only for rules that conflict with a documented convention; comment each
- `warn_list`: migration only; must be empty to call a repo clean
- Never `skip_list: [all]`; never disable `yaml[*]` wholesale
- `--fix` (or `--fix=rule1,rule2`) auto-corrects transform-capable rules (fqcn, jinja, key-order, name casing, yaml formatting). Review the diff and commit it separately as a refactor.

## Running
```bash
ansible-lint                              # whole project, kinds auto-detected
ansible-lint playbooks/x.yml roles/y      # subset
ansible-lint --profile production --fix
ansible-lint -f codeclimate > lint.json   # also sarif | pep8 | json for dashboards
ansible-lint --project-dir . --offline
```
pre-commit (versions illustrative - pin what matches your EE):
```yaml
repos:
  - repo: https://github.com/adrienverge/yamllint
    rev: v1.35.1
    hooks:
      - id: yamllint
  - repo: https://github.com/ansible/ansible-lint
    rev: v25.1.0
    hooks:
      - id: ansible-lint
        additional_dependencies: [jmespath]
```
CI: the `ansible/ansible-lint` GitHub action, or the EE image in GitLab (ansible-testing). Errors fail the pipeline; warnings only during migration.

## Traps
- Lint's bundled ansible-core newer or older than the EE → spurious `args`, `fqcn` and deprecation findings. Pin both.
- Roles outside `roles/` or playbooks outside `playbooks/` are misclassified or skipped → `kinds`.
- Role directories with dashes → `role-name`; rename rather than skip.
- Monorepos: one `.ansible-lint` per project root, or `--project-dir`.
- Windows content: `win_shell` and `win_command` still need `changed_when`; `command-instead-of-module` knows few Windows mappings, so judge those manually.
- Molecule `create.yml`/`destroy.yml` generated from templates violate many rules → exclude the paths, do not lower the profile.
- ansible-core 2.19+ templating changes: lint releases older than the core may misparse; upgrade lint together with the core.
