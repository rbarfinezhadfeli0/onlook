# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/add-basic-js/expected.js`
- **Type**: JavaScript
- **Size**: 292 bytes
- **Lines**: 5

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/add-basic-js/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
