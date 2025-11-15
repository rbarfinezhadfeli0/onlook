# Documentation: package.json

## File Metadata
- **Path**: `packages/rpc/package.json`
- **Type**: JSON
- **Size**: 958 bytes
- **Lines**: 39

## Source Preview

```json
{
    "name": "@onlook/rpc",
    "description": "An rpc library for Onlook web",
    "main": "./src/index.ts",
    "type": "module",
    "module": "src/index.ts",
    "types": "src/index.ts",
    "version": "0.0.0",
    "private": true,
    "repository": {
        "type": "git",
        "url": "https://github.com/onlook-dev/onlook.git"
    },
    "scripts": {
        "clean": "rm -rf node_modules",
        "lint": "eslint . --max-warnings 0",
        "format": "eslint --fix .",
        "typecheck": "tsc --noEmit"
    },
    "keywords": [
        "onlook",
        "rpc"
    ],
    "author": {
        "name": "Onlook",
        "email": "contact@onlook.com"
    },
    "license": "Apache-2.0",
    "homepage": "https://onlook.com",
    "devDependencies": {
        "@onlook/eslint": "*",
        "@onlook/typescript": "*",
        "eslint": "^9.0.0",
        "typescript": "^5.5.4"
    },
    "dependencies": {
        "@onlook/web-server": "*"
    }
}
```

## Overview

File located at `packages/rpc/package.json` in the Onlook repository.

---
**Generated**: 2025-11-15
