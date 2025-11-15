# Documentation: nextjs.js

## File Metadata
- **Path**: `tooling/eslint/nextjs.js`
- **Type**: JavaScript
- **Size**: 1421 bytes
- **Lines**: 47

## Source Preview

```js
import nextPlugin from '@next/eslint-plugin-next';
import onlyWarn from 'eslint-plugin-only-warn';
import tseslint from 'typescript-eslint';

/**
 * All packages that leverage t3-env should use this rule
 */
export const restrictEnvAccess = tseslint.config(
    { ignores: ['**/env.ts'] },
    {
        files: ['**/*.js', '**/*.ts', '**/*.tsx'],
        rules: {
            'no-restricted-properties': [
                'error',
                {
                    object: 'process',
                    property: 'env',
                    message: "Use `import { env } from '@/env'` instead to ensure validated types.",
                },
            ],
            'no-restricted-imports': [
                'error',
                {
                    name: 'process',
                    importNames: ['env'],
                    message: "Use `import { env } from '@/env'` instead to ensure validated types.",
                },
            ],
        },
    },
);

/** @type {Awaited<import('typescript-eslint').Config>} */
export default [
    {
        files: ['**/*.ts', '**/*.tsx'],
        plugins: {
            '@next/next': nextPlugin,
            // eslint-disable-next-line @typescript-eslint/no-unsafe-assignment
            onlyWarn,
        },
        rules: {
            ...nextPlugin.configs.recommended.rules,
            ...nextPlugin.configs['core-web-vitals'].rules,
        },
    },
];
```

## Overview

File located at `tooling/eslint/nextjs.js` in the Onlook repository.

---
**Generated**: 2025-11-15
