# Documentation: package.json

## File Metadata
- **Path**: `packages/constants/package.json`
- **Type**: JSON
- **Size**: 956 bytes
- **Lines**: 38

## Source Preview

```json
{
    "name": "@onlook/constants",
    "description": "Common constants shared between onlook packages",
    "version": "0.0.0",
    "repository": {
        "type": "git",
        "url": "https://github.com/onlook-dev/onlook.git"
    },
    "type": "module",
    "main": "src/index.ts",
    "scripts": {
        "clean": "rm -rf node_modules",
        "lint": "eslint . --max-warnings 0",
        "format": "eslint --fix .",
        "typecheck": "tsc --noEmit"
    },
    "keywords": [
        "onlook",
        "constants"
    ],
    "author": {
        "name": "Onlook",
        "email": "contact@onlook.com"
    },
    "license": "Apache-2.0",
    "homepage": "https://onlook.com",
    "exports": {
        ".": "./src/index.ts",
        "./*": "./src/*/index.ts"
    },
    "devDependencies": {
        "@onlook/eslint": "*",
        "@onlook/typescript": "*",
        "eslint": "^9.0.0",
        "typescript": "^5.5.4"
    },
    "dependencies": {}
}
```

## Overview

File located at `packages/constants/package.json` in the Onlook repository.

---
**Generated**: 2025-11-15
