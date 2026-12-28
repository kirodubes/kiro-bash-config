<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-bash-config

Bash shell configuration for the Kiro Arch Linux distro.

## What it ships

- `/usr/share/kiro/bash/kiro-config.bash` — the Kiro bash configuration (exports, prompt,
  aliases, history settings). Every package update refreshes it.
- `/etc/skel/.bashrc-latest` — a small `.bashrc` that loads the file above and then your own
  `~/.bashrc-personal`. On install it is copied to `/etc/skel/.bashrc` so every new user
  inherits it.

## Existing accounts: copy the new file once

A `~/.bashrc` from before 2026.12.28 holds the whole configuration and does not follow
updates. Move your own lines to `~/.bashrc-personal`, then:

```bash
cp ~/.bashrc ~/.bashrc-old && cp /etc/skel/.bashrc ~/.bashrc
```

From then on, new aliases and fixes arrive with every update.

## Install

```bash
sudo pacman -S kiro-bash-config
```

Pulled in automatically by the `kiro-shells` meta-package alongside
`kiro-zsh-config` and `kiro-fish-config`.

> DO NOT JUST RUN THIS. EXAMINE AND JUDGE. RUN AT YOUR OWN RISK.

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->
