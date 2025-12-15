Welcome to the git-adr wiki!
# git-adr

  **Architecture Decision Records management for git repositories using git notes.**

  ---

  ## What is git-adr?

  git-adr stores ADRs in **git notes** - keeping your commit history clean while maintaining full version control.

  ## Key Features

  | Feature | Description |
  |---------|-------------|
  | **Non-intrusive Storage** | ADRs in git notes, not cluttering source |
  | **Full Lifecycle** | Create, accept, supersede, deprecate, amend |
  | **Multiple Exports** | Markdown, HTML, JSON, DOCX |
  | **AI-Powered** | OpenAI, Anthropic, Google, Ollama |
  | **Wiki Sync** | GitHub and GitLab wikis |

  ## Quick Start

  ```bash
  brew tap zircote/tap && brew install git-adr
  git adr init
  git adr new "Use PostgreSQL for persistence"

  Documentation

  - [[Architecture-Decision-Records|ADRs]] - Browse all ADRs
  - https://github.com/zircote/git-adr#readme
  - https://github.com/zircote/git-adr/releases

  5. **Click "Save Page"**

  6. **Then run**: `git adr wiki sync`