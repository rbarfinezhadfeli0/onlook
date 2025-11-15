# Documentation: location.ts

## File Metadata
- **Path**: `packages/models/src/actions/location.ts`
- **Type**: TypeScript
- **Size**: 624 bytes
- **Lines**: 21

## Source Preview

```ts
import { z } from 'zod';

const BaseActionLocationSchema = z.object({
    type: z.enum(['prepend', 'append']),
    targetDomId: z.string(),
    targetOid: z.string().nullable(),
});

export const IndexActionLocationSchema = BaseActionLocationSchema.extend({
    type: z.literal('index'),
    index: z.number(),
    originalIndex: z.number(),
});

export const ActionLocationSchema = z.discriminatedUnion('type', [
    IndexActionLocationSchema,
    BaseActionLocationSchema,
]);

export type ActionLocation = z.infer<typeof ActionLocationSchema>;
export type IndexActionLocation = z.infer<typeof IndexActionLocationSchema>;
```

## Overview

File located at `packages/models/src/actions/location.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
