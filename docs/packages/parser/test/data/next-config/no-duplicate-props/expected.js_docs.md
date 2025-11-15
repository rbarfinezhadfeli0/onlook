# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/no-duplicate-props/expected.js`
- **Type**: JavaScript
- **Size**: 345 bytes
- **Lines**: 11

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  output: "standalone",
  typescript: { ignoreBuildErrors: true,

    tsconfigPath: './custom-tsconfig.json'
  },
  distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", eslint: { ignoreDuringBuilds: true }
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/no-duplicate-props/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
