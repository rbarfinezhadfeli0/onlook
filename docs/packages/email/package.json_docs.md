# Documentation: package.json

## File Metadata
- **Path**: `packages/email/package.json`
- **Type**: JSON
- **Size**: 1215 bytes
- **Lines**: 45

## Source Preview

```json
{
    "name": "@onlook/email",
    "description": "A library for sending emails",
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
        "dev": "email dev --dir ./src/templates --port 4444",
        "clean": "rm -rf node_modules",
        "lint": "eslint . --max-warnings 0",
        "format": "eslint --fix .",
        "typecheck": "tsc --noEmit"
    },
    "keywords": [
        "onlook",
        "email",
        "resend"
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
        "@react-email/preview-server": "4.3.1",
        "eslint": "^9.0.0",
        "typescript": "^5.5.4"
    },
    "dependencies": {
        "@react-email/components": "0.5.7",
        "react": "19.2.0",
        "react-dom": "19.2.0",
        "react-email": "4.3.1",
        "resend": "^4.5.1"
    }
}
```

## Overview

File located at `packages/email/package.json` in the Onlook repository.

---
**Generated**: 2025-11-15
