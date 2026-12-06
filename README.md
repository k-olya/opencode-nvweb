# opencode-nvweb

An [opencode](https://opencode.ai) **TUI plugin** that shows the live **llama.cpp** status from a running [nvtop-web](https://github.com/k-olya/nvtop-web) server. It renders inline in the prompt footer status area (the `prompt.footer.status` slot), so it only appears while you're in a session.

## What it shows

A colored dot + status, e.g.

- `• gen 29.3 t/s`
- `• prompt 45% · 12.0 t/s`
- `• idle`
- `• stopped`

Dot color follows the state: green = generating, blue = prompting, amber = loading model, muted = idle/off, red = server unreachable (renders `• nvtop-web offline`).

## Requirements

- **opencode 2.x** (TUI) — the plugin is loaded by the TUI runtime. For opencode 1.x, use the legacy `.opencode/plugins/llama-status.tsx` entrypoint and a `tui.json` registration instead.
- A **running nvtop-web server** exposing `GET /api/gpus` that includes a `llama` field (default target here: `http://localhost:8090`).

The server keeps its own collection rate; the plugin polls it independently (default every **500 ms**) to keep UI lag low.

## Install (global)

This plugin installs **globally**, so it shows in every opencode session, in any directory.

1. Clone this repo into your global plugin directory:

   ```sh
   git clone git@github.com:k-olya/opencode-nvweb.git ~/.config/opencode/plugins/opencode-nvweb
   ```

2. Register it in your **global** TUI config at `~/.config/opencode/cli.json`. Create the file if it doesn't exist; if it already has plugins, just add this entry to the existing `plugins` array:

   ```json
   {
     "$schema": "https://opencode.ai/v2/cli.json",
     "plugins": [
       {
         "package": "./plugins/opencode-nvweb",
         "options": { "url": "http://localhost:8090" }
       }
     ]
   }
   ```

   The path is resolved relative to `~/.config/opencode/` and must name the plugin **directory** (OpenCode skips file paths). The `tui.tsx` at the repo root is the TUI entrypoint.

3. **Restart opencode** (or just open a session — the TUI watches `cli.json`). The status line now appears in the prompt footer of every session.

### For contributors

If you develop this repo, skip the clone and symlink your checkout into the global plugin dir instead:

   ```sh
   ln -s /absolute/path/to/your/opencode-nvweb ~/.config/opencode/plugins/opencode-nvweb
   ```

The same `cli.json` entry works. Edits to your checkout are picked up automatically — the TUI watches plugin files and reloads them on save.

## Configuration

| Setting | Where | Default |
| --- | --- | --- |
| Server URL | `url` option in the `cli.json` entry, else `NVWEB_URL` env | `http://localhost:8090` |
| Poll interval (ms) | `INTERVAL_MS` in `tui.tsx` | `500` |
| Placement | slot passed to `context.ui.slot(...)` | `prompt.footer.status` |

URL precedence: the `cli.json` `url` option wins, then `NVWEB_URL`, then the default. The URL can be a full endpoint (must contain `/api/`) or a base URL — the plugin appends `/api/gpus` if it isn't already present.

## Files

- `tui.tsx` — the plugin (opencode 2.x TUI entrypoint; polls the API, renders the slot).
- `.opencode/plugins/llama-status.tsx` — legacy opencode 1.x entrypoint, kept for reference.
- `opencode.json` — project config (schema only; no server plugins).
