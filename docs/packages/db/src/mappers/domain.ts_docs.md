# Documentation: domain.ts

## File Metadata
- **Path**: `packages/db/src/mappers/domain.ts`
- **Type**: TypeScript
- **Size**: 616 bytes
- **Lines**: 18

## Source Preview

```ts
import { type DomainInfo, DomainType } from '@onlook/models';
import type { PreviewDomain, ProjectCustomDomain } from '../schema';

export const toDomainInfoFromPreview = (previewDomain: PreviewDomain): DomainInfo => {
    return {
        url: previewDomain.fullDomain,
        type: DomainType.PREVIEW,
        publishedAt: previewDomain.updatedAt,
    };
};

export const toDomainInfoFromPublished = (projectCustomDomain: ProjectCustomDomain): DomainInfo => {
    return {
        url: projectCustomDomain.fullDomain,
        type: DomainType.CUSTOM,
        publishedAt: projectCustomDomain.updatedAt,
    };
};
```

## Overview

File located at `packages/db/src/mappers/domain.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
