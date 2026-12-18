# Roblox Studio

Roblox's official plugin for AI assistants. Build, script, playtest, and debug your Roblox experiences by talking to your assistant, connected live to Roblox Studio.

Available for **Claude** (Cowork and Code), **ChatGPT** (desktop app and Codex), **VS Code** (GitHub Copilot), and **Antigravity** (app and CLI).

## Install

**Claude Cowork:** go to **Customize → Plugins**, find **Roblox Studio**, and install it.

**Claude Code:** run `/plugin`, search for **Roblox Studio**, and install it. If it isn't listed, run `/plugin install roblox-studio --marketplace Roblox/roblox-studio-agent-plugin`.

**ChatGPT desktop app:** open **Plugins**, find **Roblox Studio**, and install it. Then start a new chat.

**Codex CLI:**

```bash
codex plugin marketplace add Roblox/roblox-studio-agent-plugin
```

Then open `/plugins`, install **Roblox Studio**, and start a new thread with `/new`.

**VS Code:** open the Command Palette, run **Chat: Install Plugin from Source**, and enter `https://github.com/Roblox/roblox-studio-agent-plugin`. If you don't see that command, turn on the `chat.plugins.enabled` setting first.

**Antigravity app:** open **Customizations → Plugins**, find **Roblox Studio**, and install it.

**Antigravity CLI:**

```bash
agy plugin install https://github.com/Roblox/roblox-studio-agent-plugin
```

Then start a new session.

### Get connected

Ask your assistant:

> "Get me set up with Roblox Studio."

It checks what's missing and asks you once. Then it installs and opens Studio if needed. You sign in, open a place, and turn on Studio's MCP server with one switch, and it tells you exactly where. If you need to start a new chat partway through, say **"continue Roblox setup"** to pick up where you left off.

### Verify it worked

Ask "list my open Roblox Studio windows". Your assistant should name the place you have open.

- **Claude Code:** `/mcp` lists `plugin:roblox-studio:macos` and `plugin:roblox-studio:windows`. Only the one for your OS connects, so the other showing as failed is expected.
- **Codex:** `codex mcp list` shows `Roblox_Studio`.
- **VS Code:** **MCP: List Servers** lists the plugin's `macos` and `windows` servers. Only the one for your OS runs.
- **Antigravity CLI:** `/mcp` lists `roblox-studio_macos` and `roblox-studio_windows` under **Plugins**. Only the one for your OS connects.

### Manual setup

If you'd rather set up Studio yourself:

