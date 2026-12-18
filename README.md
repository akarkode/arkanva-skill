# Arkanva agent skill

The official diagramming rules for [Arkanva](https://arkanva.com). With this skill installed, an AI coding agent that uses the Arkanva MCP tools (`arkanva_*`) builds diagrams that stay clean and consistent:

- every node is a vendor-neutral 3D isometric CAD symbol (`generic.*`)
- colors come from Modern Light CAD style tokens, at most three hues, each with a meaning
- animated flow connectors carry no static arrowheads
- grid-aligned layout, minimal node count, short English labels
- no real hosts, credentials or personal data in labels; `maskSensitive` on export

Works with Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI and other agents supported by [`skills`](https://www.npmjs.com/package/skills).

## Install

```sh
npx skills add https://arkanva.com
```

or from this repository:

```sh
npx skills add akarkode/arkanva-skill
```

## Connect Arkanva first

The skill drives Arkanva's MCP server. Create an agent token under **Account → Agent access** at [arkanva.com](https://arkanva.com) and follow the setup guide at [arkanva.com/docs](https://arkanva.com/docs). Never paste your `akf_` token into a chat or commit it.
