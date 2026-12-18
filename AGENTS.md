# AGENTS.md — Herdr TUI Setup Instructions

When asked to set up or reproduce the Herdr TUI environment on this machine, execute the following steps in order. Do not ask for confirmation on routine file/config steps unless a destructive conflict is detected.

## Preconditions

1. Verify `herdr`, `python3`, `nvim` (Neovim >= 0.9), `git`, and `jq` are available in `PATH`:
   ```bash
   command -v herdr && command -v python3 && command -v nvim && command -v git && command -v jq
   ```
   If `herdr` is missing, stop and inform the user. If `nvim`, `git`, or `jq` is missing, install it before proceeding.
2. Resolve the target user's home directory dynamically (`HOME_DIR="$HOME"`). Never hardcode `/home/dev` in paths or JSON files.
3. Ensure `~/.local/bin` exists and is in `PATH` (`mkdir -p "$HOME/.local/bin"`).

---

## Step 1: Write `~/.config/herdr/config.toml`

If `~/.config/herdr/config.toml` already exists, back it up first (`cp ~/.config/herdr/config.toml ~/.config/herdr/config.toml.bak`), then write `~/.config/herdr/config.toml` with the exact contents below:

```toml
onboarding = false

[ui]
status_indicators = "symbols"
window_title = ""

[theme]
name = "gruvbox"
auto_switch = false

[ui.toast]
delivery = "herdr"
delay_seconds = 1

[ui.toast.herdr]
position = "bottom-right"

[ui.sidebar.agents]
rows = [
  ["state_icon", "agent", "state_text"],
  ["workspace", "tab"],
]
```

---

## Step 2: Install the `local.workspace-layout` Plugin

Create the plugin directories:
```bash
mkdir -p "$HOME/.config/herdr/local-plugins/workspace-layout"
mkdir -p "$HOME/.config/herdr/plugins/config/local.workspace-layout"
```

### 2.1 Write `~/.config/herdr/local-plugins/workspace-layout/herdr-plugin.toml`
```toml
id = "local.workspace-layout"
name = "Workspace Layout"
version = "0.1.0"
min_herdr_version = "0.9.0"
description = "Creates agents (builder, reviewer, diff), dev, ops, and logs tabs on every new workspace"
platforms = ["linux", "macos", "windows"]

[[events]]
on = "workspace.created"
command = ["python3", "on_workspace_created.py"]
```

### 2.2 Write `~/.config/herdr/local-plugins/workspace-layout/on_workspace_created.py`
Write the script below and mark it executable (`chmod +x "$HOME/.config/herdr/local-plugins/workspace-layout/on_workspace_created.py"`):

