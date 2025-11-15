# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/with-mdx-alt-name-order/expected.js`
- **Type**: JavaScript
- **Size**: 547 bytes
- **Lines**: 17

## Source Preview

```js
import mdx from '@next/mdx';

/** @type {import('next').NextConfig} */
const nextConfig = {
  pageExtensions: ['ts', 'tsx', 'md', 'mdx'],
  transpilePackages: ['next-mdx-remote'],
  sassOptions: {
    compiler: 'modern',
    silenceDeprecations: ['legacy-js-api']
  }, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
};

const withMDX = mdx({
  extension: /\\.mdx?$/,
  options: {}
});

export default withMDX(nextConfig);
```

## Overview

File located at `packages/parser/test/data/next-config/with-mdx-alt-name-order/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
