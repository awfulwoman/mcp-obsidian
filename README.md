# mcp-obsidian

Standalone MCP server for Charlie's Obsidian vault, split out of [mcp-knowledge](https://github.com/awfulwoman/mcp-knowledge) (which carried the vault and Karakeep together). 8 tools, served as a stateless streamable-HTTP MCP at `/mcp`, gated by per-caller bearer tokens. The Karakeep bookmark tools live in [mcp-karakeep](https://github.com/awfulwoman/mcp-karakeep).

## Tools (8 total)

| Tool | Description |
|---|---|
| `list_notes` | List all notes (.md files) in the vault, optionally filtered to a subfolder. Returns relative paths. |
| `read_note` | Full content of one note, by vault-relative path. |
| `search_notes` | Search notes by content or title. Shells out to `grep`; returns matching paths and the line containing the match. |
| `create_note` | Create a note. Parent directories are created automatically. Fails if the note already exists. |
| `update_note` | Overwrite the content of an existing note. |
| `append_to_note` | Append text to an existing note, creating it if missing. A newline is added before the appended content. |
| `move_note` | Move or rename a note. Both paths are relative to the vault root. |
| `delete_note` | Delete a note permanently. |

Every path is resolved (`..`, absolute paths and symlinks included) and must stay inside the vault.

## Running

```bash
# Install dependencies
uv sync

# HTTP mode (stateless MCP, default) — listens on the configured host/port
uv run mcp-obsidian

# stdio mode (spawned on demand)
uv run mcp-obsidian --transport stdio
```

### Docker

```bash
docker build -t mcp-obsidian .
docker run -d --name mcp-obsidian -p 4208:4208 --env-file .env \
  -e MCP_OBSIDIAN_SERVER__HOST=0.0.0.0 -v /host/vault:/vault mcp-obsidian
```

The image runs as a non-root `app` user (uid 1000) and owns `/var/log/mcp-obsidian` for the usage log. In the container the vault is a **bind-mount at `/vault`**; on the host Syncthing syncs it to Charlie's devices, so every write this server makes is a real write to a live vault, not a sandbox.

## Configuration

All config via environment variables (or `.env`):

| Variable | Description |
|---|---|
| `MCP_OBSIDIAN_VAULT_PATH` | Path of the vault directory (in the container `/vault`). Unset = the tools assert at call time. |
| `MCP_OBSIDIAN_SERVER__HOST` / `__PORT` | HTTP bind address (default `127.0.0.1`) and port (default `4208`). |
| `MCP_OBSIDIAN_SERVER__AUTH_TOKENS` | Comma-separated bearer tokens required on `/mcp`. Each entry is `label:secret` (label names the caller in the usage log); a bare `secret` gets an auto label. Unset = auth disabled (startup warning). |
| `MCP_OBSIDIAN_USAGE_LOG__ENABLED` | Log one JSON line per `/mcp` request (default `true`). |
| `MCP_OBSIDIAN_USAGE_LOG__PATH` | Also append pure JSONL to this rotating file (default empty: stdout only; the deployment sets `/var/log/mcp-obsidian/usage.jsonl`). |
| `MCP_OBSIDIAN_USAGE_LOG__MAX_BYTES` / `__BACKUPS` | Rotation size and kept-file count (defaults 10 MiB, 5). |

## Auth model

Every `/mcp` request must carry `Authorization: Bearer <token>`. Callers are identified per purpose with `label:secret` entries in `MCP_OBSIDIAN_SERVER__AUTH_TOKENS` — one token per agent, each its own field on 1Password's **App - MCP Obsidian** item — and the label, IP, tool and full arguments of every call are logged by the usage middleware, so audit trails name the caller.

## Boundary

The vault is Charlie's live vault, synced to her devices: this surface **writes real data**. It holds only the vault path and its bearer tokens, and exists to keep what can write personal notes small, named and audited.
