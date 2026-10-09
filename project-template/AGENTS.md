# <repo name>

Project rules. They add to the global `AGENTS.md`; where they conflict, these win in this repo.

## What this repo is
<one paragraph: purpose, which hosts/services it manages, who consumes it>

## Layout
<tree of the top two levels and what lives where>

## How to validate a change
```
<exact commands, e.g. in WSL: ansible-lint --profile production; molecule test -s default>
```
A change is not done until these pass.

## How it runs for real
- Semaphore project: <name>, templates: <names / ids>
- Inventory: <path>, groups: <list>
- Gitea repo: http://gitea.home/<owner>/<repo>, default branch: <main>

## Conventions
- Branches: `fix/<issue>-<slug>`, `feat/<issue>-<slug>`
- Commits: `<type>: <summary> (#<issue>)`
- <naming, variable prefixes, tags, anything specific>

## Do not
- <things that look reasonable but break this repo>
