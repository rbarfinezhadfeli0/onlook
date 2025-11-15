# Documentation: eslint.config.js

## File Metadata
- **Path**: `eslint.config.js`
- **Type**: JavaScript
- **Size**: 175 bytes
- **Lines**: 9

## Source Preview

```js
import baseConfig from "@onlook/eslint/base";

/** @type {import('typescript-eslint').Config} */
export default [
  ...baseConfig,
  {
    files: ["tooling/**/*.js"],
  },
];
```

## Overview

File located at `eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
