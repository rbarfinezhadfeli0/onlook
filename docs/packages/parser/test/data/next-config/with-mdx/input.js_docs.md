# Documentation: input.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/with-mdx/input.js`
- **Type**: JavaScript
- **Size**: 397 bytes
- **Lines**: 18

## Source Preview

```js
import mdx from '@next/mdx';

const withMDX = mdx({
    extension: /\\.mdx?$/,
    options: {},
});

/** @type {import('next').NextConfig} */
const nextConfig = {
    pageExtensions: ['ts', 'tsx', 'md', 'mdx'],
    transpilePackages: ['next-mdx-remote'],
    sassOptions: {
        compiler: 'modern',
        silenceDeprecations: ['legacy-js-api'],
    },
};

export default withMDX(nextConfig);
```

## Overview

File located at `packages/parser/test/data/next-config/with-mdx/input.js` in the Onlook repository.

---
**Generated**: 2025-11-15
