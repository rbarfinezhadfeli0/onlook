# Documentation: tsconfig.json

## File Metadata
- **Path**: `packages/ui/tsconfig.json`
- **Type**: JSON
- **Size**: 245 bytes
- **Lines**: 11

## Source Preview

```json
{
    "extends": "@onlook/typescript/react-library.json",
    "compilerOptions": {
        "baseUrl": ".",
        "paths": {
            "@/*": ["./src/*"]
        }
    },
    "include": ["src", "tokens.ts"],
    "exclude": ["node_modules"]
}
```

## Overview

File located at `packages/ui/tsconfig.json` in the Onlook repository.

---
**Generated**: 2025-11-15
