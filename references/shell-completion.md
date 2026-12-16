# Shell Autocompletion

Source: https://developer.atlassian.com/cloud/acli/guides/enable-shell-autocomplete/

Supported shells: bash, zsh, fish, PowerShell.

## Rules for agents

- Enable completion only for the current shell session.
- Do not write to shell startup files (`~/.zshrc`, `~/.bashrc`, `$PROFILE`, and so on) or to system directories such as `/etc`.
- If the user wants completion in every session, show them the official guide (link above) and let them make the change.

## Current session only

Zsh:

```bash
source <(acli completion zsh)
```

Bash:

```bash
source <(acli completion bash)
```

Fish:

```bash
acli completion fish | source
```

PowerShell:

```powershell
acli completion powershell | Out-String | Invoke-Expression
```
