# Documentation: expected.mjs

## File Metadata
- **Path**: `packages/parser/test/data/next-config/add-basic-mjs/expected.mjs`
- **Type**: Source Code
- **Size**: 290 bytes
- **Lines**: 5

## Source Preview

```mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
};

export default nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/add-basic-mjs/expected.mjs` in the Onlook repository.

---
**Generated**: 2025-11-15
