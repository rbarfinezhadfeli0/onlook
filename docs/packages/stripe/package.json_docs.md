# Documentation: package.json

## File Metadata
- **Path**: `packages/stripe/package.json`
- **Type**: JSON
- **Size**: 1019 bytes
- **Lines**: 37

## Source Preview

```json
{
    "name": "@onlook/stripe",
    "description": "Stripe configuration, helpers, and scripts",
    "version": "0.0.0",
    "private": true,
    "main": "./src/index.ts",
    "module": "src/index.ts",
    "types": "src/index.ts",
    "type": "module",
    "scripts": {
        "clean": "rm -rf node_modules",
        "typecheck": "tsc --noEmit",
        "setup": "bun src/scripts/dev/setup.ts",
        "dev:webhook": "stripe listen --forward-to localhost:3000/webhook/stripe",
        "lint": "eslint . --max-warnings 0",
        "format": "eslint --fix ."
    },
    "keywords": [
        "onlook",
        "stripe"
    ],
    "author": {
        "name": "Onlook",
        "email": "contact@onlook.com"
    },
    "license": "Apache-2.0",
    "homepage": "https://onlook.com",
    "devDependencies": {
        "@onlook/eslint": "*",
        "eslint": "^9.0.0",
        "typescript": "^5.5.4"
    },
    "dependencies": {
        "stripe": "^18.2.1",
        "dotenv": "^16.5.0",
        "@onlook/models": "*"
    }
}
```

## Overview

File located at `packages/stripe/package.json` in the Onlook repository.

---
**Generated**: 2025-11-15
