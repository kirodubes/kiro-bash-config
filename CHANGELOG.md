# Changelog

## 2026.12.28

### Aliases and fixes now arrive with a normal update

- **What Changed:** the configuration moved from the user's copy to `/usr/share/kiro/bash/kiro-config.bash`, which every update refreshes.
  `~/.bashrc` is now a small file that loads it, the way fish already worked. Existing users copy the new file once
  (`cp ~/.bashrc ~/.bashrc-old && cp /etc/skel/.bashrc ~/.bashrc`); before this, a fix like the new `unlock` only reached new users.
- **Technical Details:** aliases moved word for word; an interactive shell with the old file and one with the new pair give identical aliases,
  functions, options and environment. `~/.bashrc-personal` still loads last. The `# reporting tools` line stays in the user's file for ATT and
  Fastfetch Tweak Tool. The name `.bashrc-latest` is unchanged, the ISO builds read it.
- **Files Modified:** `etc/skel/.bashrc-latest`, `usr/share/kiro/bash/kiro-config.bash` (new), `README.md`, `CLAUDE.md`; PKGBUILD and install message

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
