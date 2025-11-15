# Documentation: stream.ts

## File Metadata
- **Path**: `apps/web/client/src/app/api/chat/helpers/stream.ts`
- **Type**: TypeScript
- **Size**: 488 bytes
- **Lines**: 20

## Source Preview

```ts
export function errorHandler(error: unknown) {
    try {
        console.error('Error in chat', error);
        if (!error) {
            return 'unknown error';
        }

        if (typeof error === 'string') {
            return error;
        }

        if (error instanceof Error) {
            return error.message;
        }
        return JSON.stringify(error);
    } catch (error) {
        console.error('Error in errorHandler', error);
        return 'unknown error';
    }
}
```

## Overview

File located at `apps/web/client/src/app/api/chat/helpers/stream.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
