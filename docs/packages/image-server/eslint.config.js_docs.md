# Documentation: eslint.config.js

## File Metadata
- **Path**: `packages/image-server/eslint.config.js`
- **Type**: JavaScript
- **Size**: 175 bytes
- **Lines**: 8

## Source Preview

```js
import baseConfig from "@onlook/eslint/base";

/** @type {import('typescript-eslint').Config} */
export default [
  {
    ignores: ["test/images/**"],
  },
  ...baseConfig,
];
```

## Overview

File located at `packages/image-server/eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
