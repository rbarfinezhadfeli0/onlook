# Documentation: tsconfig.json

## File Metadata
- **Path**: `apps/web/preload/tsconfig.json`
- **Type**: JSON
- **Size**: 277 bytes
- **Lines**: 16

## Source Preview

```json
{
    "extends": "@onlook/typescript/base.json",
    "compilerOptions": {
        "paths": {
            "@/*": [
                "./src/*"
            ]
        }
    },
    "include": [
        "script",
        "server"
    ],
    "exclude": [
        "node_modules"
    ]
}
```

## Overview

File located at `apps/web/preload/tsconfig.json` in the Onlook repository.

---
**Generated**: 2025-11-15
