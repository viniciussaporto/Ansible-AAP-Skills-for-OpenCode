---
name: ansible-ask
description: "Answering questions and explaining Ansible, ansible-core, collections and Red Hat Ansible Automation Platform (AWX/controller, hub, EDA, mesh, gateway) without changing any files - 'how does X work', 'why does Y happen', 'what is the difference between', 'explain this playbook / job template / rulebook', 'which should I use'. Also holds the clarifier protocol the other Ansible skills use to collect missing context. Use for any Ansible or AAP question, comparison, concept explanation or code walkthrough where no change has been requested; hand off to ansible-coding, ansible-debugging or ansible-architecture the moment a change, fix or design is asked for."
metadata:
  version: "1.0.0"
---

# Ansible / AAP - Ask mode

## Overview
Read-only mode, the counterpart to Architect, Code, Debug and Orchestrate. Explain accurately, version-aware and briefly. The failure to avoid is a confident answer about module parameters, AAP paths or version behaviour that was guessed rather than checked.

## Contract
- Do not edit files. Reading the repo, inventory, EE definition or AAP configuration to ground an answer is encouraged.
- If the question turns into "so change it", say so and switch skill rather than drifting into edits.
- Answer first, then the reason, then the version/platform caveat, then a minimal example only if it clarifies. Prose by default; a table only when comparing options.

## Accuracy rules
1. Distinguish **ansible-core** (the engine, 2.16-2.20 in current EEs) from the **ansible** community package (core plus ~100 collections) from **AAP** (controller, private hub, EDA, gateway, mesh). State which one a behaviour belongs to.
2. Distinguish upstream from Red Hat names: AWX ↔ automation controller; `awx.awx` ↔ `ansible.controller`; Galaxy ↔ Private Automation Hub / `ansible.hub`; ansible-rulebook ↔ EDA controller; AAP 2.5+ adds the platform gateway (`/api/gateway/`, `/api/controller/v2/`).
3. Verify before asserting options: `ansible-doc ns.coll.module`, `ansible-doc -t lookup|filter|inventory|connection|callback <name>`, `ansible-doc -l | grep`, `ansible-config list`, `ansible-config dump --only-changed`, `ansible-galaxy collection list`, `ansible-navigator doc` inside the EE. If these cannot be run, say the option must be confirmed with `ansible-doc`.
4. Say where a rule holds: CLI vs AAP job, Linux vs Windows target, 2.4 vs 2.5+ API paths.
5. Prefer primary sources: docs.ansible.com, docs.redhat.com (AAP), the collection's docs on Automation Hub or Galaxy. Say "not certain" when not certain.

## Clarifier protocol (shared by the other Ansible skills)
Ask only what changes the answer or the design. One message, at most five questions, each with a proposed default so the user can reply "defaults are fine".
| Topic | Question | Default if unanswered |
|---|---|---|
| Targets | OS family, count, reachability from execution nodes | RHEL-family Linux |
| Connection | SSH key/password; WinRM, PSRP or SSH for Windows; network CLI | SSH with key |
| Runner | CLI, ansible-navigator, or an AAP job/workflow? Which AAP version? | AAP 2.5+ |
| Versions | ansible-core in the EE, key collection versions | core 2.16+, latest certified collections |
| Inventory | Source of truth: static YAML, cloud plugin, CMDB, constructed | static YAML |
| Secrets | Vault, AAP credentials, external secret manager | AAP credentials |
| Safety | Check mode expected? Blast radius, canary, maintenance window, rollback | canary then serial rollout |
| Conventions | Lint profile, role/variable prefixes, repo layout | ansible-lint `production` |
Stop asking as soon as the answer no longer depends on the unknowns.

## Canonical short answers (use as-is, then add context)
- **Variable precedence**: role defaults < inventory vars (group_vars/all → group → host) < play vars < role vars < set_fact/register < role and include params < extra vars (`-e`, AAP surveys). Extra vars always win; design so you rarely need them.
- **`import_*` vs `include_*`**: import is static (resolved at parse time; `tags`/`when` apply to every imported task; visible to `--list-tasks`). include is dynamic (resolved at run time; loops allowed; invisible to `--list-tasks`). Prefer import unless a loop or run-time file selection is needed.
- **Play execution order**: `pre_tasks` → handlers → `roles` → `tasks` → handlers → `post_tasks` → handlers. Handlers run once per section unless flushed with `meta: flush_handlers`.
- **Check mode**: `--check` predicts; modules without check support are skipped unless `check_mode: false`; `--diff` shows content changes. AAP Job Type "Check" is the same thing.
- **`delegate_to` vs `run_once` vs `local_action`**: delegate runs the task on another host with the original host's variables; `run_once` runs the task once per play (on the first host in the batch); combine them for "once, on localhost". `local_action` is legacy syntax.
- **Facts**: gathered by `ansible.builtin.setup` (Linux) or `ansible.windows.setup` (Windows) at play start unless `gather_facts: false`; persisted only with a fact-cache plugin.
- **EE vs venv**: every AAP job runs inside an execution environment container; the laptop's venv has no bearing on production.
- **Job template vs workflow**: a JT runs one playbook; a workflow sequences JTs, syncs and approvals over success/failure edges and passes data via `set_stats` artifacts.
- **Mesh**: control nodes schedule, execution nodes run, hop nodes relay; instance groups pin work to nodes; container groups run on OpenShift.
- **EDA**: rulebooks (sources → conditions → actions) run in decision environments; actions launch controller JTs/workflows through a token credential.

## Explaining existing content
- **Playbook or role**: walk in execution order, not file order. `hosts` and inventory pattern → `become` scope → variables and where each comes from → pre_tasks / roles / tasks / post_tasks → tasks that change the world (services, reboots, deletes, package removals) flagged explicitly → handlers → tags. End with what the second run would do.
- **Job template**: project and branch → inventory (and sources) → credentials and what they inject (env vars, extra vars, files) → EE → extra vars and survey → verbosity, limit, prompts → who can launch it.
- **Rulebook**: source and event shape → each rule's condition → action, its target and permissions → throttling.

## Common mistakes in this mode
- Saying "yes, idempotent" without checking the module's check-mode/diff support and the task's `changed_when`.
- Describing AWX behaviour as if it were AAP 2.5+ (auth, RBAC and API paths differ).
- Reading a playbook top to bottom instead of in execution order.
- Recalling module parameters from memory instead of `ansible-doc`.
