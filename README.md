# GitHub Snake Animation Generator

Generates an animated SVG of a snake eating contribution dots — ready to embed in any GitHub README.

![Snake dark](snake-dark.svg)

## Usage

```bash
python3 generate.py [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--output` | `snake.svg` | Output file path |
| `--theme` | `dark` | `dark` or `light` |
| `--cols` | `53` | Columns (weeks in a year) |
| `--rows` | `7` | Rows (days of week) |
| `--seed` | random | Seed for reproducible output |

### Examples

```bash
# Dark theme (GitHub dark mode)
python3 generate.py --theme dark --output snake-dark.svg

# Light theme
python3 generate.py --theme light --output snake-light.svg

# Fixed seed for reproducible animation
python3 generate.py --seed 42 --output snake.svg
```

## Embed in your GitHub README

1. Put the SVG in your profile repo (`username/username`).
2. Add to `README.md`:

```markdown
<!-- Dark mode -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="snake-light.svg">
  <img alt="Snake animation" src="snake-dark.svg">
</picture>
```

### Auto-generate via GitHub Actions

Create `.github/workflows/snake.yml` in your profile repo:

```yaml
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"   # daily at midnight
  workflow_dispatch:

jobs:
  snake:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Generate snake SVGs
        run: |
          python3 generate.py --theme dark  --output snake-dark.svg
          python3 generate.py --theme light --output snake-light.svg

      - name: Commit & push
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add snake-dark.svg snake-light.svg
          git diff --cached --quiet || git commit -m "chore: update snake animation"
          git push
```

## No dependencies

Pure Python 3 standard library — no pip installs needed.
