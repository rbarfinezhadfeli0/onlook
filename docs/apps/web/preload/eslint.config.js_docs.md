# Documentation: eslint.config.js

## File Metadata
- **Path**: `apps/web/preload/eslint.config.js`
- **Type**: JavaScript
- **Size**: 168 bytes
- **Lines**: 8

## Source Preview

```js
import baseConfig from "@onlook/eslint/base";

/** @type {import('typescript-eslint').Config} */
export default [
  {
    ignores: ["dist/**"],
  },
  ...baseConfig,
];
```

## Overview

File located at `apps/web/preload/eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