```python
#!/usr/bin/env python3
"""Initialize every new Herdr workspace with agents (builder, reviewer, diff), dev, ops, and logs tabs."""

import json
import os
import subprocess
import sys


def run_herdr(herdr_bin: str, args: list[str]) -> dict:
    proc = subprocess.run(
        [herdr_bin, *args],
        check=True,
        capture_output=True,
        text=True,
    )
    return json.loads(proc.stdout) if proc.stdout.strip() else {}


def extract_workspace_id(payload: dict) -> str | None:
    if isinstance(payload.get("workspace_id"), str):
        return payload["workspace_id"]
    ws = payload.get("workspace")
    if isinstance(ws, dict) and isinstance(ws.get("workspace_id"), str):
        return ws["workspace_id"]
    data = payload.get("data")
    if isinstance(data, dict):
        return extract_workspace_id(data)
    return None


def main() -> int:
    raw_event = os.environ.get("HERDR_PLUGIN_EVENT_JSON", "").strip()
    if not raw_event:
        print("missing HERDR_PLUGIN_EVENT_JSON", file=sys.stderr)
        return 1

    payload = json.loads(raw_event)
    workspace_id = extract_workspace_id(payload)
    if not workspace_id:
        print(f"could not find workspace_id in event: {raw_event}", file=sys.stderr)
        return 1

    herdr_bin = os.environ.get("HERDR_BIN_PATH") or "herdr"

    tabs_resp = run_herdr(herdr_bin, ["tab", "list", "--workspace", workspace_id])
    tabs = tabs_resp.get("result", {}).get("tabs", [])
    if len(tabs) != 1:
        # Avoid modifying workspaces that already have custom tabs
        return 0

    first_tab = tabs[0]
    first_tab_id = first_tab["tab_id"]

    panes_resp = run_herdr(herdr_bin, ["pane", "list", "--workspace", workspace_id])
    all_panes = panes_resp.get("result", {}).get("panes", [])
    panes = [p for p in all_panes if p.get("tab_id") == first_tab_id]
    if not panes:
        return 0

    root_pane = panes[0]
    root_pane_id = root_pane["pane_id"]
    cwd = root_pane.get("cwd") or os.path.expanduser("~")

    run_herdr(herdr_bin, ["tab", "rename", first_tab_id, "agents"])
    run_herdr(herdr_bin, ["pane", "rename", root_pane_id, "builder"])

    if len(panes) == 1:
        split_resp = run_herdr(
            herdr_bin,
            ["pane", "split", root_pane_id, "--direction", "right", "--cwd", cwd, "--no-focus"],
        )
        reviewer_pane_id = split_resp.get("result", {}).get("pane", {}).get("pane_id")
        if reviewer_pane_id:
            run_herdr(herdr_bin, ["pane", "rename", reviewer_pane_id, "reviewer"])
            diff_resp = run_herdr(
                herdr_bin,
                [
                    "pane",
                    "split",
                    reviewer_pane_id,
                    "--direction",
                    "down",
                    "--ratio",
                    "0.5",
                    "--cwd",
                    cwd,
                    "--no-focus",
                ],
            )
            diff_pane_id = diff_resp.get("result", {}).get("pane", {}).get("pane_id")
            if diff_pane_id:
                run_herdr(herdr_bin, ["pane", "rename", diff_pane_id, "diff"])

    for label in ("dev", "ops", "logs"):
        run_herdr(
            herdr_bin,
            ["tab", "create", "--workspace", workspace_id, "--cwd", cwd, "--label", label, "--no-focus"],
        )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.3 Register the plugin in `~/.config/herdr/plugins.json`
Ensure `~/.config/herdr/plugins.json` contains an enabled entry for `local.workspace-layout` using the resolved `$HOME` for `manifest_path` and `plugin_root` (preserve any existing unrelated plugin entries if the file already exists):

```json
[
  {
    "plugin_id": "local.workspace-layout",
    "name": "Workspace Layout",
    "version": "0.1.0",
    "min_herdr_version": "0.9.0",
    "description": "Creates agents (builder, reviewer, diff), dev, ops, and logs tabs on every new workspace",
    "manifest_path": "<HOME>/.config/herdr/local-plugins/workspace-layout/herdr-plugin.toml",
    "plugin_root": "<HOME>/.config/herdr/local-plugins/workspace-layout",
    "enabled": true,
    "platforms": [
      "linux",
      "macos",
      "windows"
    ],
    "events": [
      {
        "on": "workspace.created",
        "command": [
          "python3",
          "on_workspace_created.py"
        ]
      }
    ],
    "source": {
      "kind": "local"
    }
  }
]
```

---

## Step 3: Install Agent Integrations

Run the following commands (skip or report any that fail if a given CLI is not applicable):

```bash
herdr integration install claude
herdr integration install codex
herdr integration install copilot
herdr integration install cursor
herdr integration install antigravity-cli
herdr integration install grok
```

---

## Step 4: Configure Neovim (`~/.config/nvim/init.lua`)

Configure `nvim` with a left-hand file tree of the codebase (`nvim-tree.lua`) that automatically opens/previews each file on the right as you move through the tree (and opens it for editing on `<CR>`).

1. Create the config directory and back up any existing `init.lua`:
   ```bash
   mkdir -p "$HOME/.config/nvim"
   [ -f "$HOME/.config/nvim/init.lua" ] && cp "$HOME/.config/nvim/init.lua" "$HOME/.config/nvim/init.lua.bak"
   ```
2. Write `~/.config/nvim/init.lua`:
   ```lua
   -- Leader keys (must be set before lazy.nvim)
   vim.g.mapleader = " "
   vim.g.maplocalleader = " "

   -- Disable netrw in favor of nvim-tree
   vim.g.loaded_netrw = 1
   vim.g.loaded_netrwPlugin = 1

   vim.opt.termguicolors = true
   vim.opt.number = true
   vim.opt.signcolumn = "yes"
   vim.opt.clipboard = "unnamedplus"
   vim.opt.autoread = true

   -- Auto-reload files changed externally (e.g., by agents)
   vim.api.nvim_create_autocmd({ "FocusGained", "BufEnter", "CursorHold" }, {
     callback = function()
       if vim.fn.mode() ~= "c" then
         vim.cmd("checktime")
       end
     end,
   })

   -- Window navigation between tree and editor splits
   vim.keymap.set("n", "<C-h>", "<C-w>h", { desc = "Move to left window" })
   vim.keymap.set("n", "<C-j>", "<C-w>j", { desc = "Move to lower window" })
   vim.keymap.set("n", "<C-k>", "<C-w>k", { desc = "Move to upper window" })
   vim.keymap.set("n", "<C-l>", "<C-w>l", { desc = "Move to right window" })

   -- Bootstrap lazy.nvim
   local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
   if not vim.uv.fs_stat(lazypath) then
     vim.fn.system({
       "git",
       "clone",
       "--filter=blob:none",
       "https://github.com/folke/lazy.nvim.git",
       "--branch=stable",
       lazypath,
     })
   end
   vim.opt.rtp:prepend(lazypath)

   require("lazy").setup({
     {
       "ellisonleao/gruvbox.nvim",
       priority = 1000,
       config = function()
         vim.o.background = "dark"
         vim.cmd.colorscheme("gruvbox")
       end,
     },
     {
       "nvim-tree/nvim-tree.lua",
       dependencies = { "nvim-tree/nvim-web-devicons" },
       config = function()
         require("nvim-tree").setup({
           view = {
             width = 35,
           },
           filters = {
             dotfiles = false,
           },
           git = {
             enable = true,
           },
           actions = {
             open_file = {
               quit_on_open = false,
             },
           },
         })

         vim.keymap.set("n", "<leader>e", "<cmd>NvimTreeToggle<CR>", { desc = "Toggle file tree" })

         local api = require("nvim-tree.api")
         local last_previewed = nil
         local preview_timer = vim.uv.new_timer()

         -- Open nvim-tree on the left at startup, keeping the right window for file contents
         vim.api.nvim_create_autocmd("VimEnter", {
           callback = function()
             api.tree.open()
           end,
         })

         -- Automatically preview file contents on the right as cursor moves in the tree
         vim.api.nvim_create_autocmd("CursorMoved", {
           callback = function(ev)
             if vim.bo[ev.buf].filetype ~= "NvimTree" then
               return
             end
             preview_timer:stop()
             preview_timer:start(50, 0, vim.schedule_wrap(function()
               if not vim.api.nvim_buf_is_valid(ev.buf) or vim.api.nvim_get_current_buf() ~= ev.buf then
                 return
               end
               local node = api.tree.get_node_under_cursor()
               if node and node.type == "file" and node.absolute_path ~= last_previewed then
                 last_previewed = node.absolute_path
                 api.node.open.preview()
               end
             end))
           end,
         })
       end,
     },
     {
       "ibhagwan/fzf-lua",
       dependencies = { "nvim-tree/nvim-web-devicons" },
       config = function()
         local fzf = require("fzf-lua")
         fzf.setup({})
         vim.keymap.set("n", "<leader>ff", fzf.files, { desc = "Find files" })
         vim.keymap.set("n", "<leader>fg", fzf.live_grep, { desc = "Live grep" })
         vim.keymap.set("n", "<leader>fb", fzf.buffers, { desc = "Buffers" })
         vim.keymap.set("n", "<leader>fh", fzf.helptags, { desc = "Help tags" })
       end,
     },
     {
       "lewis6991/gitsigns.nvim",
       config = function()
         require("gitsigns").setup()
       end,
     },
   })
   ```
3. Pre-install the Neovim plugins headlessly so `nvim` opens immediately when launched:
   ```bash
   nvim --headless "+Lazy! sync" +qa
   ```

---

## Step 5: Install and Configure `git-delta` and `lazygit`

1. **Install `delta`**: If `delta` is not already in `PATH` (`command -v delta`), install the latest `git-delta` release binary for the target architecture into `~/.local/bin/delta` (for example, via package manager or from `https://github.com/dandavison/delta/releases/latest` with `chmod +x`).
2. **Configure global `git` (`~/.gitconfig`)** to use `delta`:
   ```bash
   git config --global core.pager delta
   git config --global interactive.diffFilter "delta --color-only"
   git config --global delta.navigate true
   git config --global delta.dark true
   git config --global delta.line-numbers true
   git config --global delta.syntax-theme gruvbox-dark
   git config --global merge.conflictStyle diff3
   git config --global diff.colorMoved default
   ```
