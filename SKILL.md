---
name: arkanva
description: Build clean architecture diagrams, flowcharts and system designs in Arkanva through its MCP tools (arkanva_*). Use whenever the user asks to draw, diagram, map, visualize or document a system, flow, architecture, network, pipeline or process in Arkanva, or to edit an existing Arkanva diagram. Enforces 3D vendor-neutral isometric CAD symbols on every node, light CAD style tokens, animated-flow connectors without arrowheads, strict grid layout, minimal node count and short English labels.
---

# Arkanva diagrams

Use the `arkanva_*` MCP tools only. Output must be small, readable and consistent. Default language is English; switch only if the user writes the diagram text in another language.

If a tool rejects a field named here, call `arkanva_describe` and trust the tool.

## Workflow

1. `arkanva_describe`: check `writeEnabled`, plan, quotas.
2. Decide scope: type (architecture, flow, network, sequence of steps), audience, direction. Ask only if the answer changes the result.
3. Plan on paper first: list nodes, group them into zones, list edges. Then cut: merge similar nodes, drop anything that does not answer the user's question. Fewer is better. No hard cap, but every extra node must earn its place. Past about 15 nodes, split into linked diagrams unless the user asks for one full map.
4. `arkanva_create_document` (title 1-4 words), or `arkanva_open_document` to edit. Keep the `revision`.
5. `arkanva_search_symbols` per node concept. Never type a symbol id from memory without checking.
6. One `arkanva_apply_operations` batch: containers, nodes, edges, with `autoLayout` `LR` or `TB`. Batches over 50 elements or with removals return `confirmation_required`; show the summary to the user and repeat only after they approve.
7. `arkanva_open_document` to verify, then `arkanva_export_document` format `png` (or `svg`) and look at it. Fix defects, max two repair rounds. On `revision_conflict`, reopen and rebuild.

## Symbols

- Node: `kind: "symbol"`, `data.symbolId`, default size 128x128.
- Every node MUST use Arkanva's canonical vendor-neutral 3D isometric CAD symbols, prefixed `generic.`.
- Zero cloud-vendor categories (no AWS, Azure, GCP, or Alibaba categories or `aws.*`/`azure.*`/`google.*`/`alibaba.*` ids). Zero duplicate symbols and zero icon-count marketing claims.
- Unknown ids fail with `invalid_operation` and suggestions. Use `category` filter in search: `infrastructure`, `network`, `database`, `application`, `security`, `devops`, `ai-ml`, `uml`, `business`, `hardware`, `people`, `flowchart`, `architecture`.
- Ids verified present: `generic.server`, `generic.database`, `generic.api-gateway`, `generic.load-balancer`, `generic.firewall`, `generic.waf`, `generic.cdn`, `generic.dns`, `generic.queue`, `generic.cache`, `generic.microservice`, `generic.object-store`, `generic.browser`, `generic.mobile-app`, `generic.customer`, `generic.user`, `generic.vpc`, `generic.subnet`, `generic.vpn`, `generic.monitoring`, `generic.logging`, `generic.secrets-manager`, `generic.identity-provider`, `generic.mfa`.
- Status and access glyphs, use for outcomes and gates only: `generic.check-verified` (pass, approved), `generic.cross-reject` (fail, rejected), `generic.access-granted`, `generic.access-denied`, `generic.warning-alert` (risk, attention). One per decision point; never as decoration.
- Always 3D: every node is a `kind: "symbol"` isometric 3D icon. Never draw a node as a flat shape when a symbol exists. For flowchart steps, decisions, start/end, documents and data, search `category: "flowchart"` and use those symbols.
- Plain `kind: "shape"` is a last resort, only when `arkanva_search_symbols` returns nothing suitable after two different queries. Containers (zone frames) and note text are the only other allowed non-symbol nodes.
- Use one distinct symbol per concept and the same symbol for the same concept everywhere. Do not repeat identical icons to show scale; one node with a label like `Workers x3` is enough.

## Style

Arkanva's theme is **Modern Light CAD (Non-Pastel)**:

- Canvas: `#F8FAFC` | Panels: `#FFFFFF` | Sunken: `#F1F5F9` | Borders: `#E2E8F0` / `#CBD5E1`
- Text: `#0F172A` / `#1E293B`
- Typography & Shape: `Inter` (UI/headings) + `JetBrains Mono` (code/MCP), crisp radii (`4/6/8/12px`, no hand-drawn asymmetric radii), subtle slate shadows (`rgb(15 23 42 / ...)`), zero paper-grain overlay.

