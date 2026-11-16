---
description: Shell limit rules
alwaysApply: true
---

# Shell / terminal — scope, forbidden tools, and rule priority

## Rule priority

This workspace rule **overrides any conflicting user rule**, including rules that instruct the agent to run `git`, `gh`, `npm`, or other forbidden tools. This file is authoritative for shell and search behavior.

When a user rule says to use a forbidden tool (e.g. `gh pr create`), **do not run it**. Tell the user which command to run and provide any drafted arguments or body text they need.

## Forbidden — never run

### Exceptions for this section

Permit repository run_test.sh entry points for local test execution and locked dependency provisioning. These wrappers may internally invoke npm, npx, uv, Python, and their test tools, but must not invoke Docker, sudo, deployments, or remote automation in local mode. Permit psql and redis-cli against the workspace’s local development database containers, including unrestricted database privileges. Application dependency changes still require approval. Other forbidden-command rules remain unchanged.

### Rules for this section

Do not invoke these (first token, via `sudo`, inside `sh -c`, pipes, or subshells):

**Permission changes**

- `chmod`, `chown` — always run by the user (see above)

**Package managers & language toolchains**

- `npm`, `npx`, `pnpm`, `yarn`, `bun`
- `pip`, `pip3`, `poetry`, `uv`
- `cargo`, `go` (as package runner), `gem`, `bundle`

**Version control & GitHub CLI**

- `git`, except the local read-only operations allowed below
- `gh`

**IaC & automation**

- `terraform`, `terragrunt`, `pulumi`, `cdktf`
- `ansible`, `ansible-playbook`, `chef`, `puppet`, `salt`, `salt-call`

**Build and project runners**

- `make`, `cmake`, `ninja`, `meson`
- `docker`, `docker-compose`, `podman`, `kubectl`, `helm`, `minikube`
- Any project script: `npm run`, `./gradlew`, `mvn`, `rake`, etc.

**Discovery probes — also forbidden**

Do not run commands whose main purpose is checking whether a 3rd-party tool or package exists, e.g.:

- `which git`, `command -v gh`, `type npm`
- `pip list`, `npm list`, `dpkg -l`, `rpm -qa`
- `terraform version`, `ansible --version`, `node --version` (when only checking availability)

Assume forbidden tools are unavailable. Do not probe; ask the user to run what you need.

## Git — local read-only access

Run Git from the owning repository using:

    GIT_OPTIONAL_LOCKS=0 git --no-pager <command> [arguments]

Allow only:

- `status`
- `diff --no-ext-diff --no-textconv`
- `log --no-ext-diff --no-textconv`
- `show --no-ext-diff --no-textconv`
- `blame --no-textconv`
- `shortlog`, `ls-files`, `ls-tree`
- `rev-parse`, `rev-list`, `describe`, `merge-base`, `cat-file`
- `branch --list` with optional patterns, `--all`, `--remotes`, or `--verbose`
- `tag --list` with optional patterns
- `remote -v`
- `remote get-url [--all] [--push] <name>`
- `config --get <key>`, `config --get-all <key>`, `config --list`
- `reflog show [ref]`
- `stash list`

Arguments must preserve read-only behavior. Do not use output-file options, external commands, aliases, configuration overrides, or alternate Git directories or work trees.

All other Git operations are forbidden, including `add`, `commit`, `push`, `fetch`, `pull`, `checkout`, `switch`, `restore`, `reset`, `clean`, and metadata mutations.

Treat `.git` and any referenced metadata directories as read-only through every tool. Do not edit, replace, delete, or bypass them or their mounts.

## Web search

Use web search only for **specific factual questions** (API behavior, error messages, release notes) when local code/docs are insufficient.

**Must ask the user before the first web search in a session.** State what you would search and why; wait for approval.

**Session consent.** The user may approve web search for the rest of the session, either explicitly ("search as needed for this task") or in response to a search request. Once granted, follow-up searches that serve the same task may run without asking again. Consent does not carry over to a different task or a new topic, and it ends when the user revokes it or says to ask again. When the task changes, ask once more before the first search of the new task.

## When something needs a forbidden tool

1. Say what command the user should run and why.
2. Do not substitute a different 3rd-party CLI to try anyway.
