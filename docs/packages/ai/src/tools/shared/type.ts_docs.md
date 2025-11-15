# Documentation: type.ts

## File Metadata
- **Path**: `packages/ai/src/tools/shared/type.ts`
- **Type**: TypeScript
- **Size**: 193 bytes
- **Lines**: 6

## Source Preview

```ts
import { z } from "zod";

export const BRANCH_ID_SCHEMA = z
    .string()
    .trim()
    .min(1)
    .describe('Branch ID to run the command in. Only use the branch ID, not the branch name.');
```

## Overview

File located at `packages/ai/src/tools/shared/type.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