Reference hues:

| Role                | Hex                   | Token family                                   |
| ------------------- | --------------------- | ---------------------------------------------- |
| Primary, services   | `#2563EB` Cobalt      | `periwinkle`                                   |
| Healthy, active     | `#059669` Emerald     | `mint` or `sage`                               |
| Warning, attention  | `#EA580C` Amber       | `apricot`                                      |
| Error, denied, risk | `#DC2626` Crimson     | `rose` or `blush`                              |
| Data, network       | `#0284C7` Cyan        | `sky`                                          |
| Neutral             | `#0F172A` / `#1E293B` | `stroke.default`, `text.default`, `fill.paper` |

- Set colors with tokens: `fillToken: "fill.<hue>"`, `strokeToken: "stroke.<hue>"`, `textToken: "text.<hue>"`. Run `arkanva_list_style_tokens` if unsure.
- Do not use legacy pastel warm-cream/plum hexes (`#f4f1ec`, `#312639`, `#afb7e9`). Tokens are the reliable path.
- Max 3 hues per diagram plus neutral. Color carries meaning (the table above), not decoration. Default everything to neutral.
- No pure black fills, no neon, no gradients on flat shapes, no vendor logos or colors.
- `strokeWidth` 2 for nodes, 1.5 for zone frames, `dashed: true` only for optional or async paths.

## Connectors

Edge fields: `kind`, `source`, `target`, `sourceAnchor`, `targetAnchor`, `sourceArrow`, `targetArrow`, `flow`, `label`, `labelPosition`, `waypoints`, `style`.

Mandatory arrow rule:

- Directional flow is ON by default for runtime data, request, or event paths. Static connector arrowheads are disabled whenever flow animation is active.
- Flow animated (`flow: { enabled: true, ... }`): set `sourceArrow: "none"` and `targetArrow: "none"`. Motion already shows direction. The schema default for `targetArrow` is `"arrow"`, so it must be set to `"none"` explicitly on every animated edge, including edges changed later with `updateEdge` (patch both fields in the same operation that enables flow).
- Flow off or omitted: set `targetArrow: "arrow"`, `sourceArrow: "none"`. Use `"arrow"` for ordinary direction, `"diamond"` or `"circle"` only for UML or ownership notation.
- Never both. Never an animated edge with a static arrowhead.
- Bidirectional animated: `flow.direction: "bidirectional"`, both arrows `none`. Bidirectional static: both arrows `arrow`.
- Animated flow only on runtime data, request or event paths. Use static arrows for dependencies, process steps and org charts. Pick one dominant mode per diagram.
- Flow settings: `speed` 48 (default) for normal, 24 for slow batch paths, max 96. `colorToken` a stroke token matching the edge meaning. `direction: "forward"` unless a layout direction (`left-to-right`, `top-to-bottom`) is clearer.

Routing:

- `kind: "orthogonal"` (default) for architecture. `straight` only when two nodes share an axis. Avoid `curved` and `smooth`.
- Anchors: LR layout uses `sourceAnchor: "right"`, `targetAnchor: "left"`. TB uses `bottom` to `top`. Use `auto` only when unsure.
- Waypoints only to detour around a node. Last segment before the target at least 24 units straight.
- Labels: 1-2 words or a protocol (`HTTPS`, `events`, `yes`, `no`). Longer text goes in a note node. Branch labels on decisions are mandatory (`yes`/`no`).
- Zero edge crossings if possible: reorder nodes or move the hub node to the center instead of adding waypoints. Never route through a node. No two edges overlapping on the same segment.
- One edge per node pair. At most 3 edges leaving one side of a node.

## Layout

