# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/iife-wrapped-config/expected.js`
- **Type**: JavaScript
- **Size**: 323 bytes
- **Lines**: 6

## Source Preview

```js
module.exports = (() => {
  /** @type {import('next').NextConfig} */
  const nextConfig = {
    reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
  };
  return nextConfig;
})();
```

## Overview

File located at `packages/parser/test/data/next-config/iife-wrapped-config/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
