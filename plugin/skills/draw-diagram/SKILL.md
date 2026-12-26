---
name: draw-diagram
description: Draw an architecture, system design, flowchart or data-flow diagram in CanvasKeep from a description or from the current codebase, using the CanvasKeep MCP tools. Use when the user asks to draw, diagram, sketch or visualize a system, service, flow or repo.
---

# Draw a diagram in CanvasKeep

Use the `canvaskeep` MCP tools. Never compute x/y positions yourself: `generate_diagram` lays the graph out.

## Steps

1. **Work out the graph first.** From the user's request (or by reading the repo: entry points, services, data stores, queues, external APIs), list:
   - nodes: every distinct component, actor, service or data store, with a short label (under 30 characters)
   - edges: every meaningful call, data flow or dependency, labeled with how they talk (`REST`, `SQL`, `publishes`, `WebSocket`)
   Keep it readable: around 5 to 20 nodes. Split a bigger system into several diagrams.
2. **Pick where it goes.** `list_workspaces`, then `list_folders` in the chosen workspace. Reuse a fitting folder or `create_folder` (for example "Architecture"). Ask the user only if there is no obvious choice.
3. **Create the diagram.** `create_diagram` with a clear title, such as "Checkout service: request flow".
4. **Draw it.** `generate_diagram` with the nodes and edges. Use `direction: "horizontal"` for pipelines and request flows, `"vertical"` for layered architectures, `"auto"` when unsure.
5. **Report back.** Give the user the `diagram_url` and a two-line summary of what the diagram shows.

## Editing an existing diagram

- To add to a diagram, call `generate_diagram` with `mode: "append"`.
- To restyle or move elements, read it with `get_diagram_scene`, change the elements, and write it back with `save_diagram_scene`.
- Diagrams the user drew in the browser are end-to-end encrypted, so these tools can't read or change them. If a tool says a diagram is encrypted, tell the user to edit it in the CanvasKeep editor, or draw a new version here.

## Good to know

- Diagrams created through these tools are stored unencrypted on CanvasKeep. Diagrams drawn in the browser editor are encrypted on the user's device.
- If the tools aren't available yet, the user needs to sign in: in Claude Code, run `/mcp`, pick canvaskeep and choose Authenticate.
- The user can open any diagram in the browser to edit it by hand, save named versions and restore them later.