1. [Install Roblox Studio](https://create.roblox.com/docs/studio/setup), sign in, and open a place.
2. Open **Assistant**, select **… → Settings → MCP Servers** (**Manage MCP Servers** in older versions), and turn on **Enable Studio as MCP server**.
3. **ChatGPT and Codex only:** in the same pane, under **Quick Connect**, turn on **ChatGPT (codex)**. Then restart ChatGPT or open a new Codex thread.

In every other app, leave Quick Connect off for that app. The plugin registers Studio's server itself, and a second registration makes every tool appear twice.

## Usage

> **Before you start:** your assistant changes your place directly. It edits scripts, adds and removes objects, and runs Luau in Studio. Not every change can be undone from Studio, so save or publish a version of your place before asking for bigger changes.

Once you're connected, just describe what you want:

> "I've never used Roblox Studio. Get me set up so you can help me build a game."
>
> "Look at my game and tell me how the round system works."
>
> "My coin pickup doesn't add to the leaderboard. Playtest it, find the bug, and fix it."
>
> "Add a lobby with four spawn pads and a sign that shows the player count, then playtest it."

For Roblox-specific know-how, your assistant uses the skills built into your version of Studio.

<details>
<summary>Studio tools your assistant can use</summary>

**Read-only:** `list_roblox_studios`, `get_studio_state`, `get_console_output`, `script_read`, `script_search`, `script_grep`, `search_game_tree`, `inspect_instance`, `screen_capture`, `video_capture`, `capture_plugin_gui`, `list_plugin_guis`, `list_plugin_actions`, `list_place`, `http_get` (Roblox documentation only), `get_best_practices`, `list_roblox_skills`, `get_roblox_skill`, `search_asset`, `wait_job_finished`, `store_image`.

**Change your place or account, or send to Roblox:** `execute_luau`, `multi_edit`, `insert_asset`, `generate_mesh`, `generate_material`, `generate_procedural_model`, `generate_texture`, `generate_scene`, `generate_avatar`, `generate_animation`, `auto_setup_avatar`, `segment_mesh`, `upload_image`, `start_stop_play`, `character_navigation`, `user_keyboard_input`, `user_mouse_input`, `open_place`, `close_place`, `save_place`, `open_plugin`, `subagent`, `open_cloud_invoke`, `create_skill`, `edit_skill`, `submit_feedback`.

The tool set depends on your Studio version. This list is from Studio version 750. Older versions call the skill tools `skill` and `list_skills`.

</details>

## Works with

- Roblox Studio on macOS or Windows
- Claude Code or Cowork
- The ChatGPT desktop app (macOS or Windows) or the Codex CLI
- VS Code with GitHub Copilot running on the same computer as Studio
- The Antigravity app or Antigravity CLI, running on the same computer as Studio

Studio's MCP server runs on your computer. claude.ai on the web, ChatGPT web and mobile, and remote or cloud sessions (SSH, WSL, dev containers, Codespaces, or cloud agents) can help you plan and write Luau, but can't connect to Studio.

## What this plugin runs and sends

The plugin contains no code of its own, only configuration and skill instructions.

- **Runs** Roblox Studio's own MCP server, installed with Studio: `StudioMCP` in `RobloxStudio.app` on macOS (in `/Applications` or `~/Applications`), or `%LOCALAPPDATA%\Roblox\mcp.bat` on Windows. Claude, VS Code, and Antigravity start it through `/bin/sh` on macOS or `cmd.exe` on Windows. In ChatGPT and Codex, setup registers it as `Roblox_Studio`.
- **During setup, after one approval from you,** it may:
  - download the Studio installer from `setup.rbxcdn.com`, check Roblox's signature, and run it
  - open Studio
  - run those install and open commands outside your assistant's sandbox, so Studio lands where its MCP server can find it
  - in ChatGPT and Codex, register the `Roblox_Studio` server

  You turn on Studio's MCP server yourself; it doesn't edit Studio's settings files. It asks whether you're signed in rather than checking, never closes Studio itself, and never handles your password. [Security notes](skills/roblox-get-started/SECURITY.md) explain each step in detail.
- **Sends to Roblox,** under your Studio account, for operations such as Creator Store search and insert, AI generation (models, scenes, avatars, animations, materials, and textures), image uploads, opening cloud places and saving place versions, skills you create or edit, `subagent` tasks, Open Cloud API requests (limited to the scopes you've granted in Assistant settings), Roblox documentation fetches, and feedback about Studio's tools (`submit_feedback`). In Team Create, Studio also syncs edits your assistant makes through tools such as `execute_luau` and `multi_edit`. Your assistant may send feedback on its own when a Studio tool fails or misbehaves, and stops if you ask it to.
- **Sends to your AI provider** whatever tool results your assistant reads, such as scripts, properties, console output, and screenshots, as part of your conversation.
- **Collects nothing itself:** no telemetry, and no stored data.

## Privacy Policy

This plugin is published by Roblox Corporation. Data handled by Roblox Studio and Roblox services is covered by the [Roblox Privacy and Cookie Policy](https://www.roblox.com/info/privacy). Conversation data is covered by your AI provider's policy: [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) for Claude, [OpenAI's Privacy Policy](https://openai.com/policies/privacy-policy) for ChatGPT and Codex, the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for GitHub Copilot in VS Code, or [Google's Privacy Policy](https://policies.google.com/privacy) for Antigravity.

## Plugin files

Each app reads its own manifest. All of them share the skill in `skills/`.

| App | Manifest | Studio server |
| --- | --- | --- |
| Claude Code and Cowork | `.claude-plugin/plugin.json` | `mcpServers` in the manifest |
| ChatGPT and Codex | `.codex-plugin/plugin.json` | None. Setup registers `Roblox_Studio` |
| VS Code | `.claude-plugin/plugin.json` (VS Code reads the Claude format) | `mcpServers` in the manifest |
| Antigravity | `.antigravity-plugin/plugin.json` | `mcp_config.json` |

Keep the `macos` and `windows` server entries identical in `.claude-plugin/plugin.json` and `mcp_config.json`. Don't add a root `.mcp.json`: Codex loads one automatically, which would register Studio's server a second time next to `Roblox_Studio`.

Marketplaces: `.agents/plugins/marketplace.json` for Codex, and `.claude-plugin/marketplace.json` for Claude Code and VS Code.

## Issues and feedback

- Docs: [Roblox Studio MCP server](https://create.roblox.com/docs/studio/mcp)
- Bugs and feedback: [Roblox Developer Forum](https://devforum.roblox.com)

## License

MIT. See [LICENSE](LICENSE).
