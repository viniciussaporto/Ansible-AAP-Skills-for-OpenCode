---
name: issue-tracking
description: "Running the lifecycle of a bug, incident or task in the self-hosted Gitea at http://gitea.home - creating well-formed issues, triage (severity, labels, milestone, assignee), reproducing and root-causing, fixing on a branch, opening a pull request linked to the issue, verifying, and closing with a resolution note; plus incident write-ups and follow-up issues. Use when asked to open, triage, update, investigate, fix or close an issue, when a failure should be tracked, when a PR must reference an issue, or when a request mentions 'ticket', 'bug', 'incident', 'root cause', 'postmortem' or an issue number like #42."
metadata:
  version: "1.0.0"
---

# Issue tracking and resolution (Gitea)

## Overview
An issue is the record of why a change happened. Every change to infrastructure or automation should be traceable: issue → branch → PR → merge → verification → close. The Gitea MCP exposes consolidated, action-based tools (one tool, several `method` values); list the server's tools once per session instead of guessing names.

## Lifecycle
| Stage | Do | Done when |
|---|---|---|
| 1. Capture | Search open and closed issues for duplicates first. Create with the template below. | Issue exists, no duplicate |
| 2. Triage | Set labels (`type/bug`, `type/task`, `type/incident`, `sev/1..4`, `area/<service>`), milestone, assignee. | Labels + severity set |
| 3. Reproduce | Minimal reproduction with exact command, version and output; paste it as a comment. | Repro recorded, or "cannot reproduce" with what was tried |
| 4. Root cause | One sentence cause plus the evidence (log line, diff, config). Distinguish cause from trigger. | Comment "Root cause: ..." |
| 5. Fix | Branch `fix/<issue-number>-<slug>` (or `feat/`, `chore/`). Smallest change that removes the cause, plus the guard that would have caught it (test, lint rule, assert). | Commits pushed |
| 6. PR | Title `<type>: <summary> (#<n>)`, body from the template, `Fixes #<n>` so merge closes it. | PR open, linked |
| 7. Verify | Run the verification from the PR (lint, molecule, Semaphore check run, curl). Paste the evidence. | Evidence in PR |
| 8. Close | Merge closes the issue; add the resolution note. Open follow-up issues for anything deferred. | Issue closed with note |

## Issue template
```markdown
## Summary
<one sentence: what is wrong, where>

## Impact
<who/what is affected; severity sev/1 outage .. sev/4 cosmetic>

## Steps to reproduce
1. ...
**Expected:** ...
**Actual:** ... (exact error text in a code block)

## Environment
<host/VM id, service + version, ansible-core/collection versions, Semaphore template id>

## Evidence
<logs, task id, screenshots; no secrets>
```

## PR template
```markdown
Fixes #<n>

## Cause
<one sentence>

## Change
- <file>: <what and why>

## Verification
- [ ] <command> → <result>
- [ ] Semaphore task #<id> green (check mode first if destructive)

## Rollback
<revert commit / snapshot name / previous version>
```

## Resolution note (closing comment)
`Resolved by <PR link>. Root cause: <sentence>. Verified by <evidence>. Follow-ups: #<n> (or none).`

## Incidents
For `type/incident`: keep a timeline in the issue (UTC timestamps, action, who/what), mitigation first and fix second, and a short postmortem comment at close: impact, detection, cause, what fixed it, what prevents recurrence (each prevention item becomes its own issue).

## Rules
- Titles are symptoms, not guesses: "Semaphore task 'patch-web' fails on web02 with UNREACHABLE", not "SSH broken".
- One problem per issue. Split when a comment starts with "also".
- Never paste tokens, passwords, private keys or full inventories with secrets into issues or PRs; redact and say so.
- Do not close an issue on "should be fixed"; close on evidence.
- Ansible failures: use `ansible-debugging` for the investigation and link its write-up.
