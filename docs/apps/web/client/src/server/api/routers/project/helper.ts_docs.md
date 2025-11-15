# Documentation: helper.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/project/helper.ts`
- **Type**: TypeScript
- **Size**: 601 bytes
- **Lines**: 19

## Source Preview

```ts
import { type Frame } from "@onlook/db";

export function extractCsbPort(frames: Frame[]): number | null {
    if (!frames || frames.length === 0) return null;

    for (const frame of frames) {
        if (frame.url) {
            // Match CSB preview URL pattern: https://sandboxId-port.csb.app
            const match = frame.url.match(/https:\/\/[^-]+-(\d+)\.csb\.app/);
            if (match && match[1]) {
                const port = parseInt(match[1], 10);
                if (!isNaN(port)) {
                    return port;
                }
            }
        }
    }
    return null;
}
```

## Overview

File located at `apps/web/client/src/server/api/routers/project/helper.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
