# Documentation: input.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/exported-as-function/input.js`
- **Type**: JavaScript
- **Size**: 206 bytes
- **Lines**: 7

## Source Preview

```js
module.exports = (phase, { defaultConfig }) => {
    /** @type {import('next').NextConfig} */
    const nextConfig = {
        ...defaultConfig,
        reactStrictMode: true,
    }
    return nextConfig
} 
```

## Overview

File located at `packages/parser/test/data/next-config/exported-as-function/input.js` in the Onlook repository.

---
**Generated**: 2025-11-15
