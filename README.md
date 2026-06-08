# AeroSpace Configuration

This repository contains my personal configuration for [AeroSpace](https://github.com/nikitabobko/AeroSpace), an advanced tiling window manager for macOS.

The configuration emphasizes a highly productive, keyboard-driven workflow optimized for multi-monitor setups, utilizing mnemonic workspace assignments and intelligent window routing.

## Features

### General Settings
- **Start at Login:** AeroSpace automatically starts upon logging into the macOS session.
- **Mouse Follows Focus:** The mouse cursor automatically centers on the newly focused window or monitor, eliminating manual mousing.
- **Auto-Unhide:** Automatically unhides macOS hidden apps when focused to maintain a seamless tiling experience.
- **Sketchybar Integration:** Notifies sketchybar on workspace changes to keep the status bar synchronized.

### Layout & Appearance
- **Smart Orientation:** Root containers use `auto` orientation. Wide monitors default to horizontal splits, while tall monitors default to vertical splits.
- **Gaps:** Inner and outer gaps are configured to `10px` for a clean look. The top outer gap dynamically expands to `50px` on the "main" monitor to accommodate menu bars or sketchybar.
- **Accordion Padding:** Set to `300` to clearly distinguish windows in accordion mode.

### Key Bindings
The main modifier key is `alt` (Option).

- **Focus Navigation:** `alt` + `h/j/k/l` (Vim-like directional navigation)
- **Move Windows:** `alt` + `shift` + `h/j/k/l`
- **Resize Windows:** `alt` + `minus` or `equal`
- **Workspace Switching:** `alt` + `[0-9a-z]`
- **Move Window to Workspace:** `alt` + `shift` + `[0-9a-z]`
- **Layout Toggling:**
  - `alt` + `/` (Tiles layout)
  - `alt` + `,` (Accordion layout)
  - `alt` + `shift` + `m` (Fullscreen mode)

A dedicated **Service Mode** (`alt` + `shift` + `;`) handles advanced actions like layout resets (`r`), floating toggles (`f`), volume controls, and restarting/reloading services.

### Application Routing & Workspaces
Applications are automatically routed to specific, mnemonic workspaces based on their `app-id` or name using the `on-window-detected` rules.

Notable mnemonic assignments:
- `a`: Antigravity
- `b`: Bitwarden, Brave Browser, Safari
- `c`: Cursor, Calendar, Chrome, PDFViewer
- `d`: Discord
- `e`: Mail, Messages
- `f`: Firefox, Finder
- `i`: iTerm2, Images (Preview)
- `t`: Terminal
- `v`: VSCode
- `w`: WezTerm
- `z`: Telegram, WhatsApp
- `3`: Zoom
- `7`: Tor Browser
- `8`: Timescribe
- `9`: Super Productivity
- `Floating`: Activity Monitor, Calculator, System Preferences, Apple TV, etc.

### Multi-Monitor Workspace Assignment
Workspaces are strictly assigned to preferred monitors using a robust fallback system (e.g., `[1, 2, 3]`). This ensures workspaces predictably appear on your primary, secondary, or tertiary displays depending on which monitors are currently connected.

- **Monitor 1** primarily hosts: `a`, `c`, `g`, `i`, `k`, `t`, `v`, `w`, `x`, `7` (Main Development tools & Terminals)
- **Monitor 2** primarily hosts: `b`, `f`, `h`, `j`, `n`, `o`, `q`, `s`, `y`, `8` (Browsers, Notes, Media)
- **Monitor 3** primarily hosts: `d`, `e`, `p`, `r`, `u`, `z`, `3`, `9` (Communication, Utilities, PDF/Docs, Productivity)

## Installation

### Standard Installation

1. Install AeroSpace.
2. Backup your existing configuration (if any).
3. Clone the repo and symlink the `aerospace.toml` file to `~/.config/aerospace/aerospace.toml`:
   ```bash
   git clone git@github.com:<your_username>/aerospace_config.git ~/.config/aerospace
   ```
4. Restart AeroSpace, or reload the config dynamically via the Service Mode binding (`alt` + `shift` + `;`, then `esc`).

### Nix / Home Manager Installation

If you are using Nix and Home Manager, you can source this configuration directly from the git repository. Add the following to your Home Manager configuration (e.g., `dotfiles.nix`):

```nix
{
  pkgs,
  ...
}:
{
  home.file = {
    ".config/aerospace" = {
      source = builtins.fetchGit {
        url = "git@github.com:<your_username>/aerospace_config"; # ssh/html url for the repository.

        ref = "main"; # branch name.

        rev = "your_commit_hash"; # commit hash. for your branch.

        shallow = true; # pull it shallow for fast fetching.
      };
    };
  };
}
```

## Testing Changes

Depending on your installation method, the workflow for testing modifications varies:

### Standard or Local Symlink Installation
If your config is placed directly at `~/.config/aerospace/aerospace.toml` or symlinked from a local repository:
1. Make your changes to the `aerospace.toml` file.
2. Reload the configuration dynamically using the Service Mode binding (`alt` + `shift` + `;`, then `esc`).

### Nix / Home Manager Git Installation
If your configuration is sourced directly from the Git repository via Nix:
1. Temporarily disable the `source = builtins.fetchGit { ... }` block in your Home Manager configuration to prevent Nix from overwriting local changes.
2. Clone the repository locally to the config directory:
   ```bash
   git clone git@github.com:<your_username>/aerospace_config.git ~/.config/aerospace
   ```
3. Make your modifications locally and test them by reloading AeroSpace (`alt` + `shift` + `;`, then `esc`).
4. Once verified, commit and push your changes to your Git repository.
5. Re-enable the Git sourcing block in your Home Manager configuration, updating the `rev` value to your new commit hash.
6. Apply your Home Manager configuration to lock in the new version.
