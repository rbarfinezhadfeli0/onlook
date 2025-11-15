# Documentation: input.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/with-mdx-alt-order/input.js`
- **Type**: JavaScript
- **Size**: 403 bytes
- **Lines**: 18

## Source Preview

```js
import mdx from '@next/mdx';

/** @type {import('next').NextConfig} */
const somethingElse = {
    pageExtensions: ['ts', 'tsx', 'md', 'mdx'],
    transpilePackages: ['next-mdx-remote'],
    sassOptions: {
        compiler: 'modern',
        silenceDeprecations: ['legacy-js-api'],
    },
};

const withMDX = mdx({
    extension: /\\.mdx?$/,
    options: {},
});

export default withMDX(somethingElse);
```

## Overview

File located at `packages/parser/test/data/next-config/with-mdx-alt-order/input.js` in the Onlook repository.

---
**Generated**: 2025-11-15
