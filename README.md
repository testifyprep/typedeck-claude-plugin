# Typedeck Plugin for Claude Code

Generate professional presentations from natural language using [Typedeck](https://typedeck.com), the native macOS presentation app.

## What it does

Describe what you want to present and Claude generates a complete slide deck in Typedeck's format — with charts, code blocks, diagrams, tables, quotes, and more. Typedeck automatically handles layout, typography, and theming.

## Installation

Install from the Claude Code plugin marketplace:

```
/plugin install typedeck
```

## Usage

### Explicit

```
/typedeck:generate-slides A 10-slide investor pitch for a developer tools startup
```

### Automatic

Claude will use this plugin automatically when you ask it to create a presentation or slide deck:

> "Create a presentation about our Q3 results"
>
> "Make me a Typedeck deck covering the basics of Kubernetes"
>
> "Generate slides for my team standup"

### What you get

The plugin writes a `.md` file you can open directly in Typedeck. For themed output or embedded images, it creates a `.typedeck` package instead.

## Supported content types

- Text and bullet lists
- Code blocks with syntax highlighting
- Data tables
- Charts (bar, line, pie, area)
- Mermaid diagrams (flowcharts, sequence, class)
- Blockquotes with attribution
- Speaker notes and build animations
- Background images
- Split layouts (text + object side by side)
- Two-column text layouts

## Themes

Request any built-in theme by name: default, warm, editorial, pastel, pitch, contrast, scholar, elegant, folio, ink, memphis, neon, sunset, swiss, mono, gradient, moscone, bold.

## Links

- [Typedeck](https://typedeck.com) — the macOS presentation app
- [Typedeck on the Mac App Store](https://apps.apple.com/app/typedeck)

## License

MIT
