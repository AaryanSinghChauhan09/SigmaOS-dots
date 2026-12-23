# SigmaOS dots

Shared user dotfiles and shell configs for SigmaOS: starship, tmux, git,
mise, shared bash/zsh shell config, fish config, zsh templates, and helper
scripts. This repository consolidates the former `SigmaOS-fish` and
`SigmaOS-zsh` split repos.

## Layout

- `config/` — copied to `~/.config/` by `install.sh`
  - `shell/` — shared bash/zsh aliases, functions, envs, init, zoptions, completions
  - `fish/` — fish `conf.d`, `functions`, `completions`, `templates`
  - `zsh/` — zsh templates
  - `starship.toml`, `tmux/`, `git/`, `mise/`, `btop/`, `nvim/`, `opencode/`
- `bin/` — helper scripts installed to `~/.local/bin/`

## Install

```bash
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-dots.git
cd SigmaOS-dots
./install.sh
```

## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-dots) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer

## Depends on

- [SigmaOS-system](https://github.com/AaryanSinghChauhan09/SigmaOS-system) — Base system orchestration, process supervision, and resource management
