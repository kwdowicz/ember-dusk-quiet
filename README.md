# Ember Dusk

A warm mid-dark theme for VS Code. Charcoal that is lifted well off pure black, syntax colors pulled down in saturation, and **no borders anywhere** — active tab, active file and focused pane are shown by a filled block and by dimming everything else. The active line number glows coral so the caret is never lost.

## Palette

| role | hex |
| --- | --- |
| editor background | `#262320` |
| panel background | `#221f1c` |
| raised / active fill | `#322c26` |
| foreground | `#e9e2d7` |
| comment | `#6f665c` |
| keyword | `#e8836b` |
| string | `#d9b877` |
| function | `#a7c07d` |
| type / class | `#7fbcb0` |
| number / constant | `#c39ae0` |
| parameter | `#d3a06e` |

## Install

From the Marketplace: **Extensions** → search "Ember Dusk" → Install → `Ctrl+K Ctrl+T` → **Ember Dusk**.

## Recommended settings

Pairs well with a low-contrast mono at a generous line height:

```json
{
  "editor.fontFamily": "'JetBrains Mono', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.7,
  "editor.fontLigatures": true,
  "editor.renderLineHighlight": "line",
  "editor.minimap.enabled": false,
  "breadcrumbs.enabled": false
}
```

## License

MIT
