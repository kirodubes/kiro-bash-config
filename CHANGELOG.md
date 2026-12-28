# Changelog

## 2026.12.28

### `unlock` looks before it removes the lock

- **What Changed:** `unlock` runs `kiro-unlock` (kiro-system-files) when it is there: it refuses while an update is still running. Without that command it
  works as before.
- **Files Modified:** `etc/skel/.bashrc-latest`

## 2026.06.26

### What Changed
- Initial package. Split out of `kiro-shells`: ships the bash configuration
  (`/etc/skel/.bashrc-latest`) as its own independently versioned package. `kiro-shells`
  is now a meta-package depending on `kiro-bash-config`, `kiro-zsh-config` and
  `kiro-fish-config`.

### Technical Details
- `package()` installs `etc/skel/.bashrc-latest`; `readme.install` copies it to
  `/etc/skel/.bashrc` on install/upgrade (carried over from `kiro-shells`).
- `depends=('bash')`.

### Files Modified
- `etc/skel/.bashrc-latest` (moved from `kiro-shells`)
