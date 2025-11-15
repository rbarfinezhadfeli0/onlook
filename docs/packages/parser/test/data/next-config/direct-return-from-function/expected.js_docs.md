# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/direct-return-from-function/expected.js`
- **Type**: JavaScript
- **Size**: 243 bytes
- **Lines**: 4

## Source Preview

```js
module.exports = () => {
  return {
    reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
  };
};
```

## Overview

File located at `packages/parser/test/data/next-config/direct-return-from-function/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
