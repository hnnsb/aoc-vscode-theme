# Advent of Code Theme Pack

Four dark Visual Studio Code color themes inspired by the visual language of the Advent of Code .

## Themes

- **AoC Midnight** — the primary, faithful-inspired theme: deep blue-violet background and the familiar green, red, orange, yellow, blue and violet accents.
- **AoC Midnight Soft** — a calmer, lower-saturation variation.
- **AoC Terminal** — a retro terminal interpretation with phosphor-green and amber accents.
- **AoC Aurora** — a more vivid interpretation with stronger syntax contrast.

## Install locally

1. Open this folder in VS Code.
2. Run `Developer: Install Extension from Location...` from the Command Palette if available in your VS Code version, or package it with the VS Code Extension Manager (`vsce`) and install the resulting `.vsix`.
3. Open `Preferences: Color Theme` and choose one of the four AoC themes.

For packaging with `vsce`:

```bash
npm install --global @vscode/vsce
vsce package
```

Then install the generated `.vsix`:

```bash
code --install-extension advent-of-code-theme-pack-0.1.0.vsix
```

## Customization

The four theme files share the same token-color mapping and workbench layout. Their palettes differ, so Midnight is the reference point for the other variants.

## Notes

This is an unofficial community-style theme concept and is not affiliated with or endorsed by Advent of Code or its creator. Colors are inspired by the supplied visual references and are not official brand assets.
