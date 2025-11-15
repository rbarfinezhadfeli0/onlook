# Documentation: user.ts

## File Metadata
- **Path**: `packages/db/src/mappers/user/user.ts`
- **Type**: TypeScript
- **Size**: 977 bytes
- **Lines**: 31

## Source Preview

```ts
import type { User } from '@onlook/models';
import type { User as DbUser } from '../../schema';

export const toDbUser = (user: User): DbUser => {
    return {
        id: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        displayName: user.displayName,
        email: user.email,
        avatarUrl: user.avatarUrl,
        createdAt: user.createdAt,
        updatedAt: user.updatedAt,
        stripeCustomerId: user.stripeCustomerId,
        githubInstallationId: user.githubInstallationId,
    };
};

export const fromDbUser = (user: DbUser): User => {
    return {
        id: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        displayName: user.displayName,
        email: user.email,
        avatarUrl: user.avatarUrl,
        createdAt: user.createdAt,
        updatedAt: user.updatedAt,
        stripeCustomerId: user.stripeCustomerId,
        githubInstallationId: user.githubInstallationId,
    };
};
```

## Overview

File located at `packages/db/src/mappers/user/user.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
