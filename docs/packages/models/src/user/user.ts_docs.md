# Documentation: user.ts

## File Metadata
- **Path**: `packages/models/src/user/user.ts`
- **Type**: TypeScript
- **Size**: 309 bytes
- **Lines**: 12

## Source Preview

```ts
export interface User {
    id: string;
    firstName: string | null;
    lastName: string | null;
    displayName: string | null;
    avatarUrl: string | null;
    email: string | null;
    createdAt: Date;
    updatedAt: Date;
    stripeCustomerId: string | null;
    githubInstallationId: string | null;
}
```

## Overview

File located at `packages/models/src/user/user.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
