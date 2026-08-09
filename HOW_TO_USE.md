# How to Use AeroSpace Public Configuration Template

Author: `lalitaalaalitah`  
Website: [https://www.lalitaalaalitah.com](https://www.lalitaalaalitah.com)  
GitHub Profile: [https://github.com/lalitaalaalitah](https://github.com/lalitaalaalitah)  
Version: `1.0.0`

## Overview

This guide explains how to adopt, customize, and deploy this public template configuration for [AeroSpace](https://github.com/nikitabobko/AeroSpace), a tiling window manager for macOS.

---

## Setup Instructions

1. **Clone Repository:**
   ```bash
   git clone https://github.com/lalitaalaalitah/01_aerospace_config_public.git ~/.config/aerospace
   ```

2. **Customize User Settings:**
   Open `~/.config/aerospace/aerospace.toml` and update line 17 with your macOS username:
   ```toml
   after-startup-command = [
       'exec-and-forget /etc/profiles/per-user/<your_username>/bin/sketchybar',
   ]
   ```

3. **Reload aeroSpace Configuration:**
   Press `alt` + `shift` + `;`, then `esc` (or run `aerospace reload-config`).

---

## Key Shortcuts Reference

- **Focus Navigation:** `alt` + `h/j/k/l`
- **Move Window:** `alt` + `shift` + `h/j/k/l`
- **Resize Window:** `alt` + `-` / `=`
- **Switch Workspace:** `alt` + `[0-9a-z]`
- **Move to Workspace:** `alt` + `shift` + `[0-9a-z]`
- **Service Mode:** `alt` + `shift` + `;`
