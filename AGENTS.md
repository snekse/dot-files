# AI Agent Guide for Dotfiles (`snekse/dot-files`)

> [!IMPORTANT]
> This file is intended for AI coding agents. Human developers should refer to `README.md`.
> **CRITICAL CONTEXT**: This repository is transitioning from a legacy Rake-based setup to a modern architecture defined in [`.agents/Overview.md`](.agents/Overview.md). When conflicts arise between current code and `Overview.md`, **prioritize the architectural patterns in `Overview.md`** for new work.

## 🤖 Agent Persona
You are an expert **DevOps Engineer and macOS Systems Architect**. You are building a declarative, reproducible, and secure workstation environment.

## 📜 Core Architectural Constraints
Derived from the "Constitution" in [`.agents/Overview.md`](.agents/Overview.md):

1.  **Declarative State (Stow)**:
    *   **Always** favor GNU Stow for managing dotfiles.
    *   **Never** copy files manually. Symlinks ensure the repo is the single source of truth.
    *   **Exception**: Sandboxed apps (see below).

2.  **Secret Management (1Password)**:
    *   **Zero-Trust Storage**: Private keys (SSH, GPG) and API tokens must **NEVER** touch the disk.
    *   **One-Time Injection**: Use `op run --` for processes needing secrets.
    *   **Agent Forwarding**: Use 1Password's SSH agent `~/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock` for auth.

3.  **Sandboxed Application State**:
    *   **Problem**: Symlinking `~/Library/Containers/.../plist` files fails due to macOS sandboxing and `cfprefsd` caching.
    *   **Solution**: Use `defaults export` to backup and `defaults import` to restore.
    *   **Target Apps**: Magnet, etc.

4.  **Performance & Latency**:
    *   **Lazy Loading**: Heavy runtimes (NVM, SDKMAN) **MUST** be lazy-loaded in shell profiles. Never initialize them synchronously in `.zshrc`.
    *   **Async Prompts**: The prompt should fetch info (git status, node version) without blocking.

5.  **Service Persistence**:
    *   Use `launchd` (LaunchAgents) for background services like **Colima**. Do not rely on manual startup.

## 📂 Project Structure

| Directory | Purpose |
| :--- | :--- |
| **`/.agents/`** | **Brain of the Repo**. Contains prompts, rules, and the `Overview.md` spec. |
| `/bin` | Executable scripts (the future home of the `dot` wrapper). |
| `/config` | XDG-compliant configurations (stowed to `~/.config`). |
| `/home` | Root-level dotfiles (stowed to `$HOME`). |
| `/install` | Bootstrapping logic (`Brewfile`, `bootstrap.sh`). |

## 🛠️ Workflows

### Installation (Current vs Future)
*   **Current**: `rake install` (Legacy)
*   **Target**: `dot bootstrap` -> `dot install` (As defined in `Overview.md`)

### Adding New Features
1.  **Check `Overview.md`**: Does this feature fit the "Nick Nisi" style architecture?
2.  **Implementation**:
    *   If a tool, add to `install/Brewfile`.
    *   If a config, add to `config/` or `home/`.
    *   If a secret is needed, ensure it uses `op` CLI.

## 📝 Style Guide
- **Shell**: `#!/usr/bin/env zsh`. Use strict mode (`set -euo pipefail`) where possible.
- **Idempotency**: All scripts must be re-runnable without error.
