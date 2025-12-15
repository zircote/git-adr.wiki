# git-adr

**Architecture Decision Records (ADR) management for git repositories using git notes.**

[![CI](https://github.com/zircote/git-adr/actions/workflows/ci.yml/badge.svg)](https://github.com/zircote/git-adr/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What is git-adr?

`git-adr` is a command-line tool that integrates Architecture Decision Record management directly into your git workflow. Unlike file-based ADR tools, `git-adr` stores ADRs in **git notes**, making them:

- **Non-intrusive** - No files cluttering your repository
- **Portable** - Travel with your git history
- **Linkable** - Associate decisions with specific commits
- **Searchable** - Full-text search across all decisions
- **Syncable** - Push/pull ADRs like regular git content

---

## Quick Start

```bash
# Install
pip install git-adr

# Initialize in your repository
git adr init

# Create your first ADR
git adr new "Use PostgreSQL for primary database"

# List all ADRs
git adr list

# Sync with remote
git adr sync push
```

See the [[Getting Started]] guide for a complete walkthrough.

---

## Documentation

### User Guides

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, setup, and your first ADR |
| [[Commands Reference]] | Complete reference for all commands |
| [[Configuration Guide]] | All configuration options explained |
| [[ADR Templates]] | Built-in templates and format guide |
| [[Shell Completion]] | Tab completion for bash, zsh, fish |

### Features

| Page | Description |
|------|-------------|
| [[AI Features]] | AI-powered drafting, suggestions, and Q&A |
| [[Wiki Integration]] | Sync ADRs to GitHub/GitLab wikis |

### Reference

| Page | Description |
|------|-------------|
| [[Architecture Decisions]] | This project's own ADRs |
| [[FAQ]] | Frequently asked questions |

---

## Installation Options

### Homebrew (macOS - Recommended)

```bash
brew tap zircote/git-adr
brew install git-adr
```

### pip / uv

```bash
pip install git-adr

# Or with uv
uv tool install git-adr
```

### With Optional Features

```bash
# AI-powered features
pip install "git-adr[ai]"

# Wiki synchronization
pip install "git-adr[wiki]"

# Document export (DOCX)
pip install "git-adr[export]"

# All features
pip install "git-adr[all]"
```

---

## Core Commands

| Command | Description |
|---------|-------------|
| `git adr init` | Initialize ADR tracking |
| `git adr new <title>` | Create a new ADR |
| `git adr list` | List all ADRs |
| `git adr show <id>` | Display an ADR |
| `git adr edit <id>` | Edit an ADR |
| `git adr search <query>` | Search ADRs |
| `git adr sync` | Sync with remote |

See [[Commands Reference]] for the complete list.

---

## How It Works

`git-adr` uses git notes to store ADRs, which provides:

- **No file pollution** - ADRs live in git's notes refs, not in your working tree
- **Full git integration** - Push, pull, merge like regular git content
- **Commit association** - Link decisions to the commits that implement them
- **History preservation** - ADR history is preserved in git

Notes are stored under:
- `refs/notes/adr` - ADR content
- `refs/notes/adr-index` - Search index
- `refs/notes/adr-artifacts` - Binary attachments (diagrams, images)

---

## Why Use ADRs?

Architecture Decision Records capture the **why** behind technical choices:

1. **Onboarding** - New team members understand past decisions
2. **Context** - Decisions include rationale, not just outcomes
3. **Prevention** - Avoid relitigating settled decisions
4. **Evolution** - Track how architecture evolves over time

Learn more in our [[Getting Started#understanding-adrs|ADR primer]] section.

---

## Template Formats

git-adr supports multiple ADR formats:

| Template | Best For |
|----------|----------|
| **MADR** | Most decisions (default) |
| **Nygard** | Quick, simple decisions |
| **Y-Statement** | Rapid documentation |
| **Business** | Stakeholder approval |
| **Planguage** | Performance targets |
| **Alexandrian** | Design patterns |

See [[ADR Templates]] for detailed comparisons.

---

## AI-Powered Features

With the AI extras installed, git-adr can help you:

- **Draft ADRs** - Interactive elicitation guides you through decisions
- **Get suggestions** - AI reviews your ADRs for improvements
- **Summarize** - Generate natural language summaries
- **Answer questions** - Ask about your decisions in plain English

```bash
pip install "git-adr[ai]"
git adr config set adr.ai.provider openai
git adr ai draft "Choose a caching strategy"
```

See [[AI Features]] for setup and usage.

---

## Project Transparency

git-adr uses itself to document its own architectural decisions. See [[Architecture Decisions]] for:

- Why we use subprocess instead of pygit2
- Why ADRs attach to root tree objects
- Why Typer for CLI framework
- And 12 more technical decisions

---

## Support

- [GitHub Issues](https://github.com/zircote/git-adr/issues) - Bug reports and feature requests
- [GitHub Discussions](https://github.com/zircote/git-adr/discussions) - Questions and community help
- [Source Code](https://github.com/zircote/git-adr) - Repository on GitHub
- [[FAQ]] - Frequently asked questions

---

*git-adr is open source under the MIT License.*
