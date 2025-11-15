# Documentation: client.ts

## File Metadata
- **Path**: `packages/email/src/client.ts`
- **Type**: TypeScript
- **Size**: 137 bytes
- **Lines**: 5

## Source Preview

```ts
import { Resend } from 'resend';

export const getResendClient = ({ apiKey }: { apiKey: string }) => {
    return new Resend(apiKey);
};
```

## Overview

File located at `packages/email/src/client.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
