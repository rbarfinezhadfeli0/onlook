# Documentation: supabase-push-staging.yml

## File Metadata
- **Path**: `.github/workflows/supabase-push-staging.yml`
- **Type**: YAML
- **Size**: 542 bytes
- **Lines**: 22

## Source Preview

```yml
name: Push Supabase Drizzle Schema to Staging Environment

on:
    workflow_dispatch:

jobs:
    migrate:
        runs-on: ubuntu-latest
        env:
            SUPABASE_DATABASE_URL: ${{ secrets.STAGING_SUPABASE_DATABASE_URL }}

        steps:
            - uses: actions/checkout@v4

            - uses: oven-sh/setup-bun@v1
              with:
                  bun-version: latest

            - name: Install dependencies
              run: bun install
            
            - name: Run migrations
              run: bun run db:push 
```

## Overview

File located at `.github/workflows/supabase-push-staging.yml` in the Onlook repository.

---
**Generated**: 2025-11-15
