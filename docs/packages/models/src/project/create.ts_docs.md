# Documentation: create.ts

## File Metadata
- **Path**: `packages/models/src/project/create.ts`
- **Type**: TypeScript
- **Size**: 647 bytes
- **Lines**: 26

## Source Preview

```ts
export enum CreateRequestContextType {
    PROMPT = 'prompt',
    IMAGE = 'image',
}

export enum ProjectCreateRequestStatus {
    PENDING = 'pending',
    COMPLETED = 'completed',
    FAILED = 'failed',
}

type BaseCreateRequestContext = {
    type: CreateRequestContextType;
    content: string;
};

export type ImageCreateRequestContext = BaseCreateRequestContext & {
    type: CreateRequestContextType.IMAGE;
    mimeType: string;
};

export type PromptCreateRequestContext = BaseCreateRequestContext & {
    type: CreateRequestContextType.PROMPT;
};

export type CreateRequestContext = ImageCreateRequestContext | PromptCreateRequestContext;
```

## Overview

File located at `packages/models/src/project/create.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
