# dotfiles

Personal dotfiles and machine setup for macOS and Ubuntu-based Linux, including
Linux Mint. The goal is to bring a fresh development machine back to a familiar
working state, while keeping shared preferences and tool selections in one place.

This is also a personal Python learning project. It is intended to stay useful
and understandable for my own machines rather than become a general-purpose
configuration management framework.

## Status

This repository is at the planning stage. The bootstrap, Python application, and
configuration inventory described below have not been implemented yet.

It starts with a fresh history and will gradually replace two existing repositories:

- [lm-dotfiles](https://github.com/nathaniel-mallet/lm-dotfiles)
- [macos-dotfiles](https://github.com/nathaniel-mallet/macos-dotfiles)

The original repositories will remain available as references until the migrated
setup works as intended on both platforms. They can then be retired.

## Planned design

### Bootstrap and Python environment

`install.sh` will be a small bootstrap script that ensures `uv` and a suitable
Python interpreter are available, then launches the setup application.

The main setup logic will live in Python. Dependencies will be declared in
`pyproject.toml` and locked with a committed, uv-generated `uv.lock`.

### Declarative configuration

A separate `setup.toml` will describe the desired tools and configuration files
to deploy, with common selections and platform-specific additions.

TOML will describe **what** should be installed or configured. Python will
implement **how** to do it, including platform detection, installation checks,
downloads, command execution, configuration deployment, and failure reporting.

### Shared preferences, explicit platform support

Configuration will be grouped by tool under `config/`. Shared settings should
have one source of truth, with small platform-specific additions where needed.
This includes shell configuration, Neovim, terminal settings, and other developer
tool preferences as they are migrated.

Installation methods will remain explicit:

- Homebrew formulae and casks on macOS.
- apt packages on supported Ubuntu-based Linux systems.
- Custom installation code when a suitable package is unavailable, such as a
  vendor repository, release archive, standalone package, or vendor installer.

The operating system will determine the installation backend, rather than simply
using whichever package manager happens to be present. Supporting every Linux
distribution is outside the initial scope.

### Repeatable setup

Setup should be safe to rerun on an existing machine. It should skip work that is
already complete, preserve existing configuration through backups when replacing
files, and clearly report failures. Dotfiles will initially be copied into place,
following the existing Linux repository's approach.

Secrets will stay outside the repository. Configuration that requires them should
use environment variables or a secrets manager such as 1Password.

## Migration approach

Build a small working slice first:

1. Bootstrap the Python application through `uv`.
2. Read and validate the TOML inventory.
3. Install a straightforward tool on both platforms.
4. Safely deploy one configuration file.

Then migrate tools and configuration in small groups, adding custom installers
when concrete requirements arise. Validate fresh setup and rerun behavior on both
platforms before retiring the original repositories.
