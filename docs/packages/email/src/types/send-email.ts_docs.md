# Documentation: send-email.ts

## File Metadata
- **Path**: `packages/email/src/types/send-email.ts`
- **Type**: TypeScript
- **Size**: 198 bytes
- **Lines**: 7

## Source Preview

```ts
import type { Resend } from 'resend';

export interface SendEmailOptions {
    dryRun?: boolean;
}

export type SendEmailParams<P> = [client: Resend, props: P, options?: Partial<SendEmailOptions>];
```

## Overview

File located at `packages/email/src/types/send-email.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
