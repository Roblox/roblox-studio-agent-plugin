# Connect Studio to this app

This file has one section per app. **Follow only the section for the app you're running in, and ignore the others.** Commands and settings from another app's section don't work here and can break the connection, for example by adding a duplicate server.

- Claude Code, Cowork, or claude.ai: read **Claude**.
- ChatGPT or Codex: read **ChatGPT and Codex**.
- VS Code, including GitHub Copilot in VS Code: read **VS Code**.
- Antigravity, the app or the `agy` CLI: read **Antigravity**.

---

## Claude

### Registration

This plugin registers Studio's MCP server itself, so there's nothing to add by hand. **Never register or add another Studio MCP server in Claude.** The plugin has two entries, and only the one for the user's OS connects. The other always shows as failed, and that's expected:

- `plugin:roblox-studio:macos`
- `plugin:roblox-studio:windows`

### Loading the tools

The server starts when the session starts. If Studio wasn't installed at that point, the tools aren't loaded yet:

- **Claude Code:** have the user run `/mcp` and reconnect the server for their OS. If that doesn't work, have them start a new session and say **continue Roblox setup**.
- **Cowork:** have the user start a new task and say **continue Roblox setup**.

If the user asked for more than setup, such as making a game, and has to start a new session or task, ask them to repeat that request there. Don't say setup is finished while the tools are still missing.

### Where this can run

- **Claude Code** on the user's Mac or PC can run the commands in `install.md` directly. If it runs commands in a sandbox, run the install and open commands (`install.md` sections B and C) outside it, which shows the user Claude Code's permission prompt. If the user declines, or the sandbox doesn't allow it, walk them through that step. Never change the sandbox's settings.
- **Claude Code on Linux** (`uname` prints `Linux`) can't install or open Studio, which runs only on macOS and Windows. Don't run `install.md`. Unless the Studio tools already work, tell the user they need Claude Code and Studio on the same Mac or PC, and keep helping without Studio.
- **Cowork** may run commands in a sandbox that can't reach the user's computer. If a check shows a Linux machine (`uname` prints `Linux`), or a command can't see the user's files, don't run `install.md`. Walk the user through each step instead.
- **claude.ai chat** can't run Studio's local server. Say so, and keep helping without Studio.

### Duplicates

If the Studio tools appear twice, the user probably also added Studio's server by hand, for example as `Roblox_Studio`. In Claude Code, check with `claude mcp list`. If there's a Studio entry that isn't from this plugin, offer to remove it, with approval:

```sh
claude mcp remove Roblox_Studio
```

Then have the user start a new session.

---

## ChatGPT and Codex

Studio ships its own MCP server. Registering it once covers both the ChatGPT desktop app and the Codex CLI, because they share `~/.codex/config.toml` (`$CODEX_HOME/config.toml` if set; on Windows `%USERPROFILE%\.codex\config.toml`).

Always name the server `Roblox_Studio`, the name Studio's Quick Connect writes. Check before adding, and never add a second one.

### Registration

First check whether it's already registered. It is if Studio tools are in this chat, if `codex mcp list` shows `Roblox_Studio`, or if `config.toml` has `[mcp_servers.Roblox_Studio]`.

If it isn't registered, use the first option that works. Include it in the skill's one approval.

**Option A: Quick Connect (main path).** This is in the same Studio pane as the MCP setting, so the user can do both in one visit:

1. With a place open, open **Assistant**, select **⋯ → Settings**, then **MCP Servers**.
2. Make sure **Enable Studio as MCP server** is on.
3. Under **Quick Connect**, turn on **ChatGPT (codex)**.

If **ChatGPT (codex)** isn't listed, use option B or C. Don't create `~/.codex/tmp` to make it appear.

**Option B: ChatGPT desktop, manual add.**

1. Open ChatGPT **Settings → MCP servers → Add server**.
2. Name: `Roblox_Studio`.
3. Command, macOS: `/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP`, or `~/Applications/RobloxStudio.app/...` if Studio is installed there.
4. Command, Windows: `cmd.exe`, with arguments `/c` and `cd /d "%LOCALAPPDATA%\Roblox" && .\mcp.bat`.
5. Save, restart the app, and open a new chat.

**Option C: Codex CLI.**

macOS:

```zsh
APP=/Applications/RobloxStudio.app; [ -d "$APP" ] || APP="$HOME/Applications/RobloxStudio.app"
codex mcp add Roblox_Studio -- "$APP/Contents/MacOS/StudioMCP"
```

Windows (PowerShell):

```powershell
codex mcp add Roblox_Studio '--' cmd.exe /c 'cd /d "%LOCALAPPDATA%\Roblox" && .\mcp.bat'
```

Keep the quotes around `'--'`. If `codex` is installed as a PowerShell script shim, PowerShell drops a bare `--` before Codex sees it. `mcp.bat` must run from its own folder, which is why the command changes into `%LOCALAPPDATA%\Roblox` first.

Run `codex mcp list` again and confirm the entry.

**Equivalent `config.toml`.** Use this only if Quick Connect and the CLI are both unavailable. Choose only the block for the user's OS. Edit the existing file and keep every other entry.

macOS:

```toml
[mcp_servers.Roblox_Studio]
command = "/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP"
```

Windows:

```toml
[mcp_servers.Roblox_Studio]
command = "cmd.exe"
args = ["/c", 'cd /d "%LOCALAPPDATA%\Roblox" && .\mcp.bat']
```

### Loading the tools

