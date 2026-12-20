# Connecting Kynvox to Cursor

1. Open **Kynvox** and go to **Settings -> MCP**.
2. Click **Copy Cursor Config** to copy your machine's loopback MCP configuration and pairing token.
3. Paste it into `.cursor/mcp.json` (project scope) or `~/.cursor/mcp.json` (global scope) and reload Cursor MCP servers.

Every external agent tool call passes through Kynvox's single approval gate, with time-limited work claims preventing parallel agents from overwriting each other's edits.

Need beta access? Visit [kynvox.in](https://kynvox.in) or email `hello@kynvox.in`.
