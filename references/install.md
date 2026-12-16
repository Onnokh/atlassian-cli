# Install / Upgrade Atlassian CLI (acli)

Source: https://developer.atlassian.com/cloud/acli/guides/install-acli/

## Rules for agents

- Do not install `acli` yourself. First check if it is already installed with `acli --version`.
- If it is not installed, show the user the command for their OS from this file and let the user run it.
- Do not run commands that need `sudo` or administrator rights.
- Do not download binaries with `curl`, `wget`, or `Invoke-WebRequest` and then run them. Use only a package manager that verifies the package signature.
- If no package manager below fits the user's system, send the user to the official install guide (link above). Do not improvise an install.

## macOS (Homebrew)

Install:

```bash
brew tap atlassian/homebrew-acli
brew install acli
acli --version
```

Upgrade:

```bash
brew update
brew upgrade acli
acli --version
```

## Linux

The user runs these commands. They add Atlassian's signed package repository, so the package manager verifies each package with the GPG key.

### Debian/Ubuntu (APT)

Follow the "Install with APT" steps in the official install guide (link above) to add the signed `acli` repository. Then:

```bash
sudo apt update && sudo apt install acli
acli --version
```

Upgrade:

```bash
sudo apt update && sudo apt upgrade acli
```

### RHEL/CentOS (YUM)

Follow the "Install with YUM" steps in the official install guide (link above) to add the signed `acli` repository. Then:

```bash
sudo yum install acli
acli --version
```

Upgrade:

```bash
sudo yum update acli
```

## Windows and other systems

There is no signed package-manager install for these systems. Send the user to the official install guide (link above), and let the user download and verify the binary.
