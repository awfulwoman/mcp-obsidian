# mcp-obsidian

This surface serves **personal notes**. Its per-caller tokens (`opencode`,
`claude`, `hermes`, `bubbles`) are the access control; never widen a caller's
scope without Charlie.

- The Obsidian vault behind it is Charlie's **live** vault, and Syncthing
  syncs it to her devices: every write is real and lands everywhere she
  reads her notes. There is no sandbox or dry-run mode.
- Every tool must keep resolving its path inside the vault (`_inside` in
  `mcp_obsidian/tools/obsidian.py`); callers can be steered by text they read.
- All configuration arrives via `MCP_OBSIDIAN_*` environment variables (or
  `.env`). Never hard-code endpoints or tokens in code.
- Split from mcp-knowledge; the Karakeep tools are in mcp-karakeep.

## Commands
```bash
uv sync
uv run pytest
```
