# Shell Autocompletion

Source: https://developer.atlassian.com/cloud/acli/guides/enable-shell-autocomplete/

Supported shells: bash, zsh, fish, PowerShell.

## Zsh

Enable compinit (if needed):

```bash
echo "autoload -U compinit; compinit" >> ~/.zshrc
```

Current session:

```bash
source <(acli completion zsh)
```

Persist:

Linux:

```bash
acli completion zsh > "${fpath[1]}/_acli"
```

macOS (Homebrew):

```bash
acli completion zsh > $(brew --prefix)/share/zsh/site-functions/_acli
```

## Bash

Current session:

```bash
source <(acli completion bash)
```

Persist:

Linux:

```bash
acli completion bash > /etc/bash_completion.d/acli
```

macOS (Homebrew):

```bash
acli completion bash > $(brew --prefix)/etc/bash_completion.d/acli
```

## Fish

Current session:

```bash
acli completion fish | source
```

Persist:

```bash
acli completion fish > ~/.config/fish/completions/acli.fish
```

## PowerShell

Current session:

```powershell
acli completion powershell | Out-String | Invoke-Expression
```

Persist: add the same line to your PowerShell profile (`$PROFILE`).
