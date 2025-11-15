# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/merge-typescript-props/expected.js`
- **Type**: JavaScript
- **Size**: 339 bytes
- **Lines**: 8

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  typescript: {
    tsconfigPath: './custom-tsconfig.json',
    typeChecking: true, ignoreBuildErrors: true
  }, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", eslint: { ignoreDuringBuilds: true }
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/merge-typescript-props/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
