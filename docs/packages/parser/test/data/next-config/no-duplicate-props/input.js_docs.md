# Documentation: input.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/no-duplicate-props/input.js`
- **Type**: JavaScript
- **Size**: 280 bytes
- **Lines**: 12

## Source Preview

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
    reactStrictMode: true,
    output: 'export',
    typescript: {
        ignoreBuildErrors: false,
        tsconfigPath: './custom-tsconfig.json',
    },
    distDir: '.custom-dist',
};

module.exports = nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/no-duplicate-props/input.js` in the Onlook repository.

---
**Generated**: 2025-11-15
