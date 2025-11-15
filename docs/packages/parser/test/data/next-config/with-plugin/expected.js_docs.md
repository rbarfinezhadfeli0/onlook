# Documentation: expected.js

## File Metadata
- **Path**: `packages/parser/test/data/next-config/with-plugin/expected.js`
- **Type**: JavaScript
- **Size**: 283 bytes
- **Lines**: 4

## Source Preview

```js
const withSomePlugin = require('some-plugin');

module.exports = withSomePlugin({
  reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
});
```

## Overview

File located at `packages/parser/test/data/next-config/with-plugin/expected.js` in the Onlook repository.

---
**Generated**: 2025-11-15
