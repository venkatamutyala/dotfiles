# AGENTS.md — venkatamutyala/dotfiles

Personal **Debian/Ubuntu Linux** dotfiles, installed with one command:

```bash
curl setup.venkatamutyala.com | zsh
```

Used mostly over SSH / on remote VMs / in devcontainers. **macOS is intentionally
unsupported** — do not add macOS/Homebrew/pbcopy/iTerm references back.

## Repo map

| Path | Role |
|------|------|
| `index.html` | The installer. A `#!/bin/zsh` script despite the name; served at setup.venkatamutyala.com via GitHub Pages and run with `curl … \| zsh`. Line 1 is `#<plaintext>` so browsers render it as raw text. Prompts for which git tag to install configs from, and pins/verifies all third-party deps. |
| `tmux.conf` → `~/.tmux.conf` | Mouse on + OSC52 clipboard (`set-clipboard on`) + copy-mode bindings. `prefix + ?` shows a curated cheat sheet instead of tmux's default `list-keys` dump. |
| `tmux-cheatsheet.txt` → `~/.tmux-cheatsheet.txt` | Plain-text reference shown by `tmux.conf`'s `prefix + ?` popup. |
| `vimrc` → `~/.vimrc` | vim-plug + plugins, gruvbox colorscheme. |
| `htoprc` → `~/.config/htop/htoprc` | htop layout. |
| `venkatamutyala-functions.zsh` → `~/.oh-my-zsh/custom/` | zsh functions (`vm`, `gha-ls`, `gha-trigger`, `debug-pod`, `dev-start`, `sshpass`, `dotfiles-update`) + line-editor keybindings. Auto-sourced by Oh-My-Zsh. |
| `vm-manage.sh` → `~/.oh-my-zsh/custom/` | KVM/libvirt VM management over SSH (called via the `vm` wrapper). |
| `claude-settings.json` → `~/.claude/settings.json` | Personal Claude Code settings only (model, theme, compact window). Merged into the existing file, never replacing it. Agents, skills, hooks, rules, guardrails and memory sync come from the GlueOps `glueops-internal` plugin, which is installed separately. |
| `tests/` | Docker integration test + local runner. |
| `.github/workflows/ci.yml` | CI: integration test on debian bookworm + trixie, and shellcheck. |
| `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json` | release-please: on push to `main`, opens a release PR from Conventional Commits; merging it creates the `vX.Y.Z` tag the installer offers. |
| `docs/` (`architecture.md`, `testing.md`) | Detailed agent docs, imported by `AGENTS.md`. |
| `CLAUDE.md`, `CNAME`, `LICENSE`, `README.md` | Claude entry (imports `AGENTS.md`), Pages domain, license, human docs. |

## Golden rules (don't break these)

- **Keep `index.html` line 1 = `#<plaintext>`.** It's an inert zsh comment but it
  makes the GitHub-Pages-served page render as raw script instead of mangled HTML.
- **`curl … | zsh` means stdin is the script** — you cannot `read` from the user
  interactively. If you ever need a prompt, read from `/dev/tty`, or take input via
  `zsh -s -- <args>` / env vars.
- **The installer must stay idempotent and back up before overwriting.** Never
  `rm -rf ~/.oh-my-zsh/custom`. Re-running must not duplicate `.zshrc` lines.
- **Linux/Debian only.** No macOS, no system-package installation (the user installs
  `tmux`/`gh`/`jq`/`kubectl`/`nethogs`/`vim` themselves).
- **Configs install from a selected git tag.** Interactive runs prompt via `/dev/tty`;
  don't reintroduce a silent default or require an env var for the human path.
- **Dependencies stay pinned.** OMZ/vim-plug/vim plugins use commit SHAs; zsh plugins
  are tag-cloned but verified against pinned `*_SHA`; Claude Code is version-pinned
  (`CLAUDE_VERSION` in `index.html`).
  Keep any new third-party fetch pinned.
- **Verify every change in Docker before shipping** (see testing doc).

## Decisions

Settled; reviewers shouldn't re-raise these.

- This repo carries no Claude Code agents, skills, hooks, rules or guardrails. They come
  from the GlueOps `glueops-internal` plugin, installed separately with its bootstrap
  one-liner (see that plugin's README). Don't add them back here, and don't name the
  plugin's repository in this public repo.
- The installer installs Claude Code itself (pinned) and merges `claude-settings.json`
  into `~/.claude/settings.json` with `jq`. It merges because the plugin writes its own
  keys into the same file; replacing the file would silently undo the plugin's setup.
  Without `jq`, an existing settings file is left alone.
- `claude` is not wrapped by a shell function here; the plugin's setup adds its own
  alias.
- Accepted edge cases: a network blip fetching `claude-settings.json` reads as "this
  ref has none" and the settings step is skipped; CI `cancel-in-progress` on main.

## Verify your changes

```bash
tests/run-in-docker.sh bookworm   # tmux 3.3a
tests/run-in-docker.sh trixie     # tmux 3.5a
```

Each must end with `ALL CHECKS PASSED`. Pushing also runs CI.

## Detailed docs (imported)

@docs/architecture.md
@docs/testing.md
