# Documentation: input.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/complex-nested-objects/input.js`
- **Type**: JavaScript
- **Size**: 263 bytes
- **Lines**: 12

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
    experimental: {
        appDir: true,
        serverComponentsExternalPackages: ['@prisma/client'],
    },
    webpack: (config) => {
        return config;
    },
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/complex-nested-objects/input.js` in the Onlook repository.

---
**Generated**: 2025-11-15
