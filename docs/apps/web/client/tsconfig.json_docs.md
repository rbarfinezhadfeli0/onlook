# Documentation: tsconfig.json

## File Metadata
- **Path**: `apps/web/client/tsconfig.json`
- **Type**: JSON
- **Size**: 601 bytes
- **Lines**: 28

## Source Preview

```json
{
    "extends": "@onlook/typescript/next-react.json",
    "compilerOptions": {
        "baseUrl": ".",
        "allowArbitraryExtensions": true,
        "paths": {
            "@/*": [
                "./src/*"
            ],
            "/*": [
                "./*"
            ],
            "~/*": [
                "./src/*"
            ]
        }
    },
    "include": [
        "src",
        "tests",
        ".next/types/**/*.ts",
        "messages/en.d.json.ts",
        "../../../packages/file-system/src/code-fs.ts"
    ],
    "exclude": [
        "node_modules",
        ".next"
    ]
}
```

## Overview

File located at `apps/web/client/tsconfig.json` in the Onlook repository.

---
**Generated**: 2025-11-15