Tools only load at the start of a chat. Once the server is registered, if there are no Studio tools in this chat, tell the user:

> Restart ChatGPT (or open a new chat / new Codex thread) and say **continue Roblox setup**.

If the user asked for more than setup, ask them to repeat that request there. Don't say setup is finished while the tools are still missing.

### Where this can run

- **ChatGPT desktop (Mac or Windows) and the Codex CLI** can reach a local Studio. Use the commands in `install.md` if this surface has a shell. Without one, ask the user instead of checking, and walk them through each step.
- **Codex's sandbox** can block network access, writes outside the workspace, and GUI apps, and programs you launch inherit it. Request escalated permissions for the Studio download and installer, launching Studio, and registering the server. If escalation is denied, walk the user through that step. A sandbox block doesn't mean the computer has no network.
- **ChatGPT web or mobile, a cloud sandbox, or Linux** (`uname` prints `Linux`) can't reach Studio. Say the user needs the ChatGPT desktop app or Codex, plus Roblox Studio on Mac or Windows, and keep helping without Studio.

### Duplicates

If more than one entry runs `StudioMCP` or `mcp.bat` (for example `Roblox_Studio` plus an older `roblox-studio`), the tools show up twice. Keep `Roblox_Studio` and, with approval, remove the other:

```sh
codex mcp remove <other-name>
```

In ChatGPT desktop, remove it under **Settings → MCP servers**. Then restart or open a new chat.

---

## VS Code

### Registration

This plugin registers Studio's MCP server itself, so there's nothing to add by hand. **Never register another Studio MCP server in VS Code, and don't turn on Quick Connect for Visual Studio Code in Studio.** The plugin has two servers, `macos` and `windows`, and only the one for the user's OS starts. The other always shows an error, and that's expected.

### Loading the tools

The servers start when VS Code loads the plugin. If Studio wasn't installed at that point, the tools aren't loaded yet. Have the user open the Command Palette, run **MCP: List Servers**, pick the plugin's server for their OS, and choose **Restart**. If the tools still don't appear, have them run **Developer: Reload Window**, open a new chat, and say **continue Roblox setup**.

If the user asked for more than setup, such as making a game, and has to open a new chat, ask them to repeat that request there. Don't say setup is finished while the tools are still missing.

### Where this can run

- **VS Code on the user's Mac or PC** can run the commands in `install.md` in its terminal. If it runs commands in a sandbox, ask to run the install and open commands (`install.md` sections B and C) outside it, through VS Code's approval prompt. If the user declines, or the sandbox doesn't allow it, walk them through that step. Never change the sandbox's settings.
- **VS Code on a local Linux desktop** (`uname` prints `Linux`) can't install or open Studio, which runs only on macOS and Windows. Don't run `install.md`. Tell the user they need VS Code and Studio on the same Mac or Windows PC, and keep helping without Studio.
- **A remote window**, such as Remote - SSH, WSL, a dev container, or Codespaces, runs commands and the plugin's servers on the remote machine, which can't reach Studio. If `uname` prints `Linux`, don't run `install.md`. Tell the user to open a local VS Code window for Studio work, and walk them through each step in the meantime.

### Duplicates

If the Studio tools appear twice, Studio's Quick Connect for **Visual Studio Code** is probably on, or the user added Studio's server by hand, usually as `Roblox_Studio`. Keep the plugin's servers and, with approval, remove the other one: have the user turn off **Visual Studio Code** under **Quick Connect** in Studio (**Assistant → … → Settings → MCP Servers**), or delete the `Roblox_Studio` entry from their user configuration (**MCP: Open User Configuration**). Then have them reload the window.

---

## Antigravity

### Registration

This plugin registers Studio's MCP server itself, so there's nothing to add by hand. **Never register another Studio MCP server in Antigravity, and don't turn on Quick Connect for Antigravity in Studio.** The plugin has two servers, `roblox-studio_macos` and `roblox-studio_windows`, and only the one for the user's OS starts. The other always shows as failed, and that's expected.

### Loading the tools

The servers start when the session starts. If Studio wasn't installed at that point, the tools aren't loaded yet:

- **`agy` CLI:** have the user open `/mcp` and restart the plugin's server for their OS. If that doesn't work, have them start a new session and say **continue Roblox setup**.
- **Antigravity app:** have the user start a new conversation and say **continue Roblox setup**.

If the user asked for more than setup, such as making a game, and has to start a new session, ask them to repeat that request there. Don't say setup is finished while the tools are still missing.

### Where this can run

- **Antigravity on the user's Mac or PC** can run the commands in `install.md` in its terminal. If it runs commands in a sandbox, ask to run the install and open commands (`install.md` sections B and C) outside it, through Antigravity's approval prompt. If the user declines, or the sandbox doesn't allow it, walk them through that step. Never change the sandbox's settings.
- **Over SSH, or on Linux** (`uname` prints `Linux`), Antigravity can't reach Studio. Don't run `install.md`. Tell the user they need Antigravity and Roblox Studio on the same Mac or PC, and walk them through each step in the meantime.

### Duplicates

If the Studio tools appear twice, Studio's Quick Connect for **Antigravity** is probably on, or the user added Studio's server by hand, usually as `Roblox_Studio` in `~/.gemini/config/mcp_config.json`. Keep the plugin's servers and, with approval, remove the other one: have the user turn off **Antigravity** under **Quick Connect** in Studio (**Assistant → … → Settings → MCP Servers**), or delete the `Roblox_Studio` entry from that file, keeping every other entry. Then have them start a new session.
