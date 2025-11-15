# Documentation: eslint.config.js

## File Metadata
- **Path**: `packages/parser/eslint.config.js`
- **Type**: JavaScript
- **Size**: 173 bytes
- **Lines**: 8

## Source Preview

```js
import baseConfig from "@onlook/eslint/base";

/** @type {import('typescript-eslint').Config} */
export default [
  {
    ignores: ["test/data/**"],
  },
  ...baseConfig,
];
```

## Overview

File located at `packages/parser/eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
