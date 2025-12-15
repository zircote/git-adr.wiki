# Shell Completion

git-adr provides shell completion for bash, zsh, fish, and PowerShell. Completion works for both `git-adr` (direct) and `git adr` (git alias).

---

## Quick Setup

### Automatic Installation (Recommended)

```bash
# Bash
git-adr completion bash --install

# Zsh
git-adr completion zsh --install

# Fish
git-adr completion fish --install
```

After installation, restart your shell or source your config file.

---

## Manual Setup

### Bash

Add to your `~/.bashrc`:

```bash
# git-adr completion
eval "$(git-adr completion bash)"
```

Then reload:

```bash
source ~/.bashrc
```

### Zsh

Add to your `~/.zshrc`:

```zsh
# git-adr completion
eval "$(git-adr completion zsh)"
```

Then reload:

```bash
source ~/.zshrc
```

### Fish

Save to completions directory:

```fish
git-adr completion fish > ~/.config/fish/completions/git-adr.fish
```

Or use automatic installation:

```bash
git-adr completion fish --install
```

### PowerShell

Add to your PowerShell profile (`$PROFILE`):

```powershell
git-adr completion powershell | Out-String | Invoke-Expression
```

---

## What Gets Completed

Shell completion provides:

| Type | Examples |
|------|----------|
| **Commands** | `new`, `list`, `show`, `edit`, `search`, `sync` |
| **Options** | `--status`, `--tags`, `--format`, `--template` |
| **ADR IDs** | Auto-completes existing ADR identifiers |
| **Status values** | `proposed`, `accepted`, `deprecated`, `superseded` |
| **Template names** | `madr`, `nygard`, `y-statement`, etc. |

### Example Completions

```bash
# Complete commands
git adr <TAB>
# Shows: new list show edit search sync stats ...

# Complete ADR IDs
git adr show <TAB>
# Shows: 20250115-use-postgresql 00000000-use-adrs ...

# Complete options
git adr list --<TAB>
# Shows: --status --tags --since --format ...

# Complete status values
git adr list --status <TAB>
# Shows: proposed accepted deprecated rejected superseded
```

---

## Git Alias Setup

To use `git adr` instead of `git-adr`:

```bash
git config --global alias.adr '!git-adr'
```

Then you can use both forms:

```bash
git-adr list       # Direct invocation
git adr list       # Git alias (preferred)
```

---

## Homebrew Installation

If you installed via Homebrew, completions are installed automatically:

```bash
brew tap zircote/git-adr
brew install git-adr
```

Homebrew places completion files in the appropriate directories for your shell.

---

## Viewing Completion Scripts

To see the completion script without installing:

```bash
# Show bash completion script
git-adr completion bash

# Show zsh completion script
git-adr completion zsh

# Show fish completion script
git-adr completion fish

# Show PowerShell completion script
git-adr completion powershell
```

---

## Troubleshooting

### Completion Not Working

1. **Verify installation:**
   ```bash
   git-adr completion bash
   # Should output a script, not an error
   ```

2. **Reload shell:**
   ```bash
   # Bash
   source ~/.bashrc

   # Zsh
   source ~/.zshrc

   # Or restart your terminal
   ```

3. **Check fpath (zsh):**
   ```zsh
   echo $fpath
   # Ensure completion directory is listed
   ```

### Git Alias Completion Not Working

If `git adr <TAB>` doesn't complete but `git-adr <TAB>` does:

1. **Verify the alias exists:**
   ```bash
   git config --get alias.adr
   # Should output: !git-adr
   ```

2. **Check git-completion is loaded:**
   Git's completion system needs to be active for aliases to complete.

3. **Try the direct command:**
   ```bash
   git-adr <TAB>
   # Should work even if git adr doesn't
   ```

### Slow Completion

Completion requires invoking `git-adr`, which initializes Python. For faster completion:

1. **Use shell with completion caching:**
   - Fish has built-in caching
   - Zsh with zsh-autocomplete plugin

2. **Pre-generate static completion:**
   ```bash
   git-adr completion bash > ~/.local/share/bash-completion/completions/git-adr
   ```

3. **Use pypy or optimized Python:**
   Faster Python startup improves completion speed.

---

## Advanced Configuration

### Custom Completion Directory

If your shell uses a non-standard completion directory:

```bash
# Bash - custom directory
git-adr completion bash > /path/to/your/completions/git-adr

# Zsh - add to fpath in ~/.zshrc
fpath=(/path/to/your/completions $fpath)
autoload -Uz compinit && compinit
```

### Multiple Shell Support

If you use multiple shells, install completions for each:

```bash
# Install for all shells
git-adr completion bash --install
git-adr completion zsh --install
git-adr completion fish --install
```

---

## Shell-Specific Notes

### Bash

- Requires `bash-completion` package on some systems
- Works with bash 4.0+
- On macOS, may need `brew install bash-completion@2`

### Zsh

- Works with zsh 5.0+
- May need to run `compinit` after installation
- Oh My Zsh users: completions should work automatically

### Fish

- Works with fish 3.0+
- Completions are file-based, placed in `~/.config/fish/completions/`
- Fish creates the directory if needed

### PowerShell

- Works with PowerShell 5.1+ and PowerShell Core (pwsh)
- Add to `$PROFILE` for persistent completion
- May need to set execution policy: `Set-ExecutionPolicy RemoteSigned`

---

## See Also

- [[Getting Started]] - Initial setup
- [[Commands Reference]] - All available commands
- [Typer Completion Documentation](https://typer.tiangolo.com/tutorial/commands/completion/)
