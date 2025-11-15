# Documentation: eslint.config.js

## File Metadata
- **Path**: `packages/db/eslint.config.js`
- **Type**: JavaScript
- **Size**: 194 bytes
- **Lines**: 8

## Source Preview

```js
import baseConfig from "@onlook/eslint/base";

/** @type {import('typescript-eslint').Config} */
export default [
  {
    ignores: ["dist/**", "build/**", "drizzle/**"],
  },
  ...baseConfig,
];
```

## Overview

File located at `packages/db/eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
