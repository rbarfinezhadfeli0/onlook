# Documentation: email.ts

## File Metadata
- **Path**: `packages/utility/src/email.ts`
- **Type**: TypeScript
- **Size**: 199 bytes
- **Lines**: 6

## Source Preview

```ts
import freeEmailDomains from 'free-email-domains';

export const isFreeEmail = (email: string) => {
    const domain = email.split('@').at(-1);
    return freeEmailDomains.includes(domain ?? '');
};
```

## Overview

File located at `packages/utility/src/email.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
