# Documentation: checkpoint.ts

## File Metadata
- **Path**: `packages/models/src/chat/message/checkpoint.ts`
- **Type**: TypeScript
- **Size**: 413 bytes
- **Lines**: 16

## Source Preview

```ts
export enum MessageCheckpointType {
    GIT = 'git',
}

interface BaseMessageCheckpoint {
    type: MessageCheckpointType;
    createdAt: Date;
}

export interface GitMessageCheckpoint extends BaseMessageCheckpoint {
    type: MessageCheckpointType.GIT;
    oid: string;
    branchId?: string; // Optional for backwards compatibility with old checkpoints
}

export type MessageCheckpoints = GitMessageCheckpoint;
```

## Overview

File located at `packages/models/src/chat/message/checkpoint.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
