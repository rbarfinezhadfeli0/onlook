# Documentation: chromatic.yml

## File Metadata
- **Path**: `.github/workflows/chromatic.yml`
- **Type**: YAML
- **Size**: 656 bytes
- **Lines**: 30

## Source Preview

```yml
name: Chromatic

on: push

jobs:
  chromatic:
    name: Run Chromatic
    runs-on: ubuntu-latest
    env:
      SKIP_ENV_VALIDATION: true
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Bun
        uses: oven-sh/setup-bun@v2
        with:
          bun-version: 1.3.1

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Run Chromatic
        uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          workingDir: apps/web/client
          buildScriptName: build-storybook
```

## Overview

File located at `.github/workflows/chromatic.yml` in the Onlook repository.

---
**Generated**: 2025-11-15
