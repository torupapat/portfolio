# Running AI coding agents safely

[Back to the overview](../README.md)

- **What:** the setup I work in every day: AI coding agents (Claude Code) on a home Linux server, inside an OS sandbox, handing over code only as pull requests that I check.
- **My role:** I designed and built it with Claude Code, through pull requests like any other project.
- **Outcome:** in daily use for all my projects. About 480 tests in the core tool and about 490 in its desktop front end. A health check runs every 5 minutes.

## Context

I use AI coding agents every day, on all my projects: web and mobile apps, firmware, research, and this setup itself. I wanted them to work fast, without stopping to ask me at every step, but to be unable to damage the machine, read secrets, reach unknown sites, or ship code nobody checked.

## What it solves for me

**"Bypass permissions" speed, without the danger**
- **Problem:** an agent that asks before every step trains me to press "yes" without reading. Turning the questions off removes the safety.
- **Built:** agents run without asking. The OS sandbox and a safety hook stop destructive commands before they run. Only the few risky steps, such as pushing code, stop and ask me.
- **Result:** routine work runs on its own, and nothing leaves the server without my yes.

**Agents forget between sessions, and they guess**
- **Built:** every project has notes: a short state page, current values and an append-only decision log, each fact with a date and a source. The agent answers about past work only from these files; if they do not have it, it says "not found".
- **Result:** a decision from weeks ago comes back with its date and where it came from.

**Work goes on when I am away from my desk**
- **Built:** the sessions run on a home server. I reach them from my PC over SSH and from my phone through the Claude app, with no port open to the internet.
- **Result:** I start a task at the PC and check on it from my phone.

**I would not know if something broke while I was away**
- **Built:** a health check runs every 5 minutes and alerts my phone. A second alarm fires if the check itself stops.

## How it works

<p align="center"><img src="../diagrams/hub-change-flow.svg" alt="The path of a change: the agent works on a branch in the sandbox, a direct push is blocked, I approve the hand-over, a pull request opens, I check it and merge, then it deploys" width="100%"></p>

<p align="center"><img src="../diagrams/hub-architecture.svg" alt="Parts: a home server with the agent sessions inside an OS sandbox, notes and code repos, Gitea, services under a separate user; the PC and phone connect to it; code leaves only as pull requests" width="100%"></p>

- **One home server holds everything:** the agent sessions, the notes and every project's code. The PC and the phone are only windows onto it.
- **Services** (each project's containers and timed jobs) run as a separate user with rootless Podman. The agent controls them only through a command that checks each deploy first.

## Key decisions

**1. The sandbox is the boundary, not the prompt**
- **How:** every command runs inside an OS sandbox (bubblewrap) that fails closed. It can write only to code and scratch folders, and cannot read credentials. The settings and helper commands are owned by root, so the agent cannot change its own rules.
- **Why:** text filters can be talked around; the operating system cannot.

**2. The network is allow-list only**
- **How:** a new host is refused until I add it as admin. Text from web pages, documents and other repos is treated as data, never as instructions.

**3. Code leaves only as a pull request**
- **How:** plain `git push` and the GitHub CLI are blocked, and commits to `main` are denied. One command asks me, pushes the branch and opens the pull request. I check it and merge.

**4. Secrets never enter a session**
- **How:** I edit service secrets as admin. Each deploy is refused if it asks for privileged mode, the host network, devices, added capabilities or mounts outside its own folder. Third-party skills and tools come in only after an audit report and my yes.

## What I learned

These are the known gaps, written down rather than hidden.

**1. Services that share one user are not isolated from each other**
- **Found:** one service could read another's files.
- **Next:** one user per service, and a VM for code I do not trust.

**2. Code that lives only on the home git server has no off-site backup**
- **Found:** notes and important code are on GitHub; the rest is not yet.
- **Next:** an off-site backup for the home git server.

**3. The core tool has no CI yet**
- **Found:** its tests run on the server, not on every pull request.
- **Next:** CI on every pull request, as in the POS project.

## Stack

| Area | Used |
|---|---|
| System | `Ubuntu Server` `systemd` `bubblewrap sandbox` `rootless Podman` `ufw` |
| Languages | `Python` `Rust` `Bash` |
| Tools | `Claude Code` `git` `Gitea` `GitHub` `SSH` `tmux` `ntfy alerts` |

[Back to the overview](../README.md)
