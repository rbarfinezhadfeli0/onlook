# Documentation: next-react.json

## File Metadata
- **Path**: `tooling/typescript/next-react.json`
- **Type**: JSON
- **Size**: 1254 bytes
- **Lines**: 54

## Source Preview

```json
{
    "$schema": "https://json.schemastore.org/tsconfig",
    "display": "Next React",
    "extends": "./base.json",
    "compilerOptions": {
        "esModuleInterop": true,
        "skipLibCheck": true,
        "target": "es2023",
        "allowJs": true,
        "resolveJsonModule": true,
        "moduleDetection": "force",
        "isolatedModules": true,
        "verbatimModuleSyntax": true,
        "strict": true,
        "noUncheckedIndexedAccess": true,
        "checkJs": true,
        "lib": [
            "dom",
            "dom.iterable",
            "es2023"
        ],
        "noEmit": true,
        "module": "ESNext",
        "moduleResolution": "Bundler",
        "jsx": "preserve",
        "plugins": [
            {
                "name": "next"
            }
        ],
        "incremental": true,
        "baseUrl": ".",
        "paths": {
            "~/*": [
                "./src/*"
            ],
            "@/*": [
                "./src/*"
            ]
        }
    },
    "include": [
        ".eslintrc.cjs",
        "next-env.d.ts",
        "**/*.ts",
        "**/*.tsx",
        "**/*.cjs",
        "**/*.js",
        ".next/types/**/*.ts"
    ],
    "exclude": [
        "node_modules",
        ".next"
    ]
}
```

## Overview

File located at `tooling/typescript/next-react.json` in the Onlook repository.

---
**Generated**: 2025-11-15
