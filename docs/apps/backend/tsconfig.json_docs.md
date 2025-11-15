# Documentation: tsconfig.json

## File Metadata
- **Path**: `apps/backend/tsconfig.json`
- **Type**: JSON
- **Size**: 719 bytes
- **Lines**: 27

## Source Preview

```json
{
    "compilerOptions": {
        // Enable latest features
        "lib": ["ESNext", "DOM"],
        "target": "ESNext",
        "module": "ESNext",
        "moduleDetection": "force",
        "jsx": "react-jsx",
        "allowJs": true,

        // Bundler mode
        "moduleResolution": "bundler",
        "allowImportingTsExtensions": true,
        "verbatimModuleSyntax": true,
        "noEmit": true,

        // Best practices
        "strict": true,
        "skipLibCheck": true,
        "noFallthroughCasesInSwitch": true,

        // Some stricter flags (disabled by default)
        "noUnusedLocals": false,
        "noUnusedParameters": false,
        "noPropertyAccessFromIndexSignature": false
    }
}
```

## Overview

File located at `apps/backend/tsconfig.json` in the Onlook repository.

---
**Generated**: 2025-11-15
