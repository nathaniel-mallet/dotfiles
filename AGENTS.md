# Agent instructions

## Purpose and current state

This is a personal dotfiles and development-machine setup repository for macOS
and Ubuntu-based Linux, including Linux Mint. It is also a Python learning
project. Prefer clear, understandable code over a generic provisioning framework.

The project is currently at the planning stage. Read `README.md` for the agreed
direction, and inspect the repository before assuming any application, command,
or test infrastructure exists.

## Architecture

- Keep `install.sh` as a thin bootstrap: ensure `uv` and the required Python are
  available, then launch the Python application.
- Put setup logic in Python. Use `pyproject.toml` for project metadata and
  dependencies, and commit the uv-generated `uv.lock`. Do not hand-edit the lock
  file.
- Use a separate `setup.toml` for the desired tool inventory and configuration
  deployment declarations.
- Keep procedural installation logic in Python. Do not turn TOML into a language
  for arbitrary shell commands, branching, or installation recipes.
- Group dotfiles by tool under `config/`. Share common configuration and isolate
  platform differences in small, explicit additions.
- Start with ordinary functions and simple dispatch. Add abstractions when real
  duplication or requirements justify them.

## Platform and installation behavior

- Detect the operating system before selecting a backend. Homebrew being present
  on Linux must not silently select the macOS installation path.
- Support macOS and Ubuntu-based Linux first. Do not assume all Linux or Debian
  distributions are supported.
- Use Homebrew formulae/casks on macOS and apt on Linux when suitable packages
  are available. Preserve deliberate exceptions for outdated or unsuitable
  packages.
- Add custom installers as needed for vendor repositories, release archives,
  standalone packages, and vendor install scripts. Keep these behind the same
  tool installation flow without forcing every method into one generic recipe.
- Account for CPU architecture and installation prefixes; do not assume Intel
  macOS, `/usr/local`, or one binary location across platforms.
- Keep bootstrap shell code compatible with macOS's system Bash unless a newer
  shell becomes an explicit prerequisite.

## Implementation conventions

- Use four spaces for Python indentation and follow existing project conventions
  as they emerge.
- Prefer `pathlib` and Python filesystem APIs for file operations.
- Run external commands with argument lists through `subprocess`, normally
  without `shell=True`.
- Run the application as the normal user. Elevate individual operations that
  need privileges rather than running the whole application with sudo.
- Validate configuration before making changes. Unknown tools or invalid values
  should produce actionable errors rather than silent omissions.
- Make installation and configuration deployment safe to rerun. Distinguish
  already-present tools, successful changes, unsupported cases, and failures.
- Preserve failure status through cleanup and report failed operations clearly.
- Initially copy dotfiles into place, skip identical files, and back up existing
  files before replacing them.
- Keep secrets out of versioned files. Read them from environment variables or
  a secrets manager such as 1Password.

## Migration and verification

- The sibling repositories `../lm-dotfiles` and `../macos-dotfiles` are migration
  references. Bring over behavior deliberately rather than copying every old
  convention or assumption.
- Work in small vertical slices: bootstrap, configuration loading, a simple tool,
  and safe dotfile deployment before broadening the inventory.
- Update documentation and migration status when behavior becomes available.
  Keep planned features distinguishable from implemented ones.
- Use checks appropriate to the change. `bash -n install.sh` is useful once the
  bootstrap exists; use Python checks and tests as that infrastructure is added.
- Exercise meaningful failure and rerun behavior. Do not run the full installer
  merely to validate an unrelated edit.
- A Linux check does not establish that macOS behavior works. State what was
  actually verified and what still needs platform validation.
- Keep the original repositories available until the replacement is validated
  on both platforms; their deletion is a separate user decision.
