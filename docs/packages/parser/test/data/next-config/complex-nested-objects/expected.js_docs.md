# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/complex-nested-objects/expected.js`
- **Type**: JavaScript
- **Size**: 414 bytes
- **Lines**: 11

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    appDir: true,
    serverComponentsExternalPackages: ['@prisma/client']
  },
  webpack: (config) => {
    return config;
  }, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/complex-nested-objects/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