3. **Install `lazygit`**: If `lazygit` is not already in `PATH` (`command -v lazygit`), install the latest release from `https://github.com/jesseduffield/lazygit/releases/latest` into `~/.local/bin/lazygit` (`chmod +x`).
4. **Configure `~/.config/lazygit/config.yml`** so `lazygit` renders diffs with `delta` (`gruvbox-dark`):
   ```bash
   mkdir -p "$HOME/.config/lazygit"
   ```
   ```yaml
   git:
     diffRenderers:
       - colorArg: always
         command: delta --dark --paging=never --line-numbers --syntax-theme=gruvbox-dark
   ```

---

## Step 6: Install Terminal Essentials (Nerd Font, Clipboard, Search, GitHub CLI, `bat`, `eza`)

1. **Nerd Font** (required for `nvim-web-devicons` and Herdr `status_indicators = "symbols"`):
   - Download `JetBrainsMono` Nerd Font (or `FiraCode` Nerd Font) from `https://github.com/ryanoasis/nerd-fonts/releases/latest` and install `.ttf` files into `~/.local/share/fonts/JetBrainsMono` (run `fc-cache -fv` if available).
   - **Important**: On WSL2 or macOS, also ensure the host terminal emulator (Windows Terminal, WezTerm, Alacritty, Kitty, iTerm2) is configured to use `JetBrainsMono Nerd Font` (or `FiraCode Nerd Font`).
