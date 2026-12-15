# Mind Map Repo Instructions

This repo stores Markdown mind-map content and quick-concept pages. Do not add builder code here.

## Canonical References

Before creating or editing any map folder, read the relevant technical guide in `excali-builder` (likely a sibling directory at `../excali-builder` relative to this repo's root):

- Markdown mind maps: `https://github.com/yeqline/excali-builder/blob/master/docs/mind-map-ai-agent-guide.md`
- Builder usage: `https://github.com/yeqline/excali-builder/blob/master/README.md`

Also read `mind-map-manifesto.md` before creating or substantially changing a mind map. This repo, not `excali-builder`, owns semantic and editorial guidance: information design, decomposition quality, node type policy, edge usage policy, and avoiding outline-template behavior. Do not force branches to have the same depth, and do not force them to have different depths; let each branch stop where its real decomposition stops.

## Markdown Node Refresher

When the user asks what nodes or tools are available for a Markdown mind map, consult the Markdown-parser guide and README above. Scope the answer to the Markdown parser. Give a brief, practical answer that lists the intended use of each option:

- `category`: root and major learning pillars.
- `concept`: normal ideas and explanations.
- `warning`: pitfalls or common misconceptions.
- `link`: a clickable resource or jump to another node.
- `comment`: a side note or annotation.
- image attachment: a local image or photo that supports understanding.
- `procedure` and `step`: an ordered process, only when the subject is genuinely sequential.

Do not explain implementation details unless the user asks.

## Repo Conventions

- Keep maps under `mind-maps/<domain>/<topic>/`, for example `mind-maps/de/dbt` and `mind-maps/de/snowflake`.
- Keep quick-concept pages under `quick-concepts/`. A quick-concept page is one standalone HTML file that teaches one concept, for example `quick-concepts/sha-256.html`. The file holds all of its CSS and JavaScript, so it opens in a browser with no build step.
- Keep source files, checked-in config files, `positions.json`, and `output.excalidraw` in this repo.
- Commit both `positions.json` and `output.excalidraw` when layout changes should be preserved across machines.
- Use lowercase kebab-case for new file names, for example `mind-map-manifesto.md`.
- When format conventions conflict with local assumptions, the `excali-builder` docs win.

## Serve Workflow

Use the live local viewer for day-to-day map creation, review, and layout:

```bash
cd /path/to/excali-builder
uv run excali-builder serve /path/to/mind-map/mind-maps/<domain>/<topic>
```

The `serve` workflow should be preferred when the user wants to see edits reflected in the diagram. It rebuilds when source or config files change, refreshes the local viewer automatically, and saves node repositioning/resizing from the viewer back into `positions.json`.

Agents must not start or stop the `serve` process. Before relying on the live viewer, check whether the appropriate `excali-builder serve` process is already running. If it is not running, tell the user and provide the command above for them to run in their own local terminal.

## One-Shot Build

Use a one-shot build for scripts, export-only work, or when no live viewer is needed:

```bash
cd /path/to/excali-builder
uv run excali-builder /path/to/mind-map/mind-maps/<domain>/<topic>
```
