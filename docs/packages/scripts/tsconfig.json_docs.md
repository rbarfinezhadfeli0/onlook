# Documentation: tsconfig.json

## File Metadata
- **Path**: `packages/scripts/tsconfig.json`
- **Type**: JSON
- **Size**: 414 bytes
- **Lines**: 18

## Source Preview

```json
{
    "extends": "@onlook/typescript/base.json",
    "compilerOptions": {
        "outDir": "dist",
        "rootDir": "src",
        "module": "ESNext",
        "moduleResolution": "node",
        "target": "ES2020",
        "allowSyntheticDefaultImports": true,
        "esModuleInterop": true
    },
    "include": [
        "src/**/*",
        "test/**/*"
    ],
    "exclude": [
        "node_modules"
    ]
}
```

## Overview

File located at `packages/scripts/tsconfig.json` in the Onlook repository.

---
**Generated**: 2025-11-15