2. **System Clipboard Support** (required for Neovim `unnamedplus` clipboard):
   - **WSL2**: Install `win32yank.exe` from `https://github.com/equalsraf/win32yank/releases/latest` (`win32yank-x64.zip`) into `~/.local/bin/win32yank.exe` (`chmod +x`).
   - **X11 Linux**: Install `xclip` or `xsel`.
   - **Wayland Linux**: Install `wl-clipboard` (`wl-copy` / `wl-paste`).
3. **Core CLI Productivity Tools** (install into `~/.local/bin` from GitHub releases or via package manager):
   - `rg` (`ripgrep`): `BurntSushi/ripgrep`
   - `fd`: `sharkdp/fd` (if installed via `apt` as `fd-find`, symlink `ln -sf "$(command -v fdfind)" "$HOME/.local/bin/fd"`)
   - `fzf`: `junegunn/fzf` (prefer modern release >= 0.48 so `fzf --bash` / `fzf --zsh` works)
   - `gh`: `cli/cli` (GitHub CLI)
4. **Optional Modern Replacements & TUI Utilities (`bat`, `eza`, `glow`, `btop`)**:
   - `bat`: `sharkdp/bat` (if installed via `apt` as `batcat`, symlink `ln -sf "$(command -v batcat)" "$HOME/.local/bin/bat"`). Configure `~/.config/bat/config` with `--theme="gruvbox-dark"`.
   - `eza`: `eza-community/eza`.
   - `glow`: `charmbracelet/glow` (terminal Markdown viewer for `README.md`, `AGENTS.md`, and agent reports).
   - `btop`: `aristocratos/btop` (resource monitor TUI, well suited for the `ops` pane).
5. **Shell Integration (`~/.bashrc` or `~/.zshrc`)**:
   Append idempotent shell configuration (guard with a marker comment like `# >>> herdr-tui-essentials >>>`):
   ```bash
   # >>> herdr-tui-essentials >>>
   export BAT_THEME="gruvbox-dark"
   if command -v fd >/dev/null 2>&1; then
     export FZF_DEFAULT_COMMAND='fd --type f --hidden --follow --exclude .git'
     export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"
   fi
   if command -v fzf >/dev/null 2>&1; then
     eval "$(fzf --bash)"
   fi
   if command -v eza >/dev/null 2>&1; then
     alias ls='eza --icons --git'
     alias ll='eza -la --icons --git'
     alias lt='eza --tree --level=2 --icons'
   fi
   if command -v bat >/dev/null 2>&1; then
     alias cat='bat --paging=never'
   fi
   # <<< herdr-tui-essentials <<<
   ```
   (For `zsh`, use `source <(fzf --zsh)` instead of `eval "$(fzf --bash)"`.)

---

## Step 7: Reload and Verify

1. If a Herdr server is running, reload configuration:
   ```bash
   herdr server reload-config
   ```
   Verify `"status": "applied"` and `"diagnostics": []`.
2. Verify integrations:
   ```bash
   herdr integration status
   ```
   Confirm `claude`, `codex`, `copilot`, `cursor`, `antigravity-cli`, and `grok` report `current`.
3. Verify installed tools:
   ```bash
   nvim --version && delta --version && lazygit --version && jq --version && rg --version && fd --version && fzf --version && gh --version && bat --version && eza --version && glow --version && btop --version
   ```
   Also verify clipboard tool (`win32yank.exe --version` on WSL2, or `xclip`/`xsel`/`wl-copy`) and Nerd Font files in `~/.local/share/fonts/JetBrainsMono`.
4. Optionally test the plugin by creating a temporary workspace (`herdr workspace create`), verifying it has tabs `agents` (with panes `builder`, `reviewer`, and `diff`), `dev`, `ops`, and `logs`, and then closing the temporary workspace.
5. Report the applied files, integration statuses, and verification results to the user.
