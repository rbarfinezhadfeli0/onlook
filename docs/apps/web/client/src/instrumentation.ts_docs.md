# Documentation: instrumentation.ts

## File Metadata
- **Path**: `apps/web/client/src/instrumentation.ts`
- **Type**: TypeScript
- **Size**: 217 bytes
- **Lines**: 6

## Source Preview

```ts
import { registerOTel } from '@vercel/otel';
import { LangfuseExporter } from 'langfuse-vercel';

export function register() {
    registerOTel({ serviceName: 'Onlook Web', traceExporter: new LangfuseExporter() });
}
```

## Overview

File located at `apps/web/client/src/instrumentation.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