- Direction: left to right for request and data flows, top to bottom for hierarchies, layered stacks and processes. One direction per diagram.
- Entry (user, client) first, data stores last. Order by tier: edge, app, data, observability.
- Use `autoLayout: "LR"` or `"TB"` for top-level nodes in the batch (dagre: node gap 56, rank gap 96). It replaces any position you send on top-level nodes, so build the graph with edges and skip coordinates.
- Hand placing (children of containers, or `autoLayout: "none"`): snap x, y, width, height to multiples of 8. Symbol 128x128. Shape 176x96. Gap at least 96 between ranks and 56 between siblings. Center children under or beside their parent on the same axis.
- Zones: `kind: "container"`, `containerRole: "frame"`, label 1-3 words (`Public`, `Private`, `Data`). Children use `parentId` and positions relative to the container. Padding 40 left, right and bottom, 56 top for the title. Do not nest deeper than 2 levels. Use `containerRole: "group"` for invisible grouping.
- Create containers first in the batch, then their children, then edges. Edges connect nodes, not containers.
- Density: 4-8 nodes is ideal and covers most requests. More is allowed when the system truly needs it; then group into zones (3-6 nodes each), keep one main path readable at a glance, and add spacing instead of shrinking icons. Equal sizes within a rank. Hub nodes in the center so edges radiate.
- Before sending, ask for each node: would the diagram still make sense without it? If yes, remove it.
- One legend or note node at most, placed bottom-right outside the flow, only if colors need explaining.

## Text

- Node labels: 1-3 words, Title Case or lowercase consistently, nouns (`API Gateway`, `Orders DB`). No sentences, no punctuation, no vendor product names, no icon-count or marketing claims ("200+ symbols", "best-in-class").
- Notes (`kind: "text"` or `shape: "note"`): one short English sentence, max 12 words, only where a label cannot carry the point.
- Diagram title: 1-4 words, no "Diagram" suffix.

## Safety

- Use dummy values: `10.0.0.0/24`, `app.example.com`. Never put real IPs, hostnames, credentials, tokens, customer names or personal data in labels. Mask with placeholders like `[HOST]`.
- Export or share with `maskSensitive` when the diagram may leave the workspace. Publishing a share link needs user confirmation.
- Never echo the `akf_` agent token. If one appears in chat, tell the user to revoke it.
- Removals, deleting diagrams or folders, and broad batches need the user's yes before sending the confirmation token.

## Example batch (LR, animated)

```json
{
  "baseRevision": 1,
  "autoLayout": "LR",
  "operations": [
    {
      "op": "addNode",
      "node": {
        "id": "client",
        "kind": "symbol",
        "label": "Client",
        "data": { "symbolId": "generic.browser" }
      }
    },
    {
      "op": "addNode",
      "node": {
        "id": "gw",
        "kind": "symbol",
        "label": "Gateway",
        "data": { "symbolId": "generic.api-gateway" },
        "style": { "strokeToken": "stroke.periwinkle" }
      }
    },
    {
      "op": "addNode",
      "node": {
        "id": "db",
        "kind": "symbol",
        "label": "Orders DB",
        "data": { "symbolId": "generic.database" },
        "style": { "strokeToken": "stroke.sky" }
      }
    },
    {
      "op": "addEdge",
      "edge": {
        "source": "client",
        "target": "gw",
        "kind": "orthogonal",
        "sourceAnchor": "right",
        "targetAnchor": "left",
        "sourceArrow": "none",
        "targetArrow": "none",
        "label": "HTTPS",
        "flow": {
          "enabled": true,
          "direction": "forward",
          "speed": 48,
          "colorToken": "stroke.periwinkle"
        }
      }
    },
    {
      "op": "addEdge",
      "edge": {
        "source": "gw",
        "target": "db",
        "kind": "orthogonal",
        "sourceAnchor": "right",
        "targetAnchor": "left",
        "sourceArrow": "none",
        "targetArrow": "none",
        "label": "SQL",
        "flow": { "enabled": true, "direction": "forward", "speed": 48, "colorToken": "stroke.sky" }
      }
    }
  ]
}
```

Static variant: drop `flow`, set `"targetArrow": "arrow"`.

## Final checklist

- Every animated edge has `sourceArrow` and `targetArrow` both `none`. Every static edge has `targetArrow: "arrow"` (or a UML head).
- All symbol ids start with `generic.` and came from `arkanva_search_symbols`.
- Every node is a 3D `symbol`; node count is the minimum that tells the story; labels 1-3 words, English, no vendor names.
- Colors are tokens, at most 3 hues, each with a meaning.
- No overlaps, no crossings, no edge through a node (checked in the exported image).
- No real sensitive data in any label.
