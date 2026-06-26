<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-bash-config

Bash shell configuration for the Kiro Arch Linux distro.

## What it ships

- `/etc/skel/.bashrc-latest` — the Kiro bash configuration (exports, prompt, aliases,
  history settings). On install it is copied to `/etc/skel/.bashrc` so every new user
  inherits it.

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
