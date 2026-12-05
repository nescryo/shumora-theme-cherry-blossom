# Shumora Theme: Cherry Blossom

Official Cherry Blossom UI theme extension for [Shumora](https://www.shumora.my.id/), featuring both **Dark (Yozakura)** and **Light (Hanami)** variants built on Shumora's `shumora-theme/v1` semantic token schema.

## Variants

| Package ID | Variant | Mode | Manifest |
| --- | --- | --- | --- |
| `cherry-blossom-dark` | Cherry Blossom Dark | Dark | `themes/cherry-blossom-dark.json` |
| `cherry-blossom-light` | Cherry Blossom Light | Light | `themes/cherry-blossom-light.json` |

## Installation

### Via Shumora CLI

Install from the Shumora theme registry:

```sh
shumora install --package cherry-blossom-dark
shumora install --package cherry-blossom-light
```

Or install directly from this GitHub repository:

```sh
shumora install --package nescryo/shumora-theme-cherry-blossom
shumora install --package nescryo/shumora-theme-cherry-blossom:themes/cherry-blossom-light.json
```

### Via Shumora App

1. Open **Library -> Themes** in Shumora.
2. Search for **Cherry Blossom Dark** or **Cherry Blossom Light**.
3. Click **Install**, then **Activate** (or switch anytime from **Settings -> General -> Application theme**).

## Palette

### Cherry Blossom Dark

- Surface: `#1d161b` / Sidebar: `#161015` / Canvas: `#271e25`
- Text: `#f6ecf0` / Muted: `#bfa8b4`
- Accent: `#f29cb8` / Focus: `#f7b7cd`

### Cherry Blossom Light

- Surface: `#fdf7f9` / Sidebar: `#f6ebf0` / Canvas: `#f0e0e7`
- Text: `#2f1f28` / Muted: `#6c515f`
- Accent: `#be3c6b` / Focus: `#9d2d57`

## Publishing a Release

When publishing this repository to GitHub (`nescryo/shumora-theme-cherry-blossom`), push the `main` branch and tag `v1.0.0`:

```sh
git init -b main
git add .
git commit -m "Initial Cherry Blossom theme extension v1.0.0"
git tag v1.0.0
git remote add origin https://github.com/nescryo/shumora-theme-cherry-blossom.git
git push -u origin main --tags
```

## License

MIT
