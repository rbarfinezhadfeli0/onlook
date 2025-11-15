# Documentation: index.ts

## File Metadata
- **Path**: `packages/models/src/domain/index.ts`
- **Type**: TypeScript
- **Size**: 675 bytes
- **Lines**: 33

## Source Preview

```ts
export enum DomainType {
    PREVIEW = 'preview',
    CUSTOM = 'custom',
}

export enum VerificationRequestStatus {
    PENDING = 'pending',
    VERIFIED = 'verified',
    CANCELLED = 'cancelled',
}

export interface DomainInfo {
    url: string;
    type: DomainType;
    publishedAt?: Date;
}

interface BaseVerificationRecord {
    type: 'TXT' | 'A';
    name: string;
    value: string;
    verified: boolean;
}

export interface TxtVerificationRecord extends BaseVerificationRecord {
    type: 'TXT';
}

export interface AVerificationRecord extends BaseVerificationRecord {
    type: 'A';
}

export type VerificationRecord = TxtVerificationRecord | AVerificationRecord;
```

## Overview

File located at `packages/models/src/domain/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
