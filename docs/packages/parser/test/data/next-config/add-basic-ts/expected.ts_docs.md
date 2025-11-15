# Documentation: expected.ts

## File Metadata
- **Path**: `packages/parser/test/data/next-config/add-basic-ts/expected.ts`
- **Type**: TypeScript
- **Size**: 302 bytes
- **Lines**: 6

## Source Preview

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactStrictMode: true, output: "standalone", distDir: process.env.NODE_ENV === "production" ? ".next-prod" : ".next", typescript: { ignoreBuildErrors: true }, eslint: { ignoreDuringBuilds: true }
};

export default nextConfig;
```

## Overview

File located at `packages/parser/test/data/next-config/add-basic-ts/expected.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
