# kiro-bash-config — Project Instructions

## Purpose
Bash shell configuration for Kiro. Ships `/etc/skel/.bashrc-latest` (promoted to
`/etc/skel/.bashrc` on install) so every new user inherits the Kiro bash setup.

## Two-tier model (since 2026.12.28, same idea as kiro-fish-config)
- **Payload** (package-owned, overwritten on upgrade): `usr/share/kiro/bash/kiro-config.bash` holds all aliases,
  functions and settings. New aliases and fixes go **here**, never in the stub: only the payload reaches existing users.
- **Stub** (user-owned, never touched by upgrades): `etc/skel/.bashrc-latest` loads the payload, then `~/.bashrc-personal`.
- The stub keeps the `# reporting tools` line as its last line: ATT and Fastfetch Tweak Tool write below it in `~/.bashrc`.
- The stub has its own interactive check: a `return` in the payload only leaves the payload.

## Heritage
Split out of `kiro-shells` on 2026.06.26. `kiro-shells` is now a meta-package that
depends on this package plus `kiro-zsh-config` and `kiro-fish-config`.

## Standards
- Scripts follow the standard bash template (see global CLAUDE.md): `set -euo pipefail`,
  color/logging/error-trap boilerplate.

## Do-not-revert notes
- The ISO build also bakes `.bashrc-latest` straight into `airootfs/etc/skel/.bashrc`
  (independent of this package) by reading `~/KIRO/kiro-bash-config/etc/skel/.bashrc-latest`
  and the raw GitHub URL `kirodubes/kiro-bash-config`. Keep the path/filename stable or
  update `kiro-iso` `up.sh` + `build-the-iso.sh` in lockstep.
