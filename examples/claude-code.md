# Connecting Kynvox to Claude Code

1. Open **Kynvox** and go to **Settings -> MCP**.
2. Click **Copy Claude Code Config** (or use the one-click setup inside the app) to generate your local pairing configuration.
3. Verify the connection from your terminal:

```bash
claude mcp list
```

Kynvox listens strictly on loopback and requires the local pairing token generated on your machine. Every risky tool call passes through Kynvox's approval gate before executing.

Need beta access? Visit [kynvox.in](https://kynvox.in) or email `hello@kynvox.in`.
