# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/exported-as-function/expected.js`
- **Type**: JavaScript
- **Size**: 365 bytes
- **Lines**: 7

## Source Preview

```js
module.exports = (phase, { defaultConfig }) => {
  /** @type {import('next').NextConfig} */
  const nextConfig = {
    ...defaultConfig,
    reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
  };
  return nextConfig;
};
```

## Overview

File located at `packages/parser/test/data/next-config/exported-as-function/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
