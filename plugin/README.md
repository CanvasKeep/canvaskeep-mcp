# CanvasKeep plugin for Claude

Claude draws Excalidraw diagrams (architecture, flows, system designs) straight into your
[CanvasKeep](https://canvaskeep.com) workspace, auto-laid out and saved in folders with
version history.

## Setup

1. Install the plugin in Claude Code:

   ```
   /plugin install canvaskeep --marketplace CanvasKeep/canvaskeep-mcp
   ```

2. In Claude Code, run `/mcp`, pick **canvaskeep** and choose **Authenticate**.
3. Sign in to CanvasKeep (Google or email, free) and click **Allow**.

Then ask: "Draw the architecture of this repo in CanvasKeep."

The plugin connects to the hosted CanvasKeep MCP server at `https://canvaskeep.com/api/mcp`.
You can disconnect it any time under **Apps & API keys** in CanvasKeep.

More: [canvaskeep.com/mcp](https://canvaskeep.com/mcp) ·
[Privacy policy](https://canvaskeep.com/privacy)
