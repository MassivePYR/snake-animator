# GitHub Profile Animation Generator

Two animated SVG generators for GitHub READMEs — a contribution snake and a top languages card.

![Snake dark](snake-dark.svg)

---

## Top Languages Card

Generates a styled, animated card showing programming language statistics.

| Style | Preview file |
|-------|-------------|
| `bar` | [langs-bar-dark.svg](langs-bar-dark.svg) |
| `donut` | [langs-donut-dark.svg](langs-donut-dark.svg) |
| `compact` | [langs-compact-dark.svg](langs-compact-dark.svg) |

### Usage

```bash
python3 languages.py [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `--output` | `langs.svg` | Output SVG file |
| `--theme` | `dark` | `dark` or `light` |
| `--style` | `bar` | `bar`, `donut`, or `compact` |
| `--title` | `Most Used Languages` | Card title |
| `--langs` | built-in sample | `"Python:42,TypeScript:30,Rust:28"` or path to `.json` |

### Examples

```bash
# Bar chart, dark theme
python3 languages.py --style bar --theme dark --output langs-bar-dark.svg

# Donut chart, light theme
python3 languages.py --style donut --theme light --output langs-donut-light.svg

# Compact (2 columns), custom languages
python3 languages.py --style compact --langs "Python:42,TypeScript:30,Rust:28"

# From JSON file (see langs.example.json)
python3 languages.py --langs langs.example.json --style donut
```

### JSON input format (`langs.example.json`)

```json
[
  { "name": "Python",     "pct": 42.3 },
  { "name": "TypeScript", "pct": 23.1 },
  { "name": "Rust",       "pct": 14.7 }
]
```

Values don't need to sum to 100 — they are normalized automatically.

### Embed in README (dark/light adaptive)

```markdown
<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="langs-bar-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="langs-bar-light.svg">
  <img alt="Top languages" src="langs-bar-dark.svg">
</picture>
```

---

## Snake Animation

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

### GitHub Actions — generate both tools daily

```yaml
name: Generate Profile Assets

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.x"

      - name: Generate SVGs
        run: |
          python3 generate.py  --theme dark  --output snake-dark.svg
          python3 generate.py  --theme light --output snake-light.svg
          python3 languages.py --style bar    --theme dark  --output langs-bar-dark.svg
          python3 languages.py --style bar    --theme light --output langs-bar-light.svg
          python3 languages.py --style donut  --theme dark  --output langs-donut-dark.svg
          python3 languages.py --style donut  --theme light --output langs-donut-light.svg
          python3 languages.py --style compact --theme dark  --output langs-compact-dark.svg
          python3 languages.py --style compact --theme light --output langs-compact-light.svg

      - name: Commit & push
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add *.svg
          git diff --cached --quiet || git commit -m "chore: update profile animations"
          git push
```

## No dependencies

Pure Python 3 standard library — no pip installs needed.
