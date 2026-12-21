# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `e595c10`)
- Add SECURITY.md (2026-12-02, `ec79ddc`)
- Add docs directory (2026-12-02, `d2bc4ae`)
- Add .gitignore (2026-12-02, `8a443c5`)
- Add CHANGELOG.md (2026-12-02, `ac85a7d`)
- Add shell CI workflow (2026-11-30, `b289fbd`)
- Add missing component files (2026-11-30, `5f5fefa`)
- Add Wiki documentation link to README (2026-11-24, `d924869`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `0156c19`)
- Add extra tdl aliases (2026-05-01, `4d58e3c`)
- Add the drive functions too (2026-03-16, `5030bc0`)
- Add the worktree functions (2026-03-10, `57dd2e5`)
- Add second-agent option (2026-03-01, `df7c480`)
- Add direct access for windows, like in chrome for tabs (2026-02-16, `cb742c7`)

### Fixed

- Fix the state of bashrc and zshrc to work properly with non-interactive shells (2026-05-06, `11fd9c3`)

### Changed

- Harden CI: least-privilege permissions, concurrency, job timeout (2026-12-07, `2ef148a`)
- Make LazyVim install opt-in via --with-lazyvim (2026-11-26, `67b4e4b`)
- Consolidate fish/zsh shell configs into dots (2026-11-25, `1c0b070`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `862ac4b`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `db81ffe`)
- Update component ID: omadots → sigmaos-dots (2026-11-24, `8892c00`)
- SigmaOS fork branding (2026-11-23, `d595752`)
- Just use gum now (2026-03-24, `7a641ce`)
- Make the entire install non-interactive (2026-03-24, `d5b4425`)
- We don't have the driver selector here (2026-03-16, `57b6d44`)
- Automatic rename on (2026-03-10, `7e2902e`)
- Make it possible to move windows around (2026-03-01, `8ba93f6`)
- Try alt+arrows for window/sessions navigation (2026-02-28, `0018df1`)
- Style (2026-02-26, `b0c41de`)
- Proper quoting (2026-02-26, `d4ee93e`)
