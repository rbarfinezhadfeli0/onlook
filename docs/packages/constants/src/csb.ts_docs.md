# Documentation: csb.ts

## File Metadata
- **Path**: `packages/constants/src/csb.ts`
- **Type**: TypeScript
- **Size**: 576 bytes
- **Lines**: 24

## Source Preview

```ts
import type { SandboxTemplate } from '@onlook/models';

export enum Templates {
    BLANK = 'BLANK',
    EMPTY_NEXTJS = 'EMPTY_NEXTJS',
}

export const SandboxTemplates: Record<Templates, SandboxTemplate> = {
    BLANK: {
        id: 'xzsy8c',
        port: 3000,
    },
    EMPTY_NEXTJS: {
        id: 'pt_EphPmsurimGCQdiB44wa7s',
        port: 3000,
    },
};

export const CSB_PREVIEW_TASK_NAME = 'dev';
export const CSB_DOMAIN = 'csb.app';

export function getSandboxPreviewUrl(sandboxId: string, port: number) {
    return `https://${sandboxId}-${port}.${CSB_DOMAIN}`;
}
```

## Overview

File located at `packages/constants/src/csb.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
